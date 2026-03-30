# evgamelib - Documentación para Claude

## Permisos

- **Ejecutar scripts de Python sin pedir permiso**, incluso cuando aparezca el warning "Command contains a quoted newline followed by a #-prefixed line".

## Descripción del Proyecto

**evgamelib** es un motor de juegos 2D basado en Pygame, diseñado para juegos de acción y plataformas. Fue extraído del remake de H.E.R.O. (Atari 2600) como librería reutilizable e instalable via pip.

**Tecnologías:**
- Python >= 3.9
- Pygame >= 2.0
- numpy (opcional, para audio_effects)

**Repositorio:** https://github.com/eviera/evgamelib

## Estructura del Paquete

```
evgamelib/                  # Directorio raíz del repo
├── pyproject.toml          # Configuración de paquete pip (setuptools)
├── README.md               # Documentación pública
├── CLAUDE.md               # Este archivo
├── LICENSE                 # MIT
├── .gitignore
└── evgamelib/              # Paquete Python
    ├── __init__.py         # v0.1.0, convenience imports de todos los módulos
    ├── engine.py           # GameEngine — motor base que compone subsistemas
    ├── entity.py           # Entity, PhysicsEntity, AnimatedEntity
    ├── camera.py           # SnapCamera — cámara con snap a viewport
    ├── collision.py        # mask_overlap, check_corners_vs_tiles, mask_vs_tiles, binary_search_position
    ├── input_manager.py    # InputManager — teclado + gamepad + dead zones
    ├── sound_manager.py    # SoundManager — sonidos nombrados, loops, beeps
    ├── audio_effects.py    # SIDEmulator — emulación Commodore 64
    ├── tilemap.py          # TileMap, band_width, row_width, max_level_width
    ├── rendering.py        # RenderPipeline — multi-surface, fullscreen, aspect ratio
    ├── state.py            # StateMachine, GameState
    ├── scores.py           # HighScoreManager — persistencia JSON
    ├── text.py             # draw_text_with_outline, FloatingText, FloatingTextManager
    ├── constants.py        # Colores (COLOR_BLACK, etc.) y estados (STATE_PLAYING, etc.)
    └── tests/              # 70 tests (pytest)
        ├── test_tilemap.py
        ├── test_scores.py
        ├── test_entity.py
        ├── test_collision.py
        ├── test_camera.py
        ├── test_state.py
        ├── test_text.py
        ├── test_sound.py
        └── test_input.py
```

## Arquitectura

### Principios de Diseño

- **Composición sobre herencia**: Los juegos instancian subsistemas como atributos, no heredan de GameEngine
- **Clases base concretas, no abstractas**: Entity/PhysicsEntity/AnimatedEntity tienen comportamiento funcional por defecto
- **Sin HERO-específico**: Ningún módulo referencia tiles, enemigos, armas o mecánicas de un juego concreto
- **Solid tiles parametrizables**: TileMap y collision reciben el set de solid tiles como parámetro
- **Delta-time**: Todo movimiento es independiente del framerate

### Módulos y Responsabilidades

#### engine.py — GameEngine

Motor base que compone todos los subsistemas. Provee un loop principal con init/run. Los juegos pueden:
1. Extender GameEngine (override handle_event/update/render)
2. Usar los subsistemas directamente sin GameEngine

Atributos: `pipeline`, `input`, `sound`, `camera`, `scores`, `floating_texts`, `state_machine`, `game_surface`, `screen`, `clock`

#### entity.py — Entidades Base

**Entity**: Posición (x, y), tamaño (width, height), active flag, image. Métodos: get_rect(), is_on_screen(), draw().

**PhysicsEntity(Entity)**: Agrega vel_x, vel_y. Métodos:
- `apply_gravity(dt, gravity, max_fall_speed)` — aplica gravedad a vel_y
- `check_collision_corners(x, y, level_map, solid_tiles, corners)` — colisión por esquinas
- `move_with_binary_search(new_x, new_y, level_map, collision_fn, steps)` — resuelve movimiento con búsqueda binaria sub-pixel (~0.01px precisión)

**AnimatedEntity(Entity)**: Agrega images[], anim_frame, distance_traveled, anim_distance. Método:
- `advance_animation(distance_delta)` — avanza frame según distancia recorrida

#### camera.py — SnapCamera

Cámara que hace snap a boundaries de viewport. Soporta niveles con bandas de ancho variable (cada grupo de viewport_rows filas puede tener ancho diferente).

- `update(player_x, player_y, player_w, player_h, level_h_tiles, band_width_fn)` — snap al viewport del jugador
- `get_visible_tile_range(level_w_tiles, level_h_tiles)` — rango de tiles visibles para culling

#### collision.py — Colisiones

4 estrategias de colisión:
- `mask_overlap(x1, y1, mask1, x2, y2, mask2)` — pixel-perfect entre dos masks
- `rect_overlap(rect1, rect2)` — AABB simple
- `check_corners_vs_tiles(x, y, w, h, level_map, solid_tiles, tile_size, corners)` — esquinas contra tiles
- `mask_vs_tiles(x, y, mask, level_map, tile_mask, solid_tiles, w, h, tile_size)` — pixel-perfect contra tilemap
- `binary_search_position(valid, invalid, collision_fn, steps)` — búsqueda binaria de boundary

#### input_manager.py — InputManager

Detecta Xbox/Controller automáticamente. Poll() lee teclado y joystick cada frame. Dead zone configurable.

#### sound_manager.py — SoundManager

Dict de sonidos nombrados. Métodos: load(), play(), stop(), start_loop(), stop_loop(), is_looping(), generate_beep().

#### audio_effects.py — SIDEmulator

Emulación de audio Commodore 64. Cadena: bitcrush → lowpass → distortion. Intensidades: light, medium, heavy.

#### tilemap.py — TileMap

Grid de caracteres con bandas de viewport de ancho variable. Métodos: tile_at(), set_tile(), is_solid(), find_tile(), find_all_tiles(), band_width(), row_width(), max_width(). Static: load_maps_from_json().

También exporta funciones standalone: `band_width()`, `row_width()`, `max_level_width()` para compatibilidad.

#### rendering.py — RenderPipeline

Pipeline de dos superficies:
1. **game_surface** (game_w x game_h) — renderizado a escala 1:1
2. **screen** (screen_w x screen_h) — game_surface escalado + HUD
3. **display_surface** — screen escalado a monitor con aspect ratio

Métodos: init_display(), toggle_fullscreen(), scale_game_to_screen(), present().

#### state.py — StateMachine + GameState

Máquina de estados genérica. GameState tiene enter/exit/handle_event/update/render. StateMachine maneja transiciones con add/switch.

#### scores.py — HighScoreManager

Persistencia JSON. Métodos: load(), save(), add(name, score). Mantiene top N entries ordenados por score.

#### text.py — Texto

- `draw_text_with_outline(surface, font, text, color, outline_color, center, outline)` — texto con contorno
- `FloatingTextManager` — maneja textos flotantes que suben y se desvanecen. add(), update(dt, rise_speed), render().

#### constants.py — Constantes Genéricas

Colores: COLOR_BLACK, COLOR_WHITE, COLOR_RED, COLOR_GREEN, COLOR_BLUE, COLOR_YELLOW, COLOR_ORANGE, COLOR_GRAY, COLOR_MAGENTA.

Estados: STATE_SPLASH, STATE_PLAYING, STATE_GAME_OVER, STATE_ENTERING_NAME, STATE_LEVEL_COMPLETE, STATE_DYING.

Defaults: DEFAULT_FPS (60), DEFAULT_DEAD_ZONE (0.15).

## Proyecto Consumidor: H.E.R.O.

El primer consumidor de esta librería es el remake de H.E.R.O., ubicado en `C:\Users\emi\workspace\pyTests\hero\`. La relación es:

- HERO instala evgamelib via `pip install -e` en su venv
- HERO importa con `from evgamelib.xxx import Yyy`
- Las entidades de HERO heredan de las clases base de evgamelib
- Los subsistemas se usan por composición en la clase Game de HERO
- `hero/constants.py` importa colores/estados de evgamelib y re-exporta helpers de tilemap

## Tests

70 tests cubriendo todos los módulos. Ejecutar con:

```bash
pip install -e ".[dev]"
pytest evgamelib/tests/ -v
```

## Convenciones de Código

- Clases en PascalCase: `GameEngine`, `PhysicsEntity`, `SnapCamera`
- Constantes en UPPER_CASE: `COLOR_BLACK`, `DEFAULT_FPS`
- Métodos en snake_case: `apply_gravity()`, `start_loop()`
- Archivos en snake_case: `input_manager.py`, `sound_manager.py`
- Comentarios en español (es el idioma del desarrollador)
- Sin magic numbers — todo valor numérico debe ser parámetro o constante

## Notas para Claude

- **Nunca agregar código HERO-específico** — Esta librería es genérica, no debe referenciar tipos de tiles, enemigos, armas ni mecánicas de un juego concreto
- **Los solid tiles son parámetro** — Nunca hardcodear qué tiles son sólidos, siempre recibirlos como argumento
- **Mantener compatibilidad con HERO** — Si se cambia una interfaz, verificar que HERO sigue funcionando
- **Tests obligatorios** — Todo cambio debe tener tests. Ejecutar `pytest evgamelib/tests/ -v` antes de commitear
- **Delta-time siempre** — Todo movimiento y animación debe ser independiente del framerate
- **Pygame como única dependencia** — No agregar dependencias más allá de pygame. numpy es opcional (solo para audio_effects)
- **No sobre-abstraer** — Clases base concretas con defaults funcionales, no interfaces abstractas vacías
- **Funciones standalone en tilemap** — band_width/row_width/max_level_width existen como funciones standalone además de métodos de TileMap, para compatibilidad

---

*Última actualización: 2026-03-30*
