# Vision settings

Every Vision setting, its default and what it does. Each one has a sensible default, so you only need to change what you want different.

## Changing a setting

Open Vision's window from its dock icon, or with `/vision window` or `/av window`, and press **Settings**. Pick a category on the left; each setting shows its value, where that value comes from, and a **Reset** button that puts the default back. A line at the bottom explains the setting you're changing.

- **Advanced:** the [advanced settings](#advanced-settings) are listed only with the **Advanced** switch on. They fine-tune timing and limits, and most players never need them.
- **Saved for:** chooses whether a change applies to this character only or to every character on the server. A setting saved for the character wins over one saved for the server, which wins over the default.
- **Search:** the field at the top finds a setting by name or by what it does.

You can also change a setting in chat, with `/vision` or `/av`:

- `/vision set <setting> <value>` or `/av set <setting> <value>` saves it for the character.
- `/vision set server <setting> <value>` or `/av set server <setting> <value>` saves it for every character on the server.
- `default` in place of a value puts the default back.
- `/vision settings list` or `/av settings list` lists every setting and its value.

## Contents

- [Settings](#settings)
  - [Items](#items)
  - [Labels](#labels)
  - [Searches](#searches)
  - [HUD](#hud)
  - [Terrain](#terrain)
- [Advanced settings](#advanced-settings)
  - [Items](#items-1)
  - [Labels](#labels-1)
  - [HUD](#hud-1)
  - [Terrain](#terrain-1)
  - [Reports](#reports)

## Settings

Shown in the settings window with the Advanced switch off.

### Items

What Vision looks for, how far, and what happens when it finds something.

| Setting | Default | Values | What it does |
|---|---|---|---|
| **Items**<br>`items.on` | on | off, on | Search the world for what the searches describe, label each find and say in chat when one appears. |
| **Range**<br>`items.range_m` | 150 m | 25 to 300 m | The furthest a match counts as a find, measured flat from the character. |
| **Chat alerts at once**<br>`alerts.per_pass` | 3 lines | 0 to 20 lines | The most finds told in chat at once. Any more are told as one line, "and N more". 0 tells none. |
| **Ignore lasts**<br>`ignore.lasts` | log off | leaves view, log off, always | How long Ignore sets a find aside: until it leaves view (past the range and its margin, or gone), until the character logs off, or always. An ignored find stays listed, faded, but isn't labelled and doesn't alert. |

### Labels

The names and gems Vision puts over finds in the world.

| Setting | Default | Values | What it does |
|---|---|---|---|
| **Labels**<br>`labels.on` | on | off, on | Put each find's name and distance over it in the world, in its search's colour. |
| **Marks**<br>`marks.on` | on | off, on | Put a diamond over each labelled find in the world, in its search's colour. |

### Searches

Who shares the list of searches.

| Setting | Default | Values | What it does |
|---|---|---|---|
| **Searches**<br>`searches.shared` | shared | character, shared | Shared: every character uses the same searches. Character: this character keeps a list of its own. Set it for the character to give just that one its own list. |

### HUD

The list of nearest finds on screen, and the toasts for new ones.

| Setting | Default | Values | What it does |
|---|---|---|---|
| **HUD**<br>`hud.on` | on | off, on | Show the finds over the world, nearest first, each with its distance and an arrow pointing to it from where the character faces. Hover a find for Select and Ignore, or click its name to select it. Hidden while nothing is found. |
| **HUD opacity**<br>`hud.opacity_percent` | 80% | 20 to 100% | How solid the HUD's chips are. The text stays solid. |
| **HUD size**<br>`hud.size_percent` | 100% | 50 to 200% | How large the HUD is drawn, on top of the game's UI Scale. |
| **HUD rows**<br>`hud.max_rows` | 8 rows | 1 to 12 rows | The most finds the HUD shows, nearest first; the rest are counted on a last chip, "+3 more". |
| **Toasts**<br>`hud.toasts` | on | off, on | Tell each new find at the top of the screen for a few seconds, as well as in chat. Only finds whose search alerts, and that aren't ignored. |
| **Toast time**<br>`hud.toast_ms` | 4000 ms | 1000 to 30000 ms | How long a toast stays up. |

### Terrain

Shading the ground you can't walk on: slopes too steep to climb and the open sea.

| Setting | Default | Values | What it does |
|---|---|---|---|
| **Terrain**<br>`terrain.on` | off | off, on | Shade the outdoor ground the character can't cross: slopes too steep to stand on, and the open sea. Lake and shore water can be waded, so it isn't shaded. |
| **Terrain range**<br>`terrain.range_m` | 100 m | 0 to 250 m | How far from the character impassable ground is shaded in full, measured flat. 0 shades nothing. The client draws nothing past 250 m from the camera. |
| **Fade past the range**<br>`terrain.fade_m` | 24 m | 0 to 100 m | Past the range, the shading fades out over this distance instead of stopping at a hard edge. Its edge line stops at the range. 0 cuts it off. |
| **Shading strength**<br>`terrain.fill_percent` | 30% | 0 to 100% | How opaque the shading over impassable ground is. 0 leaves only its edge line. |
| **Edge width**<br>`terrain.edge_cm` | 15 cm | 0 to 100 cm | How wide the solid line is where impassable ground meets ground that can be crossed. 0 draws no line. |
| **Land colour**<br>`terrain.land_color` | #FF2828 | any colour, `#RRGGBB` | The colour of the shading and its edge line over slopes too steep to stand on. |
| **Water colour**<br>`terrain.water_color` | #FF2828 | any colour, `#RRGGBB` | The colour of the shading and its edge line over the open sea. |

## Advanced settings

Shown in the settings window with the Advanced switch on. They fine-tune timing and limits; most players never need them.

### Items

| Setting | Default | Values | What it does |
|---|---|---|---|
| **Leaving margin**<br>`items.leave_margin_m` | 10 m | 0 to 100 m | A find goes only once it is this much past the range, so something at the edge doesn't come and go, and alert again, with every step. |
| **Measuring interval**<br>`items.measure_ms` | 250 ms | 50 to 5000 ms | How often the distance to each match is measured again. Matching itself happens when an object appears or changes. Shorter keeps distances fresher and costs more. |
| **Most kept ignored**<br>`ignore.always_max` | 500 finds | 10 to 10000 finds | How many finds ignored always each character keeps. Ignoring one more forgets the oldest. |
| **Finds listed**<br>`found.rows` | 100 rows | 1 to 500 rows | The most finds the Found page lists: the others nearest first, then the ignored. Labels, alerts and the log aren't limited by this. |
| **Window refresh**<br>`window.refresh_ms` | 250 ms | 50 to 5000 ms | How often the window's distances and lists update while it's open, and how soon it notices being opened. Faster costs more tick time. |

### Labels

| Setting | Default | Values | What it does |
|---|---|---|---|
| **Most labels**<br>`labels.max` | 64 labels | 1 to 256 labels | The most finds labelled at once, nearest first. The client allows a plugin 256. |
| **Label height**<br>`labels.height_cm` | 20 cm | 0 to 500 cm | How far above the object its label floats. |
| **Label fade**<br>`labels.fade_m` | 20 m | 0 to 100 m | How far past the range a label still shows as it fades, measured from the camera. |
| **Mark size**<br>`marks.size_pt` | 18 pt | 8 to 64 pt | How large each find's diamond is drawn. |
| **Marks through walls**<br>`marks.through_world` | on | off, on | Draw a find's diamond through walls and hills, so one behind a rise still shows. Off hides it while anything stands in the way. |

### HUD

| Setting | Default | Values | What it does |
|---|---|---|---|
| **HUD refresh**<br>`hud.refresh_ms` | 250 ms | 50 to 5000 ms | How often the HUD checks whether what it shows has changed. It repaints only when it has. Faster costs more tick time. |
| **HUD side**<br>`hud.side` | right | right, left | Which side of the screen the HUD is measured from. Its chips line up on that side and grow away from it. |
| **HUD from the side**<br>`hud.x_pt` | 20 pt | 0 to 8000 pt | How far the HUD sits in from its side of the screen. Ctrl+drag the HUD to change it. |
| **HUD from the top**<br>`hud.y_pt` | 200 pt | 0 to 8000 pt | How far down from the top of the screen the HUD sits. Ctrl+drag the HUD to change it. |
| **Toasts at once**<br>`hud.toasts_max` | 3 toasts | 1 to 6 toasts | The most toasts up at once. Any more are counted on one last chip, "and 4 more". |
| **Toasts from the top**<br>`hud.toast_y_pt` | 40 pt | 0 to 8000 pt | How far down from the top of the screen the toasts sit, centred. |

### Terrain

| Setting | Default | Values | What it does |
|---|---|---|---|
| **Rebuild after moving**<br>`terrain.rebuild_m` | 10 m | 1 to 100 m | How far the character moves before the shading is worked out and sent again. Shorter keeps its far edge closer to the range and costs more. |
| **Terrain check interval**<br>`terrain.check_ms` | 250 ms | 50 to 5000 ms | How often the character's place is checked to decide whether the shading is built again. |
| **Shading lift**<br>`terrain.fill_lift_cm` | 10 cm | 0 to 100 cm | How far the shading floats above the ground, so the ground doesn't hide it. Too little and it flickers; too much and it hovers. |
| **Edge lift**<br>`terrain.edge_lift_cm` | 15 cm | 0 to 100 cm | How far the edge line floats above the ground. |
| **Landblocks kept**<br>`terrain.landblocks_kept` | 32 landblocks | 9 to 1024 landblocks | How many landblocks' ground is kept once read, so walking back doesn't read them again. Each is about half a kilobyte. |

### Reports

| Setting | Default | Values | What it does |
|---|---|---|---|
| **Report detail**<br>`report.level` | debug | error, warn, info, debug, trace | In a player build, how much is kept for a problem report (`/vision report` or `/av report`). Lower levels are never kept at all. Development builds use the log level instead. |
| **Report length**<br>`report.records` | 20000 records | 1000 to 200000 records | In a player build, how many of the latest records are kept in memory for a problem report; the oldest go first. More covers a longer stretch of play and takes more memory. Development builds use the log queue size instead. |
| **Reports kept**<br>`report.kept` | 5 reports | 1 to 50 reports | How many problem reports stay in Vision's data folder; writing one more deletes the oldest. |
