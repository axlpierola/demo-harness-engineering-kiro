# Bitácora histórica (append-only)

> Cada vez que se cierra una sesión, su resumen se añade aquí.
> No edites entradas anteriores. Solo añades al final.

---

## 2026-08-10 — Bootstrap del proyecto
- **Agente:** humano (Axel)
- **Cambios:** estructura inicial del arnés (steering, init.sh, feature_list.json, docs/).
- **Resultado:** entorno listo. `./init.sh` verde.

## 2026-08-10 — Feature 1: storage_layer
- **Agente:** implementador
- **Plan:** crear `src/storage.py` con `load()` / `save()` atómicos y tests.
- **Cambios:** `src/storage.py`, `tests/test_storage.py`.
- **Verificación:** `./init.sh` verde, 3 tests pasan.
- **Cierre:** feature 1 marcada `done`.

## 2026-08-10 — Feature 2: note_model
- **Agente:** implementador
- **Plan:** dataclass `Note` con `Note.new(title, body)` y serialización dict.
- **Cambios:** `src/notes.py`, `tests/test_notes.py`.
- **Verificación:** `./init.sh` verde.
- **Cierre:** feature 2 marcada `done`.

## 2026-08-11 — Feature 3: cli_add_list
- **Agente:** implementador, revisado por reviewer.
- **Plan:** `src/cli.py` con argparse, comandos `add` y `list`.
- **Cambios:** `src/cli.py`, `tests/test_cli.py`.
- **Verificación:** `./init.sh` verde, 7 tests pasan.
- **Cierre:** feature 3 marcada `done`.

## 2026-08-11 — Feature 4: cli_show_delete
- **Agente:** implementador
- **Plan:** añadir `cmd_show` y `cmd_delete` en `src/cli.py`.
- **Cambios:** `src/cli.py`, `tests/test_cli.py` (4 tests nuevos).
- **Verificación:** `./init.sh` verde, 14 tests pasan.
- **Cierre:** feature 4 marcada `done`.

## 2026-08-11 — Feature 5: cli_search
- **Agente:** implementador
- **Plan:** añadir `cmd_search` con búsqueda case-insensitive.
- **Cambios:** `src/cli.py`, `tests/test_cli.py` (3 tests nuevos).
- **Verificación:** `./init.sh` verde, 17 tests pasan.
- **Cierre:** feature 5 marcada `done`.

## 2026-08-12 — Feature 6: cli_edit
- **Agente:** implementador → reviewer.
- **Plan:** añadir `cmd_edit` con `--title` y `--body` opcionales.
- **Cambios:** `src/cli.py`, `tests/test_cli.py` (5 tests nuevos).
- **Verificación:** `./init.sh` verde, 22 tests pasan. Reviewer APPROVED.
- **Cierre:** feature 6 marcada `done`. Próximo: feature 7 (recent).
