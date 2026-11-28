# Arquitectura

> Describe el código publicado en `main` (v1.4-beta).

El proyecto tiene dos mitades separadas por una interfaz estrecha:

1. **El núcleo de la IA** (`src/`), en C89 portable, sin `malloc` ni libc en N64. Compila igual para la ROM (IDO 5.3) que para PC (GCC/MSVC con `LIVING_HOST`).
2. **La integración con el juego** (`src/integration/` + `decomp_patch/`): un puñado de ganchos insertados en la descompilación [n64decomp/sm64](https://github.com/n64decomp/sm64) que llaman al núcleo, y la implementación del «mundo» sobre los objetos reales de SM64.

```
              SM64 (descompilación)                         Núcleo de la IA (src/)
 ┌───────────────────────────────────────┐       ┌───────────────────────────────────────────┐
 │ game_init.c   → living_hook_boot      │       │ living.c  (ciclo de vida, gLiving)        │
 │ area.c        → living_hook_area_*    │──────►│   ├─ ai/behavior_tracker   observa        │
 │ level_update.c→ living_hook_update    │       │   ├─ ai/player_memory      recuerda       │
 │               → living_hook_death     │       │   ├─ ai/personality_engine personalidad   │
 │ save_file.c   → living_hook_game_saved│       │   ├─ ai/decision_engine    decide         │
 │ main loop     → living_hook_frame     │       │   ├─ world/*               cambia el mundo│
 └───────────────────────────────────────┘       │   └─ persistence/*         guarda         │
                     ▲                           └──────────────────┬────────────────────────┘
                     │  lw_* (living_world.h)                       │
 ┌───────────────────┴───────────────────┐                          │
 │ integration/living_sm64.c  (N64)      │◄─────────────────────────┘
 │ tests/mock_world.c         (PC)       │   misma interfaz, dos implementaciones
 └───────────────────────────────────────┘
```

## La frontera: `living_world.h`

Es la **única** forma que tiene la IA de tocar el juego. La IA no escribe código ni memoria arbitraria: pide operaciones de una lista permitida (`lw_probe`, `lw_spawn`, `lw_despawn`, `lw_set_pos`, `lw_set_scale`, `lw_passages`, `lw_passage_swap`, `lw_fx`…) sobre tipos de objeto permitidos, y cada petición se valida antes y después.

- En la ROM la implementa `src/integration/living_sm64.c` sobre los objetos, suelos y warps reales de SM64.
- En PC la implementa `tests/mock_world.c`, un mundo simulado con inyección de fallos. Así se ejecutan las 101 pruebas sin el juego.

## Ciclo de vida (`src/living.h`, `src/living.c`)

| Llamada | Cuándo | Qué hace |
|---|---|---|
| `living_boot()` | Al arrancar, tras cargar las partidas originales | Carga la memoria de la IA desde la EEPROM (o la inicia) y siembra la entropía. |
| `living_area_loaded()` | Al cargar un área | Marca el área pendiente. Los objetos aún no existen, así que el plan se aplica en los fotogramas siguientes, una operación por fotograma. |
| `living_update()` | Cada fotograma de juego | Alimenta el tracker, aplica el plan pendiente, personaliza en vivo mientras el jugador está en la zona y dispara eventos. |
| `living_area_unloading()` | Antes de destruir los objetos del área | Evalúa si el jugador interactuó con lo que la IA construyó, actualiza la memoria de la zona y suelta los objetos propios. |
| `living_request_commit()` | Cuando SM64 guarda (estrella, llave…) | Pide guardar la memoria de la IA. |
| `living_storage_tick()` | Cada fotograma, también en menús | Escritor por goteo: un bloque de EEPROM por fotograma. |

## Módulos

### `src/ai/`
| Módulo | Función |
|---|---|
| `behavior_tracker` | Detección barata de eventos por fotograma más una muestra cada `LIVING_SAMPLE_PERIOD` fotogramas. Vive solo en RAM y se vuelca en la memoria al salir del área. |
| `player_memory` | Todo lo que sobrevive al apagado: rasgos del jugador, memoria por zona, afinidades aprendidas. Se serializa explícitamente en big-endian, así que la RAM puede tener otro layout en N64 y en PC. |
| `personality_engine` | Convierte observaciones normalizadas (0–100) en un estado de ánimo (curiosa, protectora, juguetona…). |
| `decision_engine` | Puntuación por utilidad: rasgos × pesos + características + sesgo de ánimo + afinidad aprendida − penalización por novedad − memoria de fallos. Los resultados realimentan la afinidad (un pequeño *bandit*). |

### `src/world/`
| Módulo | Función |
|---|---|
| `procedural_generator` | Hash entero, PRNG y plantillas de estructuras. La misma (semilla, área, generación, ranura) da el mismo mundo en cada arranque. |
| `mutation_engine` | Aplica el plan de un área a través de la interfaz del mundo. Lleva un diario de cada cambio y deshace por completo cualquier operación que falle la validación. |
| `geometry_mutator`, `object_mutator` | Operaciones concretas: estructuras y habitaciones, y cambios de objetos (posición, escala, regalos). |
| `event_system` | Secuencias contextuales. Los eventos raros dependen de un hash determinista de (semilla, sesión, evento, área) y su probabilidad crece con el apego de la IA al jugador. |
| `passage_shifter` | Muy de vez en cuando, durante una sesión, una puerta o un cuadro lleva a otro sitio. Es determinista a partir de la semilla y el contador de sesiones, y comprueba que el destino sea alcanzable. |

### `src/persistence/`
| Módulo | Función |
|---|---|
| `memory_storage` | Bloques de EEPROM de 8 bytes. Impone la regla de que los bloques de la partida original de SM64 (por debajo de `LIVING_EEP_FIRST_BLOCK`) no se escriben nunca. |
| `save_manager` | Dos copias (A: bloques 64–159, B: 160–255) con cabecera, versión, secuencia y CRC16. Escribe la copia inactiva y la cabecera al final, así que una escritura interrumpida conserva la anterior. Si no hay EEPROM de 16 Kbit o la versión guardada es más nueva, pasa a modo solo RAM. |

### `src/integration/`
| Archivo | Función |
|---|---|
| `living_hooks.h` | Lista de ganchos y el punto exacto del motor donde se llama cada uno. |
| `living_sm64.c` | Implementación de `lw_*` sobre SM64: objetos propios con *handles*, sondeo de suelos, intercambio de nodos de warp, efectos (música, escala), backend de EEPROM (`osEepromRead/Write`) y clasificación de acciones de Mario. |
| `living_models.inc.c` | Modelos de las piezas que construye la IA (generado por `tools/gen_living_models.py`). |

## Compilación de la ROM

`tools/build_linux.sh` (o `tools/wsl_mirror_build.sh` en Windows):

1. Clona n64decomp/sm64 en el commit `9921382` y copia tu `baserom.us.z64` (con su SHA-1 comprobado).
2. `tools/apply_living_hooks.py` inserta los ganchos. Cada inserción va dentro de `#ifdef LIVING_ROM`, el script es idempotente y se niega a parchear si un ancla no coincide. El resultado equivale a `decomp_patch/sm64_living.patch`.
3. `make VERSION=us LIVING_ROM=1 NON_MATCHING=1`. El núcleo entra como una sola unidad de compilación (`src/game/living_core.c`).
4. `tools/living_postbuild.py` marca la cabecera con EEPROM de 16 Kbit (byte `0x3F = 0x20`).
5. Con `--bps`, `tools/bps_tool.py` crea el parche contra tu ROM.

Con `LIVING_ROM=0`, el mismo árbol con ganchos produce la ROM original byte a byte (`tools/wsl_verify_vanilla.sh`). Otros scripts `tools/wsl_*.sh` comprueban alineación DMA, tamaño de segmentos, pila y huella de la IA.

## Pruebas

`tests/test_living.c` junto con `tests/mock_world.c` y `tests/sim_player.c` (jugadores sintéticos) ejecuta 101 pruebas en PC: decisiones, rollback, persistencia con fallos inyectados, modo sin EEPROM, etc. `benchmarks/bench_living.c` mide el coste por fotograma (de momento solo en Windows). En GitHub Actions las pruebas corren en cada push (`.github/workflows/tests.yml`).
