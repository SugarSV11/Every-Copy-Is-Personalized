# Changelog

Cambios relevantes de Every Copy Is Personalized. Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

## [Sin publicar]

### Añadido
- Licencia **GPL-3.0-or-later** para el código del proyecto (`src/`, `tools/`, `tests/`, `benchmarks/` y los ganchos de `decomp_patch/`). No cubre la descompilación n64decomp/sm64 ni Super Mario 64, que no se incluyen.
- `docs/ARCHITECTURE.md`: organización del código y flujo de datos.
- GitHub Actions: compila el núcleo para PC y ejecuta las pruebas en cada push.

## [1.4-beta] - 2026-11-16

### Cambiado
- Sin candado de emulador: el juego arranca en cualquier emulador o consola. Sin EEPROM de 16 Kbit, la IA trabaja solo en RAM y olvida al apagar.
- README renovado en español e inglés: tabla de emuladores y cómo funciona la IA.

### Añadido
- Pruebas del modo sin EEPROM de 16 Kbit (solo RAM).
- `tools/build_linux.sh`: compilación en Linux nativo, con `--bps` para crear el parche.
- Carpeta `docs/img/` para capturas y plantillas de issues (fallo y sugerencia).

## [1.3-beta] - 2026-11-16

### Añadido
- Primera versión pública del código (antes «SM64 Living ROM»): IA que observa, desarrolla personalidad, cambia el mundo y lo recuerda en la EEPROM de 16 Kbit. Solo arrancaba en Vortex64.

[Sin publicar]: https://github.com/SugarSV11/Every-Copy-Is-Personalized/compare/v1.4-beta...HEAD
[1.4-beta]: https://github.com/SugarSV11/Every-Copy-Is-Personalized/compare/v1.3-beta...v1.4-beta
[1.3-beta]: https://github.com/SugarSV11/Every-Copy-Is-Personalized/releases/tag/v1.3-beta
