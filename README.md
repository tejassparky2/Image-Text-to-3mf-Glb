# Image & Text to 3MF + GLB: multi-colour 3D print files from a picture or a name

![Picture or name to multi-colour 3D print: a peacock name keychain design turned into a coloured 3MF](docs/images/banner.png)

[![selftest](https://github.com/tejassparky2/Image-Text-to-3mf-Glb/actions/workflows/selftest.yml/badge.svg)](https://github.com/tejassparky2/Image-Text-to-3mf-Glb/actions/workflows/selftest.yml)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Slicers](https://img.shields.io/badge/slicers-Bambu%20Studio%20%7C%20OrcaSlicer%20%7C%20PrusaSlicer%20%7C%20Cura-orange)

Got a logo, a drawing or just a name, and want it printed in colour? This turns it into a **multi-colour 3MF that
opens already painted** in Bambu Studio, OrcaSlicer and its forks. No hand painting, no fiddly part assignment.
It also writes a **coloured GLB** you can show anyone in a browser or on a phone, and **one STL per colour** for
PrusaSlicer, Cura and every other slicer.

It's free, it runs on your own computer, and it needs plain Python. No AI 3D model, no credits, no upload. The
letters and shapes come straight from your text or picture, so the print matches them exactly.

Good for **name keychains, name plates, door signs, desk signs, logo plaques, coasters, fridge magnets, bookmarks,
display bases** and most of the flat multi-colour things you see on MakerWorld and Printables.

---

## What it makes

| | |
|---|---|
| ![Multi-colour peacock name keychain 3MF built from a ChatGPT flat vector design](docs/images/peacock_keychain_render.jpg) | ![Three-colour name keychain with outline made from text in one command](docs/images/maya_keychain_render.jpg) |
| **From a picture:** a ChatGPT design turned into a 4-colour keychain. 69.5 x 22.8 x 4.6 mm, sliced at 37 min | **From text:** `text_to_3mf.py "Maya" --colors "navy,white,pink"`. One command, any font |
| ![Two-line door sign 3MF with raised white letters on a blue plate](docs/images/door_sign_render.jpg) | ![Round cobblestone display base with standing red name and a quote around the side, made in Blender](docs/images/round_base_render.jpg) |
| **Door / desk sign:** two lines, rounded plate, no hole | **Display base (Blender):** cobblestones, a standing name and a quote round the side |

These are product renders of the real files, in the real filament colours (`blender_render_3mf.py`).

---

## Quick start (2 minutes)

You need [Python 3.10 or newer](https://www.python.org/downloads/). Then:

```sh
git clone https://github.com/tejassparky2/Image-Text-to-3mf-Glb.git
cd Image-Text-to-3mf-Glb
python -m pip install -r requirements.txt
python tests/selftest.py            # optional: 24 checks, about 30 s, should end with ALL PASSED
```

**A name keychain from text:**

```sh
python scripts/text_to_3mf.py "ALEX" -o alex.3mf --colors "black,white,red" --glb alex.glb
```

Open `alex.3mf` in Bambu Studio or OrcaSlicer. It's already coloured: black plate, white letters, red outline,
keyring hole on the left, 60 mm wide. Slice and print. In our test it sliced to 23 minutes and about 4 g of filament.

**A keychain or sign from your own picture (PNG or JPG):**

```sh
python scripts/image_to_3mf.py my_logo.png -o logo.3mf --width 70 --palette "#111111,#F5F5F5,#D62828" --glb logo.glb
```

`--palette` lists the filament colours you'll use, plate colour first. Leave it out and the tool picks `--colors N`
colours by itself, but naming them gives cleaner edges.

---

## Make it look great: design first, then build

Plain text on a plate is fine. A *designed* keychain sells. The best results come from asking an image AI (ChatGPT,
Gemini, Copilot, Midjourney, any of them) for a **flat vector design** that follows 3D-printing rules, then turning
that picture into the 3MF.

You don't have to write that prompt yourself:

```sh
python scripts/design_prompt.py --object keychain --text "ALEX" --theme "peacock feathers curling round the name" \
    --colors "black,royal blue,grass green,golden yellow" --style elegant --size 70
```

It prints a prompt to paste into the image AI. The prompt asks for:
- exactly your colours, flat, with no gradients and no shading;
- lines thick enough for a 0.4 mm nozzle;
- a die-cut outline;
- a real empty keyring hole;
- a background colour that can't be confused with a white part.

Download the picture, then:

```sh
python scripts/image_to_3mf.py design.png -o keychain.3mf --width 70 \
    --palette "#0E0E10,#01387B,#00B51B,#FFCC33" --heights "#FFCC33:1.6:1.0"
```

The peacock keychain above was made exactly like this; ChatGPT got the design right on the first try. Objects it has
presets for: `keychain, name_board, door_sign, coaster, logo_plaque, magnet, bookmark, pen_stand_panel, base_front`.

---

## Works with your printer, whatever it is

| Your setup | What to use |
|---|---|
| **Bambu Lab AMS / AMS lite, Snapmaker U1, tool changers, IDEX** in Bambu Studio or OrcaSlicer | the painted 3MF as it comes. Nothing to assign |
| **Prusa MMU, PrusaSlicer, Cura, Simplify3D**, any multi-extruder slicer | add `--stl-dir parts/`: you get **one closed STL per colour**. Load them together as one multi-part object and give each part its filament |
| **Single nozzle, no colour changer** (most printers) | add `--swap-step 0.6`: every colour becomes its own layer, and the tool prints the **exact heights to pause and change filament** |
| **One colour only** | any of the above with one filament; the raised design still reads by shadow |

Any number of colours works, up to 16 (the most a painted 3MF can hold). The first colour is the plate.

**Loading the STL parts:**
- **PrusaSlicer:** drag all the STLs in at once and answer **Yes** to "load as a single object with multiple parts".
- **Cura:** load them all, select all, press **Ctrl+Alt+G** (merge models), then set each part's extruder.

The parts are built pocket-and-plug, so they never overlap. Their volumes add up exactly to the single painted
model; the self-test checks this.

---

## Share it: coloured GLB

A 3MF opens only in a slicer. A **GLB** opens almost everywhere, in colour:
- web viewers like [gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com/), or `<model-viewer>` on your
  shop page;
- Windows 3D Viewer;
- Android AR (Scene Viewer);
- Blender and game engines;
- the 3D preview on most marketplaces.

It's handy for showing a customer or a friend the object before you print it.

```sh
python scripts/export_glb.py keychain.3mf keychain.glb      # any painted 3MF, from any tool
# or add --glb keychain.glb to text_to_3mf.py / image_to_3mf.py / parts_to_3mf.py
```

Each filament becomes its own material, the model is at real size and stands upright on the floor. Blender's own glTF
importer reads our test files back at the exact millimetre size. iPhone AR wants USDZ: convert the GLB with Apple's
Reality Converter. A GLB is for looking; always print from the 3MF.

---

## Use it with Claude Code (just ask in plain words)

This repo is also a [Claude Code](https://claude.com/claude-code) **skill**. Clone it into your skills folder:

```sh
git clone https://github.com/tejassparky2/Image-Text-to-3mf-Glb.git ~/.claude/skills/text-image-to-3mf
```

Then just ask, for example: *"make me a name keychain for Riya in purple and white"*, *"turn this logo into a
4-colour coaster"*, or *"design a cricket-themed name board for my son"*. Claude reads [`SKILL.md`](SKILL.md) and
runs the whole thing:
1. asks what you want;
2. writes the image-AI prompt;
3. checks the picture you bring back;
4. builds the 3MF;
5. renders it;
6. slices it to check.

`SKILL.md` also covers the OpenSCAD and Blender routes, mechanical parts and every lesson we learned the hard way.

---

## All the tools

| Script | What it does | Needs |
|---|---|---|
| `scripts/text_to_3mf.py` | text to keychain, name tag or sign, any font, 2-3 colours | Python |
| `scripts/image_to_3mf.py` | picture (PNG/JPG, transparent PNG fine) to a moulded multi-colour relief | Python |
| `scripts/design_prompt.py` | writes the image-AI prompt with the print rules built in | Python |
| `scripts/export_glb.py` | painted 3MF to coloured GLB | Python |
| `scripts/parts_to_3mf.py` | one STL per colour (from OpenSCAD, Blender, anything) to one painted 3MF | Python |
| `scripts/top_view.py` | quick top or front picture of a painted 3MF in its filament colours | Python + matplotlib |
| `scripts/blender_render_3mf.py` | product-photo render of any painted 3MF | [Blender](https://www.blender.org/) |
| `scripts/blender_round_base.py` | round cobblestone display base, standing name, quote round the side | Blender 4.5+ |
| `templates/name_keychain.scad` | name keychain with exact numbers | [OpenSCAD](https://openscad.org/) |
| `templates/inlay_plaque.scad` | plaque / sign / clock dial with coloured inlays | OpenSCAD |
| `templates/pen_stand.scad` | hexagonal pen cup with an inlaid name | OpenSCAD |

Every script has a real `--help`.

---

## Tips that save a failed print

- **Lines at least 0.45 mm wide** (one nozzle line). The tools merge anything thinner into the colour next to it and
  tell you how much.
- **Letters at least 5 mm tall** for a keychain, and keep the plate 3 mm thick or it bends.
- **Keyring hole at least 4 mm.** The tool keeps a solid 2 mm ring round it.
- **Print flat, face up, no supports.** Everything here is designed for that.
- **Look before you print:** run `top_view.py file.3mf top.png` and check every letter, then look at the slicer
  preview. A file can pass every mesh check and still need a tweak.

---

## FAQ

**How do I turn a PNG into a multi-colour 3MF for a Bambu Lab AMS?**
`python scripts/image_to_3mf.py art.png -o art.3mf --width 60 --palette "<your filament hexes>"`. The file opens in
Bambu Studio already painted. Check that the filament slots match your AMS and print.

**Does it work with PrusaSlicer or Cura?**
Yes. Add `--stl-dir parts/` to get one STL per colour, then load them as one multi-part object (see above).

**I only have a single-nozzle printer. Can I still print in colour?**
Yes. Add `--swap-step 0.6`. Each colour becomes its own layer, and the script prints the heights where you pause and
swap filament (in your slicer: right-click the layer slider, "Add pause" or "Change filament").

**Can I use my own font?**
Yes: `--font "Comic Sans MS"` (a family name) or `--font path/to/font.ttf`. Chunky fonts print best.

**Is this "AI 3D"?**
No. Nothing is guessed in 3D. The image AI is optional and only draws the flat design; the 3D geometry is computed
exactly from it.

**Why GLB as well?**
To show the model to people who don't have a slicer: in a browser, on a phone, on a shop page.

**Can I sell what I make?**
The tool is MIT licensed, so yes. Just don't put other people's trademarks or characters on things you sell.

---

## How well tested is it?

We report what was measured, not what we hope:
- **Self-test:** `tests/selftest.py` builds objects through every Python route and checks them. GitHub Actions runs it
  on Windows, macOS and Linux with Python 3.10 and 3.13 on every push.
- **Meshes:** every output is closed (0 open edges). Per-colour STL volumes add up to the painted body to the cubic
  millimetre.
- **Slicing:** sliced in OrcaSlicer with a 0.4 mm nozzle and 0.20 mm layers:
  - text keychain: 23 min;
  - peacock keychain: 37 min;
  - round base: 2 h 28.
- **Opening the files:** the painted 3MF opens coloured in Bambu Studio, OrcaSlicer and Snapmaker Orca.
- **GLB:** read back by Blender's glTF importer and by trimesh.
- **Not yet checked by us:**
  - loading the STL parts in PrusaSlicer and Cura by hand;
  - phone AR viewers;
  - physical prints of every example.

  Reports are very welcome.

---

## Roadmap: ideas and help wanted

- SVG input (logos without converting them to PNG first)
- magnet pocket and screw-hole options for fridge magnets and wall signs
- native PrusaSlicer painted 3MF (`slic3rpe:mmu_segmentation`), so PrusaSlicer users can skip the STL step
- text that follows a curve, and two-sided keychains
- a small web page (drag a picture in, get a 3MF and a 3D preview back)
- right-to-left and Indic text shaping out of the box (works today only where Pillow has libraqm)

Open an issue with what you'd like to make. Real use cases decide what gets built next.

## Contributing

Pull requests are welcome. Please run `python tests/selftest.py` first, and if you fix a failure, add a check for it.
Every rule in this repo started as a print that went wrong, and the notes in [`SKILL.md`](SKILL.md) say which.
If you print something with it, a photo in an issue makes our day.

## License

[MIT](LICENSE). Use it, change it, sell what you print.

<sub>Keywords: image to 3MF, PNG to 3MF, JPG to 3MF, text to 3MF, text to STL, logo to 3D print, multi-colour /
multicolor 3D printing, name keychain generator, custom keychain STL, name plate generator, door sign 3D print, Bambu
Lab AMS, AMS lite, OrcaSlicer, Bambu Studio, PrusaSlicer MMU, Cura multi extruder, Snapmaker U1, filament swap, paint
color 3MF, GLB export, glTF, Claude Code skill, MakerWorld, Printables.</sub>
