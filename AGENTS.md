# AGENTS.md — soffia

Guía para agentes que trabajen en este repositorio.

## Contexto

- La fuente de diseño vigente es [`docs/propuesta-arquitectura-v2.md`](docs/propuesta-arquitectura-v2.md).
- Código e identificadores en inglés; documentación, UI y contenido en español (el repo ya está en español).
- Commits con Conventional Commits y sin atribución a IA. No hacer commit ni tag salvo que el usuario lo pida o lo autorice el flujo de trabajo vigente.

## Versionado (semantic release manual)

- **Versión base actual: `1.0.0`** (estado inicial del proyecto, base `b9efd0a`).
- La versión vive en `package.json` → `version`. La app la consume con `__APP_VERSION__` (definido en `vite.config.ts`). Mantener sincronizado `package-lock.json`.
- El versionado es **manual**, sin herramientas automáticas:
  - **MAJOR** (`X.0.0`): cambios incompatibles (formato de deck, contrato de API pública, migraciones incompatibles).
  - **MINOR** (`1.X.0`): feature nueva compatible una vez terminada y verificada.
  - **PATCH** (`1.0.X`): corrección de bug, refactor interno, documentación o estilos sin cambio funcional.
- Cada bump actualiza `CHANGELOG.md` (Added / Changed / Fixed / Security según aplique) y, cuando se publique la release, se acompaña de un commit `chore(release): vX.Y.Z` y del tag `vX.Y.Z`.
- Un feature grande puede abarcar varios commits con la misma versión; se sube la versión **al cerrar la feature**, no en cada commit intermedio.
- El número de versión debe reflejarse en `package.json`, `package-lock.json` y `CHANGELOG.md` en el mismo commit del bump.

## Documentación esperada al finalizar la migración

Aún no existen; se escribirán cuando el código v2 esté en su sitio:

- `README.md` (raíz): índice del proyecto (qué es y enlaces a la documentación).
- `ARCHITECTURE.md` (raíz): arquitectura **C1 y C2** con las implicaciones arquitectónicas de cada pieza, del estado final tras los cambios.
- `INSTALLATION.md` (raíz): instalación desde cero, variables de entorno (Render, Cloudflare Pages, Neon, R2), configuración y despliegue con GitHub.
- `STRUCTURE.md` (raíz): estructura de carpetas y responsabilidades dentro del proyecto.

Mientras tanto, todo el diseño se mantiene en `docs/propuesta-arquitectura-v2.md`.
