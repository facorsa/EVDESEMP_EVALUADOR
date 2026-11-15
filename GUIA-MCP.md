# Guía de MCP — EVDESEMP_EVALUADOR

Herramientas externas (servidores MCP) que Claude Code puede usar en este proyecto.
Están instaladas **a nivel usuario** en esta PC, así que funcionan en cualquier carpeta
sin configurar nada acá. No hay claves guardadas en el repo: todas se conectan con
inicio de sesión (OAuth).

## Qué hay instalado

| MCP | Para qué sirve | Cuenta |
|---|---|---|
| **Playwright** | Abre un navegador y prueba la app: navegar, hacer clic, completar formularios, sacar capturas | No necesita |
| **Firecrawl** | Lee páginas web y documentación y las trae limpias para Claude | Plan gratis (créditos mensuales) |
| **PostHog** | Analítica de producto: eventos, usuarios, embudos, dashboards | Organización «Portal Proyectos» (US) |
| **Composio** | Conecta apps externas (GitHub, Gmail, Sheets, Slack, etc.) | Plan gratis; cada app se autoriza la primera vez |

## Cómo usarlos

1. Abrí esta carpeta en VS Code y el panel de **Claude Code** (o corré `claude` en la terminal integrada).
2. Pedí lo que necesitás con tus palabras y **nombrá la herramienta** para que Claude la use.
3. Claude te va a pedir permiso antes de cada acción del MCP. Revisá qué va a hacer y aceptá.

## Ejemplos para este proyecto

- «Con Playwright, abrí la app local, completá una evaluación como evaluador y revisá el resultado, y avisame si algo falla.»
- «Con PostHog, decime qué pantallas de EVDESEMP_EVALUADOR se usan más» (requiere tener PostHog integrado en la app).
- «Con Firecrawl, buscá en la documentación oficial cómo resolver `<problema>` con las librerías que usa EVDESEMP_EVALUADOR.»
- «Con Composio, creá un issue en el repo de EVDESEMP_EVALUADOR con lo que encontraste.»

## Ejemplos generales

- **Playwright:** «Con Playwright, abrí la app en `http://localhost:3000`, iniciá sesión y sacá una captura de cada pantalla del menú.»
- **Firecrawl:** «Con Firecrawl, leé la documentación oficial de `<librería>` sobre `<tema>` y decime cómo aplicarlo acá.»
- **PostHog:** «Con PostHog, mostrame los eventos de la última semana» o «agregá el seguimiento de PostHog a esta app».
- **Composio:** «Con Composio, creá un issue en GitHub con este bug» o «mandame por Gmail un resumen de los cambios».

## Comandos útiles

- `/mcp` dentro de Claude: ver cuáles están conectados, volver a iniciar sesión o desactivar uno en este proyecto.
- `claude mcp list` en la terminal: estado de todos los servidores.

## Si algo falla

- **«Needs authentication»:** corré `claude`, escribí `/mcp`, elegí el servidor y **Authenticate**. No cierres la terminal hasta que figure como conectado.
- **Playwright no abre una página:** probá que la app esté corriendo (`npm run dev`) y que la dirección sea la correcta.
- **Firecrawl sin créditos:** el plan gratis se renueva cada mes; mirá el saldo en firecrawl.dev.
- **Composio pide autorizar una app:** es normal la primera vez; seguí el link que te da.

## Seguridad

- No pegues claves ni contraseñas en este archivo ni en el repo.
- PostHog está autorizado con permiso de escritura: Claude puede crear dashboards o cambiar feature flags si se lo pedís. Revisá antes de aceptar.
- Composio actúa en tu nombre en las apps que conectes (por ejemplo, enviar mails). Aceptá solo lo que pediste.
