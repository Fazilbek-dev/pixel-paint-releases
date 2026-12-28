# Pixel Paint

Paint pixel-art textures directly on low-poly models in Blender, with UV tools that keep every island on
whole pixels.

- Every click lands on exactly one texture pixel: no blurry brushes, no filtering, no half pixels.
- Paint on the model in the 3D View or flat in the Image Editor, and switch between them with **Ctrl+Alt+T**.
- UVs are laid out at a fixed pixel density, so all faces of a model get the same pixel size.

Requires **Blender 4.2 LTS or newer** (tested on 4.2 LTS and 5.3). Works offline; nothing to install besides the add-on.

---

## Install

1. In Blender: **Edit > Preferences > Get Extensions**, open the menu in the top right corner and choose
   **Install from Disk...**
2. Pick `pixel_paint-<version>.zip`. The add-on is enabled right away.
3. Open the **Pixel Paint** tab in the 3D View sidebar (**N**).

To update later, see [Updates](#updates).

## Quick start

1. Select a mesh. In **Pixel Paint > Texture**, choose a size (for example 64) and click **Create Pixel
   Texture**. The texture uses *Closest* filtering, so pixels stay sharp.
2. In **Pixel Paint > UV**, set **Pixels per Meter** (for example 16) and click **Pixel Unwrap**. The panel
   shows the density the texture really has; if it differs from the setting, **Use** takes it over.
   Every face now gets the same pixel size and every island starts on a whole pixel.
3. Click **Pixel View** to see the texture as it is: exact colors with no lighting, and see-through pixels
   (glass, liquids, leaves) showing what is behind them. It switches the view to Material Preview, the
   scene to the Standard view transform and the add-on's materials to their flat mode. Click again to
   restore your viewport, color and material settings.
4. Click **Paint on Model** (or press **Ctrl+Alt+P** over the 3D View) and paint with the left mouse button
   on any model that has a pixel texture: the model under the mouse is the one painted. The button turns
   into **Stop Painting**; click it (or press Ctrl+Alt+P, Esc or right click) to stop. Painting on the model
   works in Object Mode. Only a click on a model with a pixel texture paints: a click anywhere else
   (empty space, another object, the navigation gizmo, the sidebar) works as usual in Blender. While
   painting you can still save (Ctrl+S), use the View pie (`) and other Ctrl / F-key shortcuts.
5. Save the .blend. Painted textures are packed into the file automatically (can be turned off in the
   add-on preferences). **Pack** / **Save PNG** in the Texture panel do it by hand.

## Painting

The paint tool shows the exact pixels it will change under the cursor before you click.

| Key | Tool | What it does |
|---|---|---|
| P | Pencil | Hard square pixels. At size 1 *Pixel Perfect* removes doubled pixels in L-shaped corners |
| B | Brush | Square, circle or custom brush with opacity |
| E | Eraser | Makes pixels transparent |
| U | Blur | Box blur inside the brush |
| G | Fill | Flood fill with tolerance; by default stays inside the UV island |
| F | Face Fill | Fills the whole face under the cursor |
| I | Eyedropper | Picks a color (or **Alt+click** with any tool) |
| L | Line | Straight pixel line from press to release |
| R | Rectangle | Outline or filled; **Shift** for a square |
| O | Ellipse | Outline or filled; **Shift** for a circle |

The panel groups the tools (Draw / Fill / Shapes) and shows each tool's key. Under the color, the last 8
colors you painted with are kept as swatches: click one to paint with it again.

Other keys while the tool runs: **[** / **]** brush size, **Ctrl+Z** / **Ctrl+Shift+Z** undo / redo,
**Ctrl+Alt+T** switch between the model and the flat texture without leaving the tool. Navigation (middle
mouse, wheel, numpad) works as usual.

On the model:

- A stroke stays on the UV island where it started (**Clip to Island**), so it never jumps across the texture
  to an unrelated island.
- Lines and shapes are drawn in the texture space of the starting face. If you drag past the edge of the
  island, the shape continues as if the face were bigger and is clipped to the island.

**Custom brushes**: in the Paint panel choose the *Custom* shape and add a PNG up to 64×64 pixels. *Mask*
paints the current color in the brush's shape; *Color* paints the brush's own colors. Custom brushes are
packed into the .blend.

**Edit Mode**: select faces and click **Fill Selected Faces** to fill exactly their pixels.

**Undo**: Pixel Paint keeps its own undo history per texture (Blender's undo cannot see pixel changes).
Each stroke, shape or fill is one step; the Paint panel has **Undo** / **Redo** buttons too. The number of steps and the memory limit are in the add-on
preferences (at least 100 steps).

### Palettes

The **Palette** panel (3D View and Image Editor) is a chart of ready colors, one row per hue from light to
dark. Click a swatch to paint with it, also while the paint tool runs; the current color is framed.

- **Color Chart**: full, clean colors. **Pastel**: soft, light ones. **Natural**: muted colors for wood,
  stone, skin and plants.
- **Your own palettes**: open the palette list and choose **New Palette**, then rename it in the *Name* field.
  **+** adds the current color, **-** removes it. While a built-in palette is open, the heart button adds the
  current color to the own palette you used last. Own palettes are saved in the .blend, as many as you like.
- **Import Palette** (same list) reads `.gpl` files (GIMP, Aseprite, Krita) and `.hex` files (Lospec), up to
  512 colors. **Export Palette** saves the palette shown now in either format: use it to move a palette to
  another project or to share it.

### Mirror modifier

While a Mirror modifier is on, both sides of the model show the same pixels, so painting is symmetric: paint
on the modeled half and the other half follows.

After you **Apply** the modifier, each side gets its own pixels and is painted alone. This happens the next
time the mouse is over the view with the paint tool on, or when you start the tool. The mirrored half moves
to free space in the texture together with its picture, so the model looks the same as before.

If the texture has no free space left, nothing is changed and the tool says so. Click **Pixel Paint > UV >
Separate Mirrored Half**: after a confirmation it continues on a bigger texture (for example 128 x 64 instead
of 64 x 64) with the same pixel size. The old texture is not changed. The same button also separates models
whose Mirror was applied earlier.

## Flat texture (2D)

- **Ctrl+Alt+T** with the mouse over the 3D View (or the **2D** button) opens the object's texture in that
  area: the Image Editor in Object Mode, the UV Editor in Edit Mode. Press it again to go back; each editor
  keeps its own view.
- In the Image Editor sidebar, **Pixel Paint** tab: **Paint on Image** starts the same tool with the same
  keys.
- **Pixel Grid** turns on Blender's own pixel grid. **UV Outlines** shows the object's UV islands over the
  texture outside Edit Mode.
- **Pixel Grid on Model** (3D sidebar) draws the texture's pixel grid on the model's surface. It is skipped
  with a note when the grid would be too dense to see.

## Smooth painting

Besides pixel art, the add-on prepares a model for soft, non-pixel painting with Blender's own brushes.

1. Select a mesh. In **Pixel Paint > Texture**, switch the style from **Pixel** to **Smooth** and choose a
   size (2048 is a good start).
2. Click **Prepare for Smooth Painting**. The add-on cuts and unwraps the model, creates the texture and a
   material that shows it. One **Ctrl+Z** takes all of it back.
3. Click **Paint on Model** and paint. This is Blender's own *Texture Paint* mode, so pen pressure, painting
   across seams, symmetry (the X Y Z buttons in the header) and **Ctrl+Z** work as usual. **Stop Painting**
   returns to Object Mode.

### The smooth brush

While you paint, the **Brush** panel has everything in one place, in the 3D View and, after clicking **2D**, on
the flat texture:

| Tool | What it does |
| --- | --- |
| Paint | Paints with the current color. |
| Eraser | Makes the texture transparent. |
| Blur | Softens what is painted already. Go over the same place again for more; on the flat texture *Blur Radius* sets how far colors are mixed. |
| Fill | On the model, one click colors all of it; on the flat texture, the connected area of similar color. To color a part: select its faces in Edit Mode, start painting, press **1** (Blender's face selection masking) and click. Press **1** again to paint everywhere. |

- **Size, Softness, Strength**: softness 0 is a hard edge, 1 fades all the way from the center. Every tool
  remembers its own values. In Blender 4 the size is shown as a radius.
- The pen icons next to Size and Strength turn pen pressure on and off.
- **Color**: the color field, the recent colors, the **Palette** panel below, or the eyedropper: click it, then
  click the model.
- Blender's shortcuts change the same brush: **F** size, **Shift+F** strength, **[** and **]** smaller and
  bigger, **Shift+X** picks the color under the mouse.

**Your own Texture Paint setup stays yours.** The panel paints with a brush of its own. When you stop, with the
button, with Tab or through the mode menu, your brush, tool and settings are back as you left them. You can also
pick any of Blender's brushes while painting; a tool button of the panel returns to the simple brush.

### Automatic UVs

Seams go where they are seen least: behind, below, on the inner sides of arms and legs.
On a symmetric model they are the same left and right. *Margin* is the gap between UV islands in pixels, so
that colors do not bleed into the neighbour. Object Scale is taken into account. The message at the bottom of
the window tells how many islands came out, and warns when part of the surface is stretched or overlaps: that
usually means doubled faces or faces inside the model. A model with a few thousand faces takes a few seconds,
a dense sculpt longer.

**Your UV map stays.** A model that already has UVs gets a second UV map, *Smooth UV*, and the new material
uses it by name. If you prefer the UVs you have, set *UVs* to **Current UV Map**. When you export to a game
engine, remember that it usually shows textures with the first UV map: remove the old map in *Object Data
Properties > UV Maps* if you no longer need it, or choose the second UV channel in the engine's material.

The pixel tools (pencil, fill, Pixel Unwrap and the others) work on pixel textures only and leave smooth
textures alone.

## UV tools

**Pixel Unwrap** (3D View, Edit Mode or Object Mode):

- *Method*: **Smart Project** (no seams needed) or **Seams** (uses your seams).
- *Mode*: **Basic** (density + whole-pixel island bounds), **Grid** (also straightens quad islands into rows
  and columns of whole pixels) or **Hard Surface** (also snaps every vertex to a pixel corner).
- *Margin*: minimum gap between islands in pixels.
- If the islands do not fit, the add-on tells you which texture size or density would work.

**Pixel UV** panel in the UV Editor (works on the selected islands):

- Move by whole pixels; the **arrow keys** move islands by the panel's step (only in the UV Editor,
  everywhere else they still change frames).
- Rotate, scale by a factor or to a pixel density, flip, snap vertices to pixel centers.
- **Move Pixels**: already painted pixels travel with their island.
- Islands never leave the texture; if a move would push one out it stops at the edge and tells you.

## Settings

**Edit > Preferences > Add-ons > Pixel Paint**:

- Undo steps and undo memory per texture.
- Pack painted textures when the .blend is saved.
- **Shortcuts**: every add-on shortcut, editable in place, with a warning if one collides with another
  shortcut in your keymap.
- Updates.

## Updates

The add-on can check for new versions and install them with one click (**Check for Updates** /
**Install**). It only goes online when Blender's *Allow Online Access* is on
(Preferences > System > Network), and only to read the latest release on GitHub. The downloaded file is checked
(size and SHA-256) before it is installed. You can turn the automatic check off.

## Performance

Measured on Blender 5.3: one mouse event of a pencil or 8 px brush
stroke takes about 0.5 ms on a 512² texture and 2 ms on 1024²; a flood fill of a whole 1024² texture about
0.25 s. Textures up to 512² are the sweet spot for pixel art; 1024² works.

## FAQ

**See-through pixels look solid.** Turn on **Pixel View**. With the *Workbench* render engine Blender has
no Material Preview, so Pixel View falls back to Solid, where a pixel is either shown or cut out: switch the
render engine to EEVEE or Cycles. Semi-transparent pixels look grainy while the view moves and smooth out
when it stops. Pixel View also affects a render made while it is on (flat colors).

**Colors look washed out.** Blender's default view transform (AgX / Filmic) changes how colors look on
screen. Pixel View switches the scene to *Standard*; without it, set *Render Properties > Color Management >
View Transform* to *Standard*.

**The texture looks blurry.** The add-on creates textures with *Closest* interpolation. For a texture you
made yourself, set the Image Texture node's interpolation to *Closest*.

**My painting is gone after reopening the file.** Make sure *Pack Painted Textures on Save* is on, or save
the texture to a PNG with **Save PNG** in the Texture panel.

**Ctrl+Z in the paint tool did not undo my stroke outside the tool.** Pixel Paint has its own undo: use the
Undo / Redo buttons in the Paint panel or Ctrl+Z while the tool runs.

**A shortcut does nothing.** Open the add-on preferences, section *Shortcuts*: it lists conflicts with
other shortcuts and lets you change the keys.

## License

GPL-3.0-or-later. See `LICENSE`.

---

This repository holds the release builds that the add-on's built-in updater downloads (see Releases).
