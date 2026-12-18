# Jade Pass · 玉关 | Godot 4.8

[简体中文](README.zh-CN.md) · [HTML5 edition](https://github.com/Wanghl-WHU/JadePass-HTML5) · [MIT](LICENSE)

Build a Chinese fantasy RPG courtyard with **302 assets and 161 reusable Godot scenes**. The playable demo includes eight heroes, five bosses, 25 companions and four-direction spellcasting.

![Jade Pass courtyard in Godot](JadePass.png)

## Run the demo

1. [Download the complete source project](JadePass-v0.4.1.zip?raw=true). If you downloaded the whole repository, also unpack the inner project ZIP.
2. In Godot 4.8, import the extracted `project.godot`. Allow the first texture import to finish.
3. Press F5. Walk through the gate to test depth sorting, or press F to enable enemies.

| Input | Action |
|---|---|
| WASD / arrows, Shift | Walk, run |
| J / Space | Basic attack |
| 1–4 | Fireball, ice, lightning, magic circle |
| Q / E | Previous / next hero |
| F, G, B, P | Toggle pursuit, change wave, change boss, cycle companions |
| F2 / F3 | Character gallery / attack and spell comparison |
| R | Restart |

![Sword, spear, fists, fan, daggers, bow, talisman and lute](JadePass-Spells.png)

## Reuse individual assets

The ZIP contains editable GDScript, scenes, textures, TileSet resources and tests. See [catalog.csv](catalog.csv) for stable IDs, paths, sheet dimensions and single-frame anchors. The count excludes alternate animations, tiles and mirrors.

- Copy the entire `jade/` folder into your project's `res://` root. Instance a scene such as `res://jade/cast/monk.tscn` under a Y-sorted Node2D. Use nearest-neighbor filtering and integer scaling.
- Connect the hero's `impact(kind, target)` signal to your combat logic. The target is in parent coordinates. See `demo.gd` for attack resolution. Kinds 0–4 select slash and the four spells, 5 fires an arrow, 6 checks fist contact, and 7 releases a lute wave.
- In `jade/magic/*_cast.png`, six 64×64 frames form three pairs for down, right and up. Mirror right for left. The foot anchor is (32,60). Each pair contains preparation and release. Seven heroes use separate fall sheets. The swordsman uses the last two frames of `actions.png`.
- Assign `jade/terrain.tres` to a TileMapLayer. Source 0 includes grass and paving. In source 1, rows 0, 4 and 5 are animated water, dirt and cliffs. For borders facing grass add north 1, east 2, south 4 and west 8 to select the column.

![Directional spell poses and the five bosses](JadePass-Directions.png)

## Scope and checks

NPCs are front-facing with proximity signals. Pets follow without independent combat. Most enemies use front-facing sheets. The demo uses straight-line pursuit, and arrows do not check walls. Pickups demonstrate collection without inventory persistence.

After import, run these commands in the extracted project using a Godot executable on your PATH. Each test prints PASS on success.

```sh
godot --headless --script verify.gd --fixed-fps 60 --quit-after 480
godot --headless --script check_cast.gd --fixed-fps 60 --quit-after 1700
godot --headless --script check_spells.gd --fixed-fps 60 --quit-after 6500
godot --headless --script check_basic.gd --fixed-fps 60 --quit-after 650
```

Art was created with AI assistance, then sliced, palette-mapped and aligned for gameplay. The code and artwork are provided under MIT. Keep the [license notice](LICENSE) when redistributing.
