# evgamelib

Motor de juegos 2D basado en Pygame, diseñado para juegos de acción y plataformas.

Extraído del remake de [H.E.R.O.](https://en.wikipedia.org/wiki/H.E.R.O._(video_game)) (Atari 2600) como librería reutilizable.

## Instalación

```bash
# Desde GitHub
pip install git+https://github.com/eviera/evgamelib.git

# Desarrollo local (editable)
pip install -e .

# Con efectos de audio SID (requiere numpy)
pip install -e ".[audio]"

# Con herramientas de desarrollo (pytest)
pip install -e ".[dev]"
```

## Módulos

| Módulo | Clase/Función | Descripción |
|--------|--------------|-------------|
| `engine` | `GameEngine` | Motor base que compone todos los subsistemas. Loop principal, init, run. |
| `entity` | `Entity` | Entidad base: posición, tamaño, active flag, get_rect(), draw(), is_on_screen() |
| `entity` | `PhysicsEntity` | Entidad con velocidad, gravedad, colisión por esquinas, búsqueda binaria |
| `entity` | `AnimatedEntity` | Entidad con animación de frames basada en distancia recorrida |
| `camera` | `SnapCamera` | Cámara con snap a boundaries de viewport. Soporta bandas de ancho variable. |
| `collision` | `mask_overlap()` | Colisión pixel-perfect entre dos pygame masks |
| `collision` | `check_corners_vs_tiles()` | Colisión por esquinas contra tiles sólidos del mapa |
| `collision` | `mask_vs_tiles()` | Colisión pixel-perfect de entidad contra tilemap |
| `collision` | `binary_search_position()` | Búsqueda binaria para resolver posición de colisión (~0.01px) |
| `input_manager` | `InputManager` | Teclado + gamepad con detección automática de Xbox controllers y dead zones |
| `sound_manager` | `SoundManager` | Sonidos nombrados, tracking de loops, generación de beeps procedurales |
| `audio_effects` | `SIDEmulator` | Emulación de audio Commodore 64 (bitcrush, lowpass, distorsión) |
| `audio_effects` | `apply_sid_to_sound()` | Aplica efectos SID a un pygame.mixer.Sound |
| `tilemap` | `TileMap` | Mapa de tiles con bandas de viewport de ancho variable. Load desde JSON. |
| `rendering` | `RenderPipeline` | Pipeline de dos superficies: game_surface → screen → display con fullscreen |
| `state` | `StateMachine` | Máquina de estados con enter/exit/update/render por estado |
| `state` | `GameState` | Clase base para estados del juego |
| `scores` | `HighScoreManager` | Persistencia de high scores en JSON (load/save/add con top N) |
| `text` | `draw_text_with_outline()` | Dibuja texto con contorno en una superficie |
| `text` | `FloatingTextManager` | Textos flotantes que suben y se desvanecen (para puntuaciones) |
| `constants` | | Colores comunes (COLOR_BLACK, etc.) y estados genéricos (STATE_PLAYING, etc.) |

## Uso rápido

### GameEngine completo

```python
import evgamelib

# Crear engine con todos los subsistemas
engine = evgamelib.GameEngine(
    game_w=512, game_h=256,
    render_scale=1.5,
    hud_height=80,
    tile_size=32,
    fps=60,
    scores_file="scores.json"
)
engine.init(fullscreen=True)
engine.run()
```

### Subsistemas individuales

```python
from evgamelib.sound_manager import SoundManager
from evgamelib.input_manager import InputManager
from evgamelib.camera import SnapCamera
from evgamelib.scores import HighScoreManager
from evgamelib.entity import PhysicsEntity

# Usar solo lo que necesites
sound = SoundManager()
sound.load('shoot', 'sounds/shoot.wav')
sound.play('shoot')
sound.start_loop('music')
```

### Entidades personalizadas

```python
from evgamelib.entity import PhysicsEntity, AnimatedEntity

class MyPlayer(PhysicsEntity):
    def __init__(self, x, y):
        super().__init__(x, y, 32, 32)
        self.speed = 150

    def update(self, dt, level_map):
        self.apply_gravity(dt, gravity=200, max_fall_speed=400)
        new_y = self.y + self.vel_y * dt
        self.move_with_binary_search(self.x, new_y, level_map, self.check_collision)

class MyEnemy(AnimatedEntity):
    def __init__(self, x, y):
        super().__init__(x, y, 22, 22)
        self.anim_distance = 8  # pixels entre cambios de frame

    def update(self, dt):
        dx = self.speed * dt
        self.x += dx
        self.advance_animation(dx)
```

### Colisiones

```python
from evgamelib.collision import mask_overlap, check_corners_vs_tiles

# Pixel-perfect entre dos entidades
hit = mask_overlap(player.x, player.y, player_mask,
                   enemy.x, enemy.y, enemy_mask)

# Esquinas contra tiles
solid_tiles = {'#', '.', 'G'}
collides = check_corners_vs_tiles(x, y, 32, 32, level_map, solid_tiles)
```

## Estructura del paquete

```
evgamelib/
├── __init__.py          # Convenience imports
├── engine.py            # GameEngine base
├── entity.py            # Entity, PhysicsEntity, AnimatedEntity
├── camera.py            # SnapCamera
├── collision.py         # mask_overlap, check_corners_vs_tiles, binary_search_position
├── input_manager.py     # InputManager
├── sound_manager.py     # SoundManager
├── audio_effects.py     # SIDEmulator, apply_sid_to_sound
├── tilemap.py           # TileMap, band_width, row_width, max_level_width
├── rendering.py         # RenderPipeline
├── state.py             # StateMachine, GameState
├── scores.py            # HighScoreManager
├── text.py              # draw_text_with_outline, FloatingTextManager
├── constants.py         # Colores y estados genéricos
└── tests/               # 70 tests (pytest)
```

## Tests

```bash
pip install -e ".[dev]"
pytest evgamelib/tests/ -v
```

## Requisitos

- Python >= 3.9
- pygame >= 2.0
- numpy (opcional, para audio_effects)

## Licencia

MIT
