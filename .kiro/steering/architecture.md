---
inclusion: fileMatch
fileMatchPattern: "src/**"
---

# Guía de arquitectura para edición de código

Al editar archivos en `src/`, respeta estrictamente:

1. **Tres capas únicamente:** `storage.py`, `notes.py`, `cli.py`.
2. **Sin dependencias externas.** Solo stdlib de Python.
3. **Errores explícitos.** Excepciones nombradas, nunca `None`.
4. **Inmutabilidad.** `Note` es `@dataclass(frozen=True)`.
5. **Atomicidad en disco.** Escritura temporal + `os.replace()`.

Referencia completa: `docs/architecture.md`
