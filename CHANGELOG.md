# Changelog

Todos los cambios notables de soffia se documentan en este archivo.
El versionado es **semántico y manual** (ver `AGENTS.md`).

## [1.0.0] - 2026-12-26

### Base inicial

- Punto de partida del proyecto: lector de decks Markdown con frontmatter y bloques `:::`, quizzes, tarjetas con SRS, preguntas abiertas, biblioteca con etiquetas, resaltado, tablas redimensionables, impresión.
- Modo local-first con IndexedDB y app publicable con `/formato` y `/llms.txt`.
- Nube privada opcional: API .NET 9 + Cloudflare R2 + Pages.
- Servidor MCP local (stdio), skill `soffia` y validador de formato.
- Propuesta de arquitectura v2 documentada en `docs/propuesta-arquitectura-v2.md`.
