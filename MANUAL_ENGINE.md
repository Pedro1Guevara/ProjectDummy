# Manual del Undertale Engine
> Versión del engine: `v0.6.0` | Motor: GameMaker | Autor base: TML

---

## Tabla de Contenidos

1. [Estructura del Proyecto](#1-estructura-del-proyecto)
2. [Sistema de Batalla](#2-sistema-de-batalla)
3. [Sistema de Diálogo y Texto](#3-sistema-de-diálogo-y-texto)
4. [Movimiento en el Overworld](#4-movimiento-en-el-overworld)
5. [Sistema de Guardado y Carga](#5-sistema-de-guardado-y-carga)
6. [Sistema de Encuentros](#6-sistema-de-encuentros)
7. [Sistema de Items](#7-sistema-de-items)
8. [Sistema de Input](#8-sistema-de-input)
9. [Sistema de Música (BGM)](#9-sistema-de-música-bgm)
10. [Sistema de Animaciones/Tweens](#10-sistema-de-animacionestweens)
11. [Localización e Idiomas](#11-localización-e-idiomas)
12. [Rooms del Proyecto](#12-rooms-del-proyecto)
13. [Macros y Constantes Globales](#13-macros-y-constantes-globales)
14. [Objetos Principales](#14-objetos-principales)

---

## 1. Estructura del Proyecto

```
ProjectDummy/
├── objects/        → 59 objetos (battle, UI, overworld, etc.)
├── scripts/        → 289 scripts organizados por sistema
├── rooms/          → 8 rooms
├── sprites/        → 68 sprites
├── sounds/         → 28 sonidos
├── fonts/          → 4 fuentes
├── tilesets/       → 3 tilesets
└── datafiles/
    └── locale/english/string/   → 5 archivos JSON de localización
```

Los scripts están organizados con prefijos por sistema:
`Anim_*`, `BGM_*`, `Battle_*`, `Dialog_*`, `Encounter_*`, `Input_*`, `Item_*`, `Player_*`, `Storage_*`, `Lang_*`

---

## 2. Sistema de Batalla

El sistema es una **máquina de estados** centralizada en el objeto `battle`.

### Estados (Macro_Battle → `BATTLE_STATE`)

| Estado | Descripción |
|---|---|
| `MENU` | El jugador elige acción (FIGHT, ACT, ITEM, MERCY) |
| `DIALOG` | El enemigo habla / se muestra texto |
| `TURN_PREPARATION` | El tablero se anima a la posición del turno |
| `IN_TURN` | El alma esquiva balas en tiempo real |
| `BOARD_RESETTING` | El tablero regresa al centro para el siguiente menú |
| `RESULT` | Fin de batalla (victoria o derrota) |

### Flujo General

```
Encuentro → room_battle → battle (inicializa datos) →
MENU → DIALOG → TURN_PREP → IN_TURN → BOARD_RESET → (vuelve a MENU o RESULT)
```

### Opciones del Menú

- **FIGHT** — Ataca a un enemigo. Anima el cuchillo, calcula daño.
- **ACT** — Acción especial (perdonar, interactuar con el enemigo).
- **ITEM** — Usa un consumible del inventario.
- **MERCY** — Perdonar (si el enemigo está listo) o huir.

### Objetos clave de batalla

| Objeto | Rol |
|---|---|
| `battle` | Manager principal, controla la máquina de estados |
| `battle_board` | El tablero donde el alma se mueve |
| `battle_soul` | El alma del jugador (roja/blanca) |
| `battle_bullet` | Balas enemigas |
| `battle_enemy` | Clase base de los enemigos |
| `battle_turn` | Maneja un turno individual |
| `battle_ui` | Overlay de UI durante batalla |
| `battle_damage` | Texto flotante de daño |
| `battle_fader` | Fundidos de pantalla |

### Dimensiones del tablero (`BATTLE_BOARD`)

```gml
X = 320,  Y = 320          // Centro del tablero
UP/DOWN = 65               // Márgenes verticales
LEFT/RIGHT = 283           // Márgenes horizontales
```

### Scripts principales

```gml
Battle_SetState(state)     // Cambia el estado del manager
Battle_SetMenu(menu)       // Cambia el submenú activo
Battle_EndMenu()           // Termina la fase de menú
Battle_EndTurn()           // Termina el turno activo
```

---

## 3. Sistema de Diálogo y Texto

El texto se renderiza a través del objeto `text_typer`, que interpreta comandos embebidos en el string.

### Pipeline de un diálogo

```
Dialog_Add("Hola {pause} mundo")  →  Dialog_Start()  →
ui_dialog (crea text_typer)  →  text_typer (imprime carácter a carácter)
```

### Comandos de texto (embebidos en el string)

| Comando | Efecto |
|---|---|
| `{pause}` | Espera input del jugador |
| `{sleep N}` | Pausa N frames sin esperar input |
| `{clear}` | Borra el texto actual de la caja |
| `{end}` | Termina el diálogo |
| `{define VAR VALUE}` | Define una macro local |
| `{insert VAR}` | Inserta el valor de una macro |
| `{font N}` | Cambia la fuente |
| `{scale X}` | Escala el texto |
| `{instant true/false}` | Activa/desactiva aparición instantánea |
| `{shadow true/false}` | Activa/desactiva sombra |
| `{depth N}` | Cambia la profundidad de render |

### Características adicionales

- Sonido de voz por carácter (configurable por personaje)
- Soporte de sprites para caras/retratos
- Posición de la caja: arriba o abajo
- Color por línea
- El jugador puede saltar el texto

### Scripts clave

```gml
Dialog_Add(text)     // Encola un string de diálogo
Dialog_Start()       // Lanza el objeto ui_dialog
Dialog_Clear()       // Vacía la cola
Dialog_Get()         // Obtiene el siguiente texto de la cola
```

---

## 4. Movimiento en el Overworld

El jugador (`char_player`) hereda de `char`. El movimiento es **4 direccional**.

### Direcciones (`DIR` en Macro_Direction)

```gml
DIR.UP    = 90
DIR.DOWN  = 270
DIR.LEFT  = 180
DIR.RIGHT = 0
```

### Cómo funciona el movimiento

Cada dirección tiene un contador de frames: `move[DIR.UP]`, `move[DIR.DOWN]`, etc.

En cada Step:
```
Para cada dirección activa:
  Repite (move_speed × 20) veces:
    Intenta mover 0.05 píxeles
    Si hay colisión con un block → para
  Decrementa el contador
```

Velocidad real: ~2 px/frame → 40 px por ciclo completo de input.

### Sprites por estado

| Variable | Cuándo se usa |
|---|---|
| `res_idle_sprite` | El personaje está quieto |
| `res_move_sprite` | El personaje camina |
| `res_talk_sprite` | El personaje está en diálogo |

El sprite se voltea en X automáticamente para la dirección izquierda.

### Bloqueos de movimiento

El movimiento se puede bloquear individualmente:

```gml
_moveable_dialog    // false mientras hay diálogo activo
_moveable_menu      // false mientras un menú está abierto
_moveable_warp      // false durante transición de room
_moveable_encounter // false durante animación de encuentro
_moveable_box       // false mientras el inventario está abierto
moveable            // toggle maestro
```

### Colisión

- Colisión píxel a píxel contra objetos `block` y `block_corner`.
- Los blocks tienen una flag de habilitado para colisión dinámica.
- Lista de blocks colisionando guardada en `_collision_list`.

---

## 5. Sistema de Guardado y Carga

El sistema usa **3 archivos JSON** con responsabilidades separadas.

### Archivos

| Archivo | Contenido |
|---|---|
| `static.json` | Datos persistentes del jugador (stats, items, plot flags) |
| `dynamic.json` | Datos que persisten entre cargas pero no son "save points" |
| `info.json` | Datos de la ranura de guardado (nombre, LV, tiempo, room) |

### Contenido de `static.json`

```
name, lv, hp_max, hp, atk, def, spd, inv
exp, gold, kills
item_weapon, item_armor, atk_item, def_item, spd_item
plot          → flags de historia (array de booleanos)
room          → última room visitada
time          → tiempo de juego en segundos
inventarios   → items, phones, box1, box2
```

### Scripts

```gml
Storage_SaveGame()    // Guarda static.json + info.json
Storage_LoadGame()    // Carga static.json + dynamic.json
```

### Flujo de guardado

```
Storage_SaveGame()
  → Obtiene room actual y tiempo de juego
  → Escribe LV y nombre en info zone
  → sStatic.SaveToFile()
  → sInfo.SaveToFile()
```

---

## 6. Sistema de Encuentros

Define los datos de una batalla antes de entrar a `room_battle`.

### Registrar un encuentro

```gml
Encounter_Custom(enemy_id, dialog[], bgm, soul_x, soul_y)
```

### Flujo de un encuentro

```
Trigger/zona activa → Encounter_Set() → (animación opcional con !) →
Warp a room_battle → battle lee datos del temp storage → inicia batalla
```

### Animación de encuentro

El objeto `encounter_anim` muestra los signos de exclamación antes de entrar a batalla (igual que en el juego original).

### Scripts clave

```gml
Encounter_Set(data)       // Guarda datos del encuentro en temp storage
Encounter_Start()         // Lanza la transición a room_battle
Encounter_Custom(...)     // Shortcut para crear y lanzar un encuentro
```

---

## 7. Sistema de Items

### Tipos de inventario

| Inventario | Slots |
|---|---|
| `items` | 8 |
| `phones` | 8 |
| `box1` | 10 |
| `box2` | 10 |

### Crear un item personalizado

Los items heredan de `ItemType`. Los métodos a sobrescribir son:

```gml
OnUse()    // Qué pasa al usarlo (ej: Player_Heal(20))
OnInfo()   // Texto de descripción
OnDrop()   // Qué pasa al tirarlo
```

Para items simples existe `ItemTypeSimple` como clase helper.

### Items incluidos de ejemplo

`Dice`, `Stick`, `Bandage`, `Toy Knife`, `Faded Ribbon`, `Phone`

### Scripts clave

```gml
Item_Custom(name, description, ...)    // Registra un item personalizado
Item_GetInventoryItems()               // Retorna el inventario de items
Item_GetInventoryPhones()              // Retorna el inventario de phones
```

---

## 8. Sistema de Input

El input es **abstracto** (no hardcodeado a teclas) con soporte para teclado, gamepad y mouse.

### Bindear una acción

```gml
Input_Bind(action, INPUT_TYPE.KEYBOARD, vk_z)
Input_Bind(action, INPUT_TYPE.GAMEPAD, gp_face1)
```

### Estados de input

```gml
Input_IsPressed(action)   // True solo el primer frame
Input_IsHeld(action)      // True mientras se mantiene
Input_IsReleased(action)  // True al soltar
```

### Sistema de Demo

El engine incluye `demo_recorder` y `demo_player` para grabar y reproducir secuencias de input. Útil para intros automatizadas o testing.

---

## 9. Sistema de Música (BGM)

Hasta **6 slots simultáneos** de audio.

### Scripts principales

```gml
BGM_Play(track, slot, loop)   // Reproduce en un slot
BGM_Stop(slot)                // Para el slot
BGM_Pause(slot)               // Pausa el slot
BGM_Resume(slot)              // Reanuda el slot
BGM_SetPitch(slot, pitch)     // Cambia el pitch
BGM_SetVolume(slot, vol)      // Cambia el volumen
```

Soporta puntos de loop personalizados y transiciones con fade entre pistas.

---

## 10. Sistema de Animaciones/Tweens

El engine tiene su propio sistema de tweening con `Anim_Create`.

### Crear una animación

```gml
anim_id = Anim_Create(
    target,         // Objeto o variable global a animar
    property,       // Propiedad a interpolar (ej: "x", "alpha")
    from,           // Valor inicial
    to,             // Valor final
    duration,       // Duración en frames
    easing,         // Tipo de easing (lineal, cuadrático, seno, etc.)
    delay           // Frames antes de iniciar (opcional)
)
```

### Actualizar

```gml
Anim_Step(anim_id)          // Avanza un frame
Anim_GetValue(anim_id)      // Obtiene el valor interpolado actual
```

Se usa extensamente en la batalla para animar el tablero, el alma y los elementos de UI.

---

## 11. Localización e Idiomas

Los strings están en archivos JSON bajo `datafiles/locale/english/string/`.

### Cargar un string

```gml
Lang_GetString(key)          // Retorna el string del idioma activo
Lang_LoadSprite(key)         // Carga un sprite localizado
Lang_GetFont(key)            // Retorna la fuente del idioma activo
```

### Sistema de macros en strings

Los strings pueden contener variables que se reemplazan en tiempo de ejecución con el sistema de macros de `text_typer` (`{define}` / `{insert}`).

---

## 12. Rooms del Proyecto

| Room | Propósito |
|---|---|
| `room_init` | Inicialización del engine (contiene el objeto `world`) |
| `room_logo` | Pantalla de logo/splash |
| `room_menu` | Menú principal |
| `room_settings` | Menú de configuración y opciones |
| `room_battle` | Arena de batalla (única room para todos los encuentros) |
| `room_gameover` | Pantalla de Game Over |
| `room_shop` | Tienda / gestión de inventario |
| `room_area_0` | Primera área del overworld (ejemplo) |

---

## 13. Macros y Constantes Globales

### Engine (`Macro_Engine`)

```gml
ENGINE_VERSION   = "v0.6.0"
GAME_NAME        = "UNDERTALE Engine"
GAME_AUTHOR      = "TML"
GAME_VERSION     = "v0.0.0"
GAME_SAVE_NAME   = "undertale_engine"
```

### Profundidades (`Macro_Depth`)

```gml
DEPTH_UI.PANEL   = -100
DEPTH_UI.TEXT    = -200
// Batalla tiene su propio set de profundidades desde -100 hasta -1000
```

### Flags de guardado (`Macro_Flag`)

```gml
// Static (datos del jugador)
FLAG_STATIC.NAME, LV, HP_MAX, HP, ATK, DEF, SPD, INV
FLAG_STATIC.EXP, GOLD, KILLS, PLOT, ROOM, TIME, FUN

// Temp (datos volátiles entre rooms)
FLAG_TEMP.ENCOUNTER, BATTLE_ROOM_RETURN, GAMEOVER_SOUL_*
```

---

## 14. Objetos Principales

### Manager Global

| Objeto | Rol |
|---|---|
| `world` | Manager global: tiempo, BGM, animaciones, estado del juego |
| `camera` | Sistema de cámara, sigue al jugador |
| `fader` | Fundidos de pantalla entre rooms |
| `shaker` | Efecto de temblor de pantalla |

### Overworld

| Objeto | Rol |
|---|---|
| `char_player` | Jugador |
| `char` | Clase base de personajes |
| `char_sign` | NPCs / letreros |
| `block` | Colisión sólida |
| `block_corner` | Colisión en esquinas |
| `trigger` | Zona que activa diálogo/eventos al entrar |
| `trigger_warp` | Zona que transiciona a otra room |

### UI

| Objeto | Rol |
|---|---|
| `ui_dialog` | Caja de diálogo |
| `ui_box` | Caja genérica de UI |
| `ui_save` | Menú de guardado |
| `ui_menu` | Menú principal |
| `text_typer` | Motor de renderizado de texto |
| `text_single` | Carácter individual de texto |
| `char_box` | Caja de diálogo con retrato de personaje |
| `closed_captions` | Subtítulos de accesibilidad |

---

*Manual generado a partir del código fuente del engine — versión `v0.6.0`*
