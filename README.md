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
