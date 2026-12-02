---
name: dependency-review
description: Review dependency updates and the install-time supply chain of a repository - open Dependabot pull requests, failing dependency CI, lockfile malware and advisories, the pinned package manager and its install rules - and say for each update whether it merges as is, needs a fix branch or should be ignored. Use when asked to review or adjust Dependabot tasks, before merging a dependency update, after a malicious-package wave, or to audit a repository's npm/pnpm/uv dependencies.
---

# Dependency review

Every dependency update is code written by strangers that runs on this machine, in CI and in
production. Treat each one as an untrusted pull request: decide from evidence, and never merge.

## Rules

- **Never merge.** The owner merges. The output is a verdict per update, and fix branches with
  pull requests when a fix is needed.
- **Install only with the repository's pinned package manager**, with its lockfile frozen
  (`pnpm install --frozen-lockfile`, `uv sync --locked`). Never `npm install`, `npx`, `pnpm dlx`
  or `uvx` of something not reviewed.
- **Age floor.** A version you add yourself must be at least 7 days old
  (`pnpm add --config.minimumReleaseAge=10080 <pkg>@<version>`). Most malicious releases are
  caught within days.
- **Never loosen an install rule blindly** (`minimumReleaseAge`, `trustPolicy`,
  `allowBuilds`, `blockExoticSubdeps`). An exception names one exact version, after the checks
  in step 3, with a one-line comment saying why. Exempt a package by name only when the rule
  would refuse every future release (for example: its only release with provenance is an old
  one-off build), and say that in the comment.
- **No personal or project data in outside requests.** Registry and OSV queries carry package
  names and versions only.
- Follow the repository's own `AGENTS.md` and git flow: feature branch, PR against `main`,
  push with the branch named, no force-push.

## 1. Inventory

```bash
gh pr list --author app/dependabot --state open \
  --json number,title,headRefName,mergeStateStatus,createdAt
gh pr checks <n>
gh run view <run-id> --log-failed     # the real error of a failing check
gh api repos/{owner}/{repo}/vulnerability-alerts -i   # 204 = alerts on, 404 = off
```

Note which pull requests were opened from an older `main` (they edit files that `main` no
longer has, or bump to a version `main` already has): Dependabot rebases or closes those by
itself; say so instead of fixing them.

## 2. Compatibility

For each bumped package: read its release notes for the versions crossed, its `engines` and
`peerDependencies` (`npm view <pkg>@<ver> engines peerDependencies`) against the repo's Node,
framework and tooling. A CI failure is either a real break (fix it in a branch), a peer that
does not support the new major yet (link the upstream issue and add an `ignore` with
`versions` to `dependabot.yml`), or an install conflict another bump resolves (group them).

## 3. Trust of each new version

```bash
npm view <pkg> time --json                              # age, and what came before
npm view <pkg>@<ver> _npmUser dist.attestations gitHead scripts --json
npm diff --diff=<pkg>@<previous> --diff=<pkg>@<ver>     # read it
```

- Publisher: the same maintainer or the same trusted-publishing workflow as before. A new
  publisher, a missing provenance where earlier releases had it, or a `gitHead` that is not
  the GitHub tag's commit is a stop: report it.
- The diff: look for new install scripts, network calls, `child_process`, `eval`/`Function`,
  reads of environment variables or credential files, obfuscated or minified code that was
  not there before.
- OSV: no `MAL-` record (step 5).

## 4. The repository's install rules

Check, and propose in a fix branch what is missing:

- The package manager pinned in `packageManager` (pnpm: a release with no open advisory;
  `gh api repos/pnpm/pnpm/security-advisories`).
- pnpm 11 `pnpm-workspace.yaml`: `minimumReleaseAge: 1440`, `trustPolicy: no-downgrade`,
  `blockExoticSubdeps: true`, `savePrefix: ""`, and either `ignoreScripts: true` or an
  `allowBuilds` map that allows only packages that need their build step.
- Exact versions in `package.json`; `dependabot.yml` with `cooldown` of 7 days and grouped
  minor and patch updates; CI installing with the frozen lockfile and actions pinned by SHA.
- `pnpm audit --audit-level=high` (or `uv` with `pip-audit`): every remaining advisory either
  fixed or ignored in config with its reason.

## 5. Malware check of the whole lockfile

```bash
python3 -I - <<'EOF'
import json, re, sys, urllib.request
pkgs, section = set(), None
for line in open("pnpm-lock.yaml"):
    if re.match(r"^\S", line):
        section = line.strip()
    m = re.match(r"^  '?(@?[^@'\s]+)@([^:'(\s]+)'?:", line)
    if section == "packages:" and m:
        pkgs.add((m[1], m[2]))
pkgs = sorted(pkgs)
for i in range(0, len(pkgs), 500):
    chunk = pkgs[i:i + 500]
    body = {"queries": [{"package": {"ecosystem": "npm", "name": n}, "version": v} for n, v in chunk]}
    req = urllib.request.Request("https://api.osv.dev/v1/querybatch", json.dumps(body).encode(),
                                 {"Content-Type": "application/json"})
    for (n, v), r in zip(chunk, json.load(urllib.request.urlopen(req, timeout=90))["results"]):
        ids = [x["id"] for x in r.get("vulns", [])]
        if any(i.startswith("MAL-") for i in ids):
            print("MALWARE", n, v, ids)
print(len(pkgs), "packages checked")
EOF
```

For `package-lock.json`, read `packages` keys instead; for `uv.lock`, use ecosystem `PyPI`.

## 6. Verdict and report

One row per update: package and versions, verdict (`merge as is`, `fix branch #<n>`,
`ignore until <upstream issue>`, `superseded`), and the evidence (CI, trust checks, diff,
advisories). Then the repository-level findings from steps 4 and 5. If the user keeps an
Obsidian vault, record decisions and findings in the project's note (`obsidian-vault` skill).
