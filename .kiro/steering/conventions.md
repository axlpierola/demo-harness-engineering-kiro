---
inclusion: fileMatch
fileMatchPattern: "src/**,tests/**"
---

# Convenciones de código (resumen rápido)

Al escribir o editar código Python en este proyecto:

- Python 3.9+, PEP 8, máximo 100 chars por línea.
- Comillas dobles siempre. f-strings para interpolación.
- Imports: stdlib primero, luego locales. Una línea por módulo.
- Tests: `tempfile.TemporaryDirectory()` real, nunca mocks de filesystem.
- Sin comentarios decorativos. Solo "por qué" no obvios.
- CLI: errores a `sys.stderr` + exit code 1. Nunca stack traces al usuario.

Referencia completa: `docs/conventions.md`
