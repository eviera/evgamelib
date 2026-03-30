# evgamelib

Motor de juegos 2D basado en Pygame para juegos de acción y plataformas.

## Instalación

```bash
pip install -e .
```

Con soporte de efectos de audio SID (requiere numpy):

```bash
pip install -e ".[audio]"
```

## Módulos

| Módulo | Descripción |
|--------|-------------|
| `engine` | GameEngine base que compone todos los subsistemas |
| `entity` | Entity, PhysicsEntity, AnimatedEntity - clases base |
| `camera` | SnapCamera - cámara con snap a viewport |
| `collision` | Colisión pixel-perfect, por esquinas, AABB, búsqueda binaria |
| `input_manager` | InputManager - teclado + gamepad con dead zones |
| `sound_manager` | SoundManager - sonidos nombrados, loops, beeps |
| `audio_effects` | SIDEmulator - emulación de audio Commodore 64 |
| `tilemap` | TileMap - mapas de tiles con bandas de ancho variable |
| `rendering` | RenderPipeline - multi-surface, fullscreen, aspect ratio |
| `state` | StateMachine + GameState - máquina de estados |
| `scores` | HighScoreManager - persistencia JSON de high scores |
| `text` | Texto con outline y textos flotantes |
| `constants` | Colores y estados genéricos |

## Uso rápido

```python
import evgamelib

engine = evgamelib.GameEngine(
    game_w=512, game_h=256,
    render_scale=1.5, hud_height=80,
    scores_file="scores.json"
)
engine.init()
engine.run()
```

## Tests

```bash
pip install -e ".[dev]"
pytest evgamelib/tests/ -v
```
