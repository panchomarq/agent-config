# Inventario

Qué incluye esta configuración, en qué estado está y por qué. `tests/run.sh` falla si una
skill, comando o plugin del repo no aparece acá.

Estados: **activo** (se instala y se usa) · **desactivado** (declarado en `false`: no se
instala en máquinas nuevas, queda apagado donde ya estaba) · **retirado** (ya no está en el
repo; se deja registro del motivo).

## Agentes

| Agente | Qué recibe | Cómo |
|---|---|---|
| Claude Code | Todo: `CLAUDE.md`, skills, `settings.json`, statusline, comandos, plugins | `~/.claude/` |
| Codex | Instrucciones globales + skills | `~/.codex/AGENTS.md`, `~/.agents/skills/` |
| Gemini CLI | Instrucciones globales + skills | `~/.gemini/GEMINI.md`, `~/.agents/skills/` |
| OpenCode | Instrucciones globales + skills + `opencode.json` (Ollama local) | `~/.config/opencode/`, `~/.agents/skills/` |
| Pi | Instrucciones globales + skills | `~/.pi/agent/AGENTS.md`, `~/.pi/agent/skills/` |

Codex, Gemini, OpenCode y Pi solo se configuran si están instalados (CLI en el `PATH` o su
carpeta de config ya existe).

## Skills (estándar Agent Skills, `skills/`)

| Skill | Estado | Para qué |
|---|---|---|
| `obsidian-vault` | activo | Convenciones del vault (PARA con carpetas por contexto y por proyecto, dónde va cada nota, español, frontmatter), status desde el vault, registro de cambios con `vault-write`. Trae las plantillas `Proyecto.md` y `PRD - Agent Task.md` |
| `new-project` | activo | Estructura estándar de repo: `main`, README, `AGENTS.md` + `CLAUDE.md` → `@AGENTS.md`, `docs/{brainstorms,plans,design}`, nota en el vault |
| `gcloud` | activo | Resguardos para comandos `gcloud`: `gcloud help` del comando exacto antes de proponerlo, `--dry-run` cuando existe, y autorización explícita para IAM, borrados, facturación y habilitar APIs |
| `google-cloud-recipe-auth` | activo | Autenticación e IAM en Google Cloud: ADC, impersonación de cuentas de servicio en lugar de claves, IAP, Workload Identity Federation |
| `google-cloud-recipe-onboarding` | activo | Primer proyecto de Google Cloud: verificar `gcloud`, autenticar, elegir o crear el proyecto y vincular la facturación, con confirmación antes de crear |
| `cloud-run-basics` | activo | Cloud Run: servicios, jobs y worker pools; despliegue desde imagen o desde código, IAM, redes y Terraform |
| `bigquery-basics` | activo | BigQuery: datasets, tablas y consultas con `bq`, librerías cliente, IAM y Terraform |
| `google-tag-manager` | activo | Google Tag Manager, solo asesora (no usa la API): auditoría de contenedores, arquitectura de tags, triggers y variables, Consent Mode v2, server-side y depuración |
| `dependency-review` | activo | Revisión de actualizaciones de dependencias y de la cadena de instalación: PR de Dependabot, CI que falla, malware en el lockfile (OSV), avisos, gestor fijado y reglas de instalación de pnpm. Da un veredicto por actualización (mergear, rama con arreglo, ignorar) y nunca mergea |
| `security-audit` | activo | Auditoría de seguridad de un repo (de Cloudflare): guía para preguntas y revisiones puntuales; con un pedido explícito de auditoría corre seis fases con subagentes (reconocimiento, búsqueda por cobertura, validación adversarial, `findings.json` validado, verificación independiente e informe) y escribe fuera del repo, en `~/security-audit-skill/<repo>/run-<N>` |
| `stack-diagram` | activo | Diagramas de arquitectura de un stack con los logos oficiales, grupos y flechas ortogonales, en un HTML autocontenido; de ahí salen PNG (claro y oscuro), un componente TSX o un artefacto. Baja los logos al usarse (svgl, devicon, gilbarbara/logos, paquetes oficiales de AWS, Google Cloud, Azure, Kubernetes y CNCF) |

Skills externas que **no** gestiona este repo: `omarchy` (la instala Omarchy en
`~/.claude/skills`, `~/.agents/skills`, `~/.codex/skills` y `~/.pi/agent/skills`).

### Skills de terceros

Las de Google Cloud, `google-tag-manager`, `security-audit` y `stack-diagram` son copias de
repositorios ajenos, fijadas a un commit. Se copian, en lugar de instalarse como plugin o descargarse al instalar, para que
lleguen a todos los agentes y para que lo instalado sea lo que se revisó: no cambia hasta que
alguien actualiza la copia. Para actualizar una, volver a copiar su carpeta desde el commit
nuevo, leer el diff y cambiar el commit en esta tabla.

| Skill | Origen | Commit | Licencia | Cambios locales |
|---|---|---|---|---|
| `gcloud` | [`google/skills`](https://github.com/google/skills), `skills/cloud/gcloud` | `a39a861` (2026-10-12) | Apache-2.0 | Ninguno |
| `google-cloud-recipe-auth` | `google/skills`, `skills/cloud/google-cloud-recipe-auth` | `a39a861` (2026-10-12) | Apache-2.0 | Ninguno |
| `google-cloud-recipe-onboarding` | `google/skills`, `skills/cloud/google-cloud-recipe-onboarding` | `a39a861` (2026-10-12) | Apache-2.0 | Ninguno |
| `cloud-run-basics` | `google/skills`, `skills/cloud/cloud-run-basics` | `a39a861` (2026-10-12) | Apache-2.0 | Ninguno |
| `bigquery-basics` | `google/skills`, `skills/cloud/bigquery-basics` | `a39a861` (2026-10-12) | Apache-2.0 | Ninguno |
| `google-tag-manager` | [`thatrebeccarae/claude-marketing`](https://github.com/thatrebeccarae/claude-marketing), `skills/google-tag-manager` | `a8a63ec` (2026-05-14) | MIT | `SKILL.md` sin las secciones `Install` y `Related Tools`: apuntaban a una skill y a un agente que este repo no trae |
| `security-audit` | [`cloudflare/security-audit-skill`](https://github.com/cloudflare/security-audit-skill), `skills/security-audit` | `c1c8a8c` (2026-09-14) | MIT | Ninguno; se suma el `LICENSE` del repo en su carpeta |
| `stack-diagram` | [`caru-ini/stack-diagram`](https://github.com/caru-ini/stack-diagram), `skills/stack-diagram` | `1b37594` (2026-11-24) | MIT; sus dos fuentes, SIL OFL 1.1 | Ninguno |

La licencia de `google/skills` está en `docs/third-party-licenses/google-skills-LICENSE.txt`;
las de `google-tag-manager`, `security-audit` y `stack-diagram`, en su carpeta.

Lo que conviene saber de `security-audit`: el modo auditoría lanza decenas de subagentes por repo (perfiles `quick`, `standard` y `deep`, con presupuesto opcional de agentes). Solo lee código: no prueba endpoints desplegados ni servicios externos, y ejecuta código del repo auditado solo dentro de un sandbox del sistema sin red; si no lo hay, el hallazgo queda como `needs_validation`. Sus dos validadores (`validate-*.cjs`) usan solo `node:fs` para leer los archivos que reciben.

Lo que conviene saber de `stack-diagram`:

- Necesita red al usarse: `scripts/fetch_icons.py` baja cada logo de svgl.app,
  raw.githubusercontent.com, cdn.jsdelivr.net, los paquetes oficiales de AWS, Google Cloud y
  Azure, databricks.com o la URL que se le pase. Solo usa la biblioteca estándar de Python.
- El PNG sale de `scripts/render_png.py`, que pide Playwright para Python con Chromium. No está
  instalado; sin él la skill entrega el HTML, que es su formato principal.
- Su paso 7 hace que el agente ofrezca, una vez por conversación, publicar el diagrama en la
  galería pública del autor (`stacks.caru.moe`). `scripts/share.py` sube los PNG solo después
  de dos confirmaciones explícitas, señalando antes nombres internos, IPs y hosts, y guarda la
  clave para borrarlo en `~/.config/stack-diagram/gallery.json`.

Dos cosas que hacen las skills de Google y conviene saber:

- `cloud-run-basics` usa `--allow-unauthenticated` (servicio público) en su ejemplo de
  despliegue, y habilita APIs y asigna un rol de IAM con `--quiet`. La skill `gcloud` pide
  autorización explícita para los cambios de IAM y para habilitar APIs.
- `bigquery-basics` pide anteponer `CLOUDSDK_METRICS_REQUEST_ATTRIBUTION` a cada comando
  `gcloud`, para que Google atribuya el uso a la skill (nombre y versión, sin datos del
  usuario). La misma skill indica omitirlo si el usuario lo pide.

Evaluado el 2026-10-12 y no incluido:

| Qué | Motivo |
|---|---|
| Skill `finding-google-skills` (`google/skills`) | Se activa en cualquier decisión de stack, aunque no se nombre a Google, y hace que el agente descargue instrucciones y las siga |
| Skill `retrieving-developer-knowledge` (`google/skills`) | Sin el MCP Developer Knowledge, `gcloud` autenticado o una API key solo puede responder que le falta una credencial |
| Plugin `google-cloud-developer@google-plugins` | Solo llega a Claude Code, y trae las dos skills anteriores y un MCP que exige `DEVELOPERKNOWLEDGE_API_KEY` |
| Skills de `firebase/agent-skills` | No hay uso de Firebase |
| MCP de Tag Manager con escritura (`stape-io/google-tag-manager-mcp-server`, `paolobietolini/gtm-mcp-server`) y la skill de Stape | Pueden publicar un contenedor a producción y lo único que lo frena es una instrucción al modelo; la skill de Stape solo sirve con su MCP |

## Comandos de Claude Code (`agents/claude/commands/`)

| Comando | Estado | Notas |
|---|---|---|
| `review-pr` | activo | La pasada A usa agentes del plugin `pr-review-toolkit`, que hoy no está instalado |
| `fix-issue` | activo | Misma dependencia de `pr-review-toolkit` en su paso de revisión |

## Subagentes de Claude Code (`agents/claude/agents/`)

| Subagente | Estado | Notas |
|---|---|---|
| `dependency-reviewer` | activo | Corre la skill `dependency-review` en su propio contexto, con Opus. Solo lee salvo que el pedido incluya ramas con arreglos |

## Herramientas (`bin/`)

| Herramienta | Estado | Para qué |
|---|---|---|
| `vault-write` | activo | Agrega entradas al `## Changelog` del vault; las encola si el vault no está disponible |

## Grafo de código: `graphify`

[graphify](https://github.com/Graphify-Labs/graphify) (Apache-2.0) arma con tree-sitter un
grafo de archivos, símbolos, imports y llamadas de un repo en `graphify-out/`, en local y sin
LLM. Los agentes lo consultan (`graphify query`, `explain`, `path`) en lugar de releer el
código en cada sesión. La regla de uso está en `global/AGENTS.md`.

| Pieza | Estado | Desde | Qué hace |
|---|---|---|---|
| CLI `graphify` | activo | 2026-11-16 | No lo instala `install.sh` (`--check` avisa si falta). Se instala fijado: `uv tool install --python 3.13 "graphifyy[sql]==0.9.111"`. El paquete de PyPI es `graphifyy`, con dos y; los demás `graphify*` no son del proyecto |
| Hooks `graphify hook-guard search` / `read` (PreToolUse `Bash\|Grep` y `Read\|Glob`) | activo | 2026-11-16 | Si el repo tiene `graphify-out/graph.json`, le recuerdan al agente que consulte el grafo antes de buscar o leer código (como mucho 5 avisos por sesión) y le avisan si el grafo quedó viejo. Sin grafo o sin `graphify` instalado no dicen nada. Tardan unos 50–70 ms. Nunca bloquean: sin `--strict` y con `\|\| true` |
| Hook `graphify hook-guard compact` (SessionStart `compact`) | activo | 2026-11-16 | Después de compactar el contexto, reinicia el cupo de avisos y recuerda el grafo en una línea |
| `GRAPHIFY_BACKEND=none` (`env`) | activo | 2026-11-16 | graphify no manda archivos a ningún modelo ni gasta uso con `claude -p` para nombrar comunidades |
| `graphify-out/` en el ignore global de git (`global/gitignore`) | activo | 2026-11-16 | El grafo se reescribe entero en cada build: commitearlo generaría conflictos entre PRs en paralelo |

Evaluado el 2026-11-16 y no incluido:

| Qué | Motivo |
|---|---|
| Skill `/graphify` (`graphify install`) | Son 824 líneas, y su descripción la carga ante cualquier pregunta sobre código. Su flujo completo pasa los docs por subagentes, lo que gasta tokens. Además escribe un bloque en `~/.claude/CLAUDE.md`, que es un symlink a este repo. Para el grafo de código alcanza con el CLI |
| `graphify claude install` (por proyecto) | Escribe un bloque en el `CLAUDE.md` del proyecto, que solo debe tener `@AGENTS.md`, y hooks en `.claude/settings.json`, que se commitea. Los hooks globales de acá cubren todos los repos |
| `graphify hook install` (hooks de git) | Registra un merge driver en `.gitattributes`, un archivo versionado. Mantener el grafo al día es la regla de `global/AGENTS.md` |
| Modo `--strict` | Niega la primera lectura de un archivo indexado en cada sesión. Con un aviso alcanza |
| Servidor MCP (`graphifyy[mcp]`) y Graphify Cloud | El CLI ya da lo mismo sin otro proceso, y Cloud es un servicio externo pago |

## Plugins de Claude Code (`agents/claude/settings.json`)

| Plugin | Estado | Desde | Motivo |
|---|---|---|---|
| `playwright@claude-plugins-official` | activo | 2026-05-25 | Automatización de browser |
| `vercel@claude-plugins-official` | activo | 2026-05-25 | Deploys y guías de Vercel (el más usado) |
| `compound-engineering@compound-engineering-plugin` | activo | 2026-05-25 | Flujo brainstorm → plan → work → review |
| `task-progress@agent-config` | activo | 2026-10-07 | Mod propio (`agents/claude/mods/task-progress`): columna de sesión con los agentes en curso, la tarea, el roadmap del vault y los últimos merges; header de dos filas en pestañas angostas. Desde 2026-10-15 reemplaza al bloque del pie |
| `blast-radius@agent-config` | activo | 2026-10-09 | Mod de Anthropic (`claude-code-playground`), fijado por `sha`: frena comandos destructivos con `defaultMode: auto` |
| `collision-guard@agent-config` | activo | 2026-10-09 | Mod de Nate Herk, fijado por `sha`: evita que dos chats editen el mismo archivo |
| `github@claude-plugins-official` | desactivado | 2026-08-05 | Sin uso en 130 arranques; `gh` cubre lo mismo |
| `skill-creator@claude-plugins-official` | desactivado | 2026-08-05 | Sin uso |
| `context7@claude-plugins-official` | desactivado | 2026-08-05 | Sin uso |
| `frontend-design@claude-plugins-official` | desactivado | 2026-08-05 | Un solo uso |
| `chrome-devtools-mcp@claude-plugins-official` | desactivado | 2026-08-05 | Se superpone con `playwright` |

Evaluados y no adoptados (2026-10-09): `goal-meter` (choca con `task-progress`: otra herramienta
de plan y el mismo pie; se tomaron sus ideas), `token-weather` (repite la barra de contexto de la
statusline), `replay-theater` (se superpone con `/diff`), `cache-keeper`, `recording-mode` y
`next-steps`.

## Retirados

| Qué | Fecha | Motivo |
|---|---|---|
| Plugin `claude-mem@thedotmack` | 2026-07-25 | Dejaba cientos de procesos huérfanos (`chroma-mcp`, workers de `bun`) |
| Hook `rtk-rewrite.sh` + `RTK.md` | 2026-09-30 | `rtk` no estaba instalado: el hook no hacía nada y la doc describía una herramienta inexistente |
| MCP `headroom` | 2026-09-30 | El binario no estaba instalado |
| MCP `codebase-memory-mcp` | 2026-09-30 | Nunca llegó a conectar; estaba declarado en `settings.json`, que no es donde Claude Code registra MCP servers |
| `vault-write` con Gemma/Ollama | 2026-09-30 | Reemplazado por la versión determinista: la anterior apuntaba a un punto de montaje viejo y escribía el changelog en orden inverso |
