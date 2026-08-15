# demo-harness-engineering-kiro — Notes CLI

Proyecto de ejemplo que demuestra los principios de **Harness Engineering**
aplicados a un CLI minimalista de notas en Python, usando **Kiro** como
agente de desarrollo (IDE y CLI).

> El código de la aplicación es deliberadamente simple. Lo importante de
> este repo no es **qué** hace, sino **cómo** está estructurado para que un
> agente de IA pueda trabajar sobre él de forma autónoma y verificable.

**Autor:** [Axel](https://github.com/axlpierola/)

## Cómo está organizado el arnés (harness)

| Pilar | Manifestación en este repo |
|-------|----------------------------|
| **1. El repositorio ES el sistema** | `init.sh`, `feature_list.json`, `progress/`, `docs/` |
| **2. Orquestación multi-agente**    | `.kiro/agents/leader.md`, `implementer.md`, `reviewer.md` |
| **3. Supervisión y mejora**         | `CHECKPOINTS.md`, hooks en `.kiro/hooks/`, steering en `.kiro/steering/`, `tests/` |

## Punto de entrada del agente

En Kiro, el punto de entrada es **`.kiro/steering/leader-role.md`**. Este archivo
se inyecta automáticamente en la ventana de contexto al inicio de cada sesión.
Contiene:

- El rol del agente (leader/orquestador)
- El protocolo de arranque
- El mapa del repositorio
- Las reglas duras
- La tabla de escalado de sub-agentes

No se usa `AGENTS.md` ni ningún otro archivo de nombre fijo. Todo vive en
la estructura `.kiro/` que Kiro detecta automáticamente.

## Para empezar

```bash
./init.sh
```

Si todo está verde, el harness está listo.

## Para usar la app (humanos)

```bash
python3 -m src.cli add "comprar pan" --body "y leche"
python3 -m src.cli list
python3 -m src.cli search "pan"
python3 -m src.cli show 1
python3 -m src.cli edit 1 --title "comprar leche"
python3 -m src.cli delete 1
```

## Probarlo con Kiro

### Opción A: Kiro IDE

1. Abre la carpeta del proyecto en Kiro IDE.
2. Kiro detecta automáticamente `.kiro/steering/` y `.kiro/hooks/`.
3. El steering `leader-role.md` se inyecta y fuerza el rol de orquestador.
4. Pídele: **«implementa la siguiente feature pendiente»**.

### Opción B: Kiro CLI

1. `./init.sh` — debe terminar verde.
2. Verifica que haya al menos una feature con `status: "pending"` en `feature_list.json`.
3. Lanza Kiro CLI en la raíz del repo: `kiro`.
4. Pídele: **«implementa la siguiente feature pendiente»**.

Lo que verás:

- El agente con rol **leader** anuncia el plan, delega a sub-agentes.
- Los resultados quedan en `progress/` — no pasa código por chat.
- Los hooks automáticos ejecutan tests tras cada edición de archivo.

### Dónde queda la traza de cada agente

| Archivo                          | Quién lo escribe | Qué contiene |
|----------------------------------|------------------|--------------|
| `progress/current.md`            | leader           | Plan vivo de la sesión |
| `progress/impl_<feature>.md`     | implementer      | Archivos tocados + output de los tests |
| `progress/review_<feature>.md`   | reviewer         | Checklist contra `docs/` y `CHECKPOINTS.md` |
| `feature_list.json`              | implementer      | `pending` → `in_progress` → `done` |
| `progress/history.md`            | leader           | Resumen append-only al cerrar la sesión |

## Estructura del proyecto

```
.
├── CHECKPOINTS.md         # Criterios de "estado final correcto"
├── feature_list.json      # Alcance: una feature a la vez
├── init.sh                # Verificación e inicialización
├── progress/
│   ├── current.md         # Sesión activa (estado vivo)
│   └── history.md         # Bitácora append-only
├── docs/
│   ├── architecture.md    # Qué significa "buen trabajo"
│   ├── conventions.md     # Estilo, nombres, errores
│   └── verification.md    # Cómo demostrar que funciona
├── .kiro/
│   ├── steering/
│   │   ├── leader-role.md       # PUNTO DE ENTRADA — se inyecta siempre
│   │   ├── architecture.md      # Se activa al tocar src/
│   │   └── conventions.md       # Se activa al tocar src/ o tests/
│   ├── hooks/
│   │   ├── run-tests-on-edit.json     # Tests automáticos tras edición
│   │   ├── guard-src-writes.json      # Gate antes de escribir en src/
│   │   └── verify-on-stop.json        # init.sh al cerrar sesión
│   └── agents/
│       ├── leader.md            # Orquestador: no escribe código
│       ├── implementer.md       # Implementa UNA feature
│       └── reviewer.md          # Revisa contra docs/ y CHECKPOINTS.md
├── src/
│   ├── storage.py         # Persistencia atómica (JSON)
│   ├── notes.py           # Modelo de dominio
│   └── cli.py             # Interfaz argparse
└── tests/
    ├── test_storage.py
    ├── test_notes.py
    └── test_cli.py
```

## Aprendizajes que ilustra este proyecto

- **Steering como punto de entrada**: `.kiro/steering/leader-role.md` se inyecta
  automáticamente. El agente ya sabe qué hacer antes de recibir tu primer prompt.
- **Una feature a la vez** validado por `init.sh` (rechaza más de un
  `in_progress` en `feature_list.json`).
- **Estado en disco**, no en chat: `progress/current.md` y `history.md`
  sobreviven a reinicios y context windows reventadas.
- **Verificación ejecutable**: `init.sh` corre los tests reales, no se fía
  de lo que diga el agente.
- **Patrón Líder-Trabajador-Revisor**: el líder no implementa, el
  implementador no se autoaprueba, el revisor no edita código.
- **Hooks como sensors**: verificación automática (computacional) que el
  agente no puede saltar.
- **Steering condicional**: `architecture.md` y `conventions.md` solo se
  inyectan cuando el agente toca archivos en `src/` (fileMatch).

## Concepto: Harness Engineering

```
┌─────────────────────────────────────────────────────────────┐
│                    HARNESS (arnés)                           │
│                                                             │
│  ┌──────────────┐    ┌─────────────────┐                   │
│  │   GUIDES     │    │    SENSORS       │                   │
│  │ (feedforward)│    │   (feedback)     │                   │
│  │              │    │                  │                   │
│  │ • Steering   │    │ • Hooks (tests)  │                   │
│  │ • docs/      │    │ • init.sh        │                   │
│  │ • Agents     │    │ • Reviewer agent │                   │
│  │ • Specs      │    │ • Linters        │                   │
│  └──────┬───────┘    └────────┬─────────┘                   │
│         │                     │                             │
│         ▼                     ▼                             │
│  ┌─────────────────────────────────────┐                    │
│  │           MODELO (LLM)              │                    │
│  │     genera código, razona, actúa    │                    │
│  └─────────────────────────────────────┘                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘

Agente = Modelo + Harness
```

El humano no escribe código. El humano **diseña el entorno** y el agente ejecuta.
