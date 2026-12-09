<h1 align="center">
<img src="addons/rich_text_3d/rich_text_3d.svg" width="60" alt="RichText3D icon"><br>
RichText3D for Godot
</h1>

<p align="center">
  <a href="https://store-beta.godotengine.org/asset/mszylkowski/richtext3d/"><img src="https://img.shields.io/badge/Godot_Asset_Library-RichText3D-478CBF?style=for-the-badge&logo=godotengine&logoColor=white" alt="Godot Asset Library"></a>
  <img src="https://img.shields.io/badge/Godot-4.x-478CBF?style=for-the-badge&logo=godotengine&logoColor=white" alt="Godot 4.x">
  <img src="https://img.shields.io/badge/Version-0.1.3-FBBC04?style=for-the-badge" alt="Version 0.1.3">
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License"></a>
</p>

**A performant 3D [BBCode](https://docs.godotengine.org/en/4.4/tutorials/ui/bbcode_in_richtextlabel.html) renderer for [Godot 4](https://godotengine.org/).**  
`RichText3D` extends `MeshInstance3D` to bring the core features of Godot's 2D `RichTextLabel` into 3D space with crisp spatial typography, automatic wrapping, and on-demand rendering.

![RichText3D 3D BBCode Animation](https://raw.githubusercontent.com/mszylkowski/rich-text-3d-godot/main/screenshots/animation.gif)

---

## Features

- Can be added directly from the **Create New Node** dialog as `RichText3D`.
- Renders **BBCode in real time** onto a 3D plane (`MeshInstance3D`).
- Supports **all standard BBCode** features: `[color]`, `[b]`, `[i]`, `[img]`, `[table]`, `[font]`, `[font_size]`, etc. (see [Godot BBCode Docs](https://docs.godotengine.org/en/4.4/tutorials/ui/bbcode_in_richtextlabel.html#reference)).
- Exposes **adjustable resolution** (`px/unit`), physical world `size`, and virtual `text_width` with automatic text wrapping.
- **Horizontal and vertical alignments** match 2D `RichTextLabel`.
- **Performance-first rendering**: re-renders only when properties change (at most once per frame).
- Optional **continuous rendering** (`render_continuously = true`) for animated BBCode effects.
- Keeps your scene tree and `.tscn` files clean — no hidden child node clutter.
- Preserves custom edits to the `StandardMaterial3D` in `material_override`.

---

## Installation

### Option 1: Godot Asset Library (Recommended)
Install directly from the **[Godot Asset Library](https://store-beta.godotengine.org/asset/mszylkowski/richtext3d/)** or search for **RichText3D** inside the Godot Editor's AssetLib tab.

### Option 2: Manual Installation
1. Download or clone this repository.
2. Copy `addons/rich_text_3d/` into your project's `addons/` folder.
3. Open **Project → Project Settings → Plugins** and enable **RichText3D**.
4. Add a **`RichText3D`** node to any 3D scene via **Add Child Node**.

---

## Usage & Inspector Properties

```gdscript
var label := RichText3D.new()
label.text = "[b][color=#FBBC04]Hello[/color][/b] from [i]3D space[/i]!"
label.font_size = 32
label.billboard_mode = 2 # Enabled
add_child(label)
```

| Property | Group | Default | Description |
| :--- | :--- | :--- | :--- |
| `text` | Root | `""` | BBCode-formatted multiline string. |
| `horizontal_alignment` | Formatting | `Center` (`1`) | `Left`, `Center`, `Right`, or `Fill`. |
| `vertical_alignment` | Formatting | `Center` (`1`) | `Top`, `Center`, `Bottom`, or `Fill`. |
| `visible_ratio` | Formatting | `1.0` | Fraction of characters displayed (`0.0` to `1.0`, great for typewriter effects). |
| `font` / `font_size` | Font | Default / `16` | Custom `Font` resource and base size. |
| `outline_size` / `outline_color` | Outline | `0` / `Color.BLACK` | Text outline thickness (`0`–`20`) and color. |
| `size` | Render options | `Vector2(0.7, 0.5)` | Physical mesh size in Godot world units. |
| `resolution` | Render options | `1000.0` | Render density in pixels per world unit (`100`–`2000`). |
| `text_width` | Render options | `350.0` | Virtual wrap width in pixels (`100`–`2000`). |
| `max_texture_size` | Render options | `Vector2(2048, 2048)` | Maximum internal SubViewport texture dimensions. |
| `render_continuously` | Render options | `false` | Enable every-frame updates for animated BBCode effects (use with care). |
| `unshaded` | 3D Settings | `true` | Renders text unlit by scene lights. |
| `billboard_mode` | 3D Settings | `Disabled` (`0`) | `Disabled`, `Y-Billboard`, or `Enabled`. |
| `face_orientation` | 3D Settings | `Face Z` (`1`) | Plane facing axis (`Face X` or `Face Z`). |

---

## Advanced Notes & Workarounds

- **Custom [Text Effects](https://docs.godotengine.org/en/4.4/tutorials/ui/bbcode_in_richtextlabel.html#text-effects):** Disabled by default because rendering is triggered on property changes. To add custom effects, enable `render_continuously = true` and extend `RichText3D`:
  ```gdscript
  @tool
  class_name MyCoolText
  extends RichText3D

  func _init() -> void:
      _text_2d.custom_effects = [...]
  ```
- **Custom `ShaderMaterial`s:** Fork `addons/rich_text_3d/rich_text_3d.gd` and bind the viewport texture to your shader uniform using `set_shader_parameter(...)`.

---

## Showcase

![Create RichText3D Node in Godot](https://raw.githubusercontent.com/mszylkowski/rich-text-3d-godot/main/screenshots/create_node.png)

![RichText3D Inspector Properties](https://raw.githubusercontent.com/mszylkowski/rich-text-3d-godot/main/screenshots/inspector.png)
