<p align="center"><img src="docs/banner.png" alt="Quadsmith banner" width="100%"></p>

<h1 align="center">Quadsmith</h1>

<p align="center"><b>Clean quad topology from any sculpt, scan or messy mesh, right inside Blender.</b><br>
Pick an object, choose how many faces you want and click one button. Quadsmith rebuilds the surface as an even grid of four-sided faces that follows the shape, ready for UVs, rigging, subdivision and animation.</p>

<p align="center">
<img src="docs/badges/blender.svg" alt="Blender 4.2+">
<img src="docs/badges/platform.svg" alt="Windows x64">
<img src="docs/badges/license.svg" alt="License">
<img src="docs/badges/built-by.svg" alt="Built by Quadsmith">
<img src="docs/badges/quads.svg" alt="100% quads">
<img src="docs/badges/guides.svg" alt="Flow guides, symmetry and batch">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-quadsmith-does">What it does</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#your-first-retopology">First retopology</a> ·
<a href="#panel-reference">Panel reference</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

---

## Install and create

1. Download `quadsmith.zip` from [Releases](../../releases/latest). Keep it as a ZIP, there is no need to unzip it.
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP, enable **Quadsmith**, then open **3D Viewport → N → Quadsmith**.
4. Select the mesh you want to clean up (a sculpt, a scan or an imported model) and set **Target faces**, for example `4000`. Leave **Mode** on **Adaptive** and turn on **Symmetry X** for characters.
5. Click **Remesh to Quads**. A new object with clean quad topology appears next to your original, and the **Last Result** box shows the face count, quad share and time.

The release bundle targets Windows x64 with Blender 4.2 or later. Your original mesh is never changed unless you pick **Replace** under Output, so you can try several densities on the same sculpt and keep the one you like.

---

## What Quadsmith does

Sculpting, photo scanning, voxel remeshing and boolean modelling all leave the same thing behind: a dense soup of triangles. It looks fine in a still render, but it is hard to work with. UV unwrapping produces chaos, subdivision makes lumps, weight painting fights you, deformations crease in the wrong places and the file is heavy enough to slow everything down.

The classic answer is manual retopology: hours of placing vertices one by one over the high-poly surface. It is precise, but it is slow, and for most props, background characters, game assets and 3D prints it is simply more work than the result needs.

Quadsmith does that work for you. It reads the surface of your mesh, works out which way the shape "wants" its edges to run, and lays a new grid of quads over it. Edges follow curvature, wrap around eyes and limbs, and stay even on flat areas. The result is a light, tidy mesh that subdivides smoothly, unwraps cleanly and deforms well, and it lands in your scene as an ordinary Blender object.

When you need more control, you stay in charge. Paint a few strokes to tell Quadsmith where loops should go, mark the edges that must stay sharp, mirror the result across an axis, or let it put smaller faces where the detail is and larger ones where the surface is calm.

### Who it is for

- **Character artists** who sculpt first and need an animation-friendly base mesh without spending an evening on manual retopology.
- **Game artists** who turn high-poly sculpts and scans into light, clean in-game models and bake the detail back as a normal map.
- **Photogrammetry users** who want scanned rocks, statues and props to become usable assets instead of million-triangle blobs.
- **Hard-surface and product modellers** who used booleans or voxel remesh and now need a mesh that subdivides without pinching.
- **3D printing hobbyists** who want an even, lighter shell that slices fast and is easy to edit.
- **Students and teachers** who want to see what good topology looks like and compare it with the original surface.

### Why quad topology matters

Four-sided faces are what most of Blender's tools expect. Edge loops can be selected with one click, Subdivision Surface gives smooth predictable results, the UV unwrapper can follow seams along loops, and rigs bend the mesh along the edge flow instead of tearing it. Clean topology is not about looks; it is what makes every next step faster.

---

## Features

### One-click quad remeshing
Select a mesh, set a face count and click **Remesh to Quads**. Quadsmith produces an all-quad result in seconds for typical sculpts and keeps your original untouched as a reference.

### Three ways to set density
- **Count**: give an exact target, for example 1,200 faces for a game prop.
- **Length**: give the size of an average edge in millimetres or metres, handy for 3D printing and archviz.
- **Adaptive**: smaller faces in curved and detailed areas, larger ones on calm surfaces, controlled by one **Adaptivity** slider. Optional **Density paint** lets you brush areas finer or coarser.

### Flow guides you draw on the surface
Switch to **Guide Paint** and draw strokes directly on the mesh:
- **Loop** strokes become closed edge loops around eyes, mouths, joints and holes.
- **Flow** strokes steer the direction of the grid across a surface.
- **Edge** strokes force a crease line that the new mesh must follow.
Strokes snap to the surface, can be mirrored, smoothed, recoloured and deleted, and are saved with your file.

### Sharp edges that stay sharp
Quadsmith detects hard edges by angle and can also use edges you marked as sharp or as seams. Panels, bevels and mechanical parts keep their silhouette.

### Real symmetry
Choose the X, Y or Z axis and Quadsmith builds one side and mirrors it, welding a single clean column of edges along the centre. Add a Mirror modifier afterwards and keep working on half the model.

### Density preview
Not sure how many faces you need? Generate three previews at different targets side by side, click the one you like, and keep it.

### Before and after report
Every run ends with a short report: face count, share of four-sided faces, number of poles, largest distance to the original surface and file size. A quality section in the panel shows the same numbers as bars.

### Detail transfer
Quadsmith can unwrap the new mesh and bake the fine detail of the sculpt into a normal map, or add a Multires modifier and project the detail back, so the light mesh still looks like the heavy one.

### Batch queue
Send a whole collection through Quadsmith: scanned props, rocks, kitbash pieces or a folder of characters. The batch window shows a preview of each object, input and result counts, progress and status, and can keep originals in a hidden collection and write a report at the end.

### Safe by default
Results are created as new objects, originals stay where they are, and a backup is saved before any **Replace** operation. One undo step brings everything back.

---

## Screenshots

**One click: a 51,180-triangle sculpt becomes 4,047 clean quads**
<p align="center"><img src="docs/01-remesh-to-quads.png" alt="Quad remesh result with the Quadsmith tab open in the sidebar" width="100%"></p>

**Paint flow guides around the eyes, mouth and belly before remeshing**
<p align="center"><img src="docs/02-paint-flow-guides.png" alt="Loop, edge and flow strokes drawn on a dense sculpt" width="100%"></p>

**Compare three densities and keep the one you need**
<p align="center"><img src="docs/03-density-preview.png" alt="Density preview with game prop, hero and close-up versions" width="100%"></p>

**Sculpt and result side by side with a retopology report**
<p align="center"><img src="docs/04-before-and-after.png" alt="Dense triangle sculpt next to the clean quad result with statistics" width="100%"></p>

**Mirror symmetry with a welded centre line**
<p align="center"><img src="docs/05-symmetry.png" alt="Symmetry plane shown through the middle of the quad mesh" width="100%"></p>

**Batch queue for a whole collection of scanned props**
<p align="center"><img src="docs/06-batch-queue.png" alt="Batch window with six objects, progress bars and status" width="100%"></p>

**Add-on preferences: solver threads, safety, defaults and shortcuts**
<p align="center"><img src="docs/07-preferences.png" alt="Quadsmith settings in the add-on preferences" width="100%"></p>

---

## Your first retopology

A short walkthrough with a sculpted character. It takes about five minutes.

1. **Prepare the sculpt.** Open your sculpt or a scanned model. Apply scale (**Ctrl A → Scale**) so the sizes in the panel make sense.
2. **Open the tab.** Press **N** in the 3D Viewport and pick **Quadsmith**. The **Source** box shows the object name, its triangle count and whether the mesh is closed.
3. **Pick a density.** For a character that will be animated, start with **Adaptive** and **4,000** faces. For a background prop try **1,200** with **Count**.
4. **Turn on symmetry.** If the model is symmetrical, set **Symmetry** to **X**.
5. **Draw a few guides (optional).** Switch to **Guide Paint**, draw a **Loop** stroke around each eye and the mouth and one or two **Flow** strokes across the body. Three to six strokes are usually enough.
6. **Remesh.** Click **Remesh to Quads**. Check the result with the wireframe overlay and the **Last Result** numbers.
7. **Try another density.** Not happy? Use **Preview 3 densities**, click the best version and keep it.
8. **Bring back the detail.** In **Detail Transfer** choose **Normal map**, keep **UV unwrap first** on and click **Bake Detail to Quads**. Hide the sculpt with **Alt H** and admire the light mesh.

---

## Panel reference

The Quadsmith tab contains **Source**, **Remesh**, **Flow Guides**, **Output**, **Last Result**, **Compare** and **Detail Transfer** sections. Batch and preferences open in their own windows.

| Setting | Section | What it does |
|---|---|---|
| Object | Source | The mesh that will be remeshed. Uses the active object by default. |
| Keep original as reference | Source | Leaves the source visible and unchanged next to the result. |
| Target faces | Remesh | Approximate number of faces in the result. |
| Mode | Remesh | Count, Length or Adaptive density. |
| Adaptivity | Remesh | How strongly face size follows curvature in Adaptive mode. |
| Symmetry | Remesh | Mirror the result across X, Y or Z with a welded centre line. |
| Use flow guides | Remesh | Respect the strokes drawn in Guide Paint. |
| Detect sharp edges | Remesh | Keep hard edges above the chosen angle. |
| Preserve borders | Remesh | Keep open edges of non-closed meshes exactly in place. |
| Project onto source | Remesh | Snap the new vertices back onto the original surface. |
| Brush | Flow Guides | Loop, Flow or Edge stroke type. |
| Mirror strokes | Flow Guides | Draw on one side, get the stroke on both. |
| Result | Output | Create a new object or replace the source mesh. |
| Add Multires + bake detail | Output | Adds a Multires modifier and projects the sculpt detail onto it. |
| Compare view | Compare | Side by side, overlay or swipe between source and result. |
| Method | Detail Transfer | Normal map, Multires or Displace. |

### Shortcuts

| Key | Action |
|---|---|
| Ctrl Alt R | Remesh to Quads with current settings |
| Ctrl Alt G | Enter Guide Paint mode |
| Alt H | Show or hide the source mesh |
| Shift + draw | Flow stroke instead of Loop stroke |
| Ctrl + draw | Erase strokes |
| F | Change brush radius |

---

## FAQ

**What kind of meshes work best?**
Closed, single-piece surfaces: sculpts, scans, voxel-remeshed models. Open meshes work too; turn on **Preserve borders** to keep the outline.

**My mesh has holes or loose parts. What now?**
Quadsmith reports this in the **Source** box. Small holes are closed automatically; separate pieces are remeshed one by one.

**How many faces should I ask for?**
Game props: 500 to 2,000. Animated characters: 3,000 to 8,000. Close-up hero models: 8,000 and more. Use **Preview 3 densities** when unsure.

**Will it replace manual retopology completely?**
For most props, scans, background characters and print models, yes. For hero faces with very specific animation loops, use Quadsmith as a strong starting point and refine by hand.

**Does it change my original model?**
No, unless you choose **Replace**. Even then a backup copy is kept.

**Can I process many objects at once?**
Yes. Click **Batch…**, choose a collection and a preset, and run the queue.

**Does it work with modifiers on the source?**
Quadsmith reads the evaluated mesh, so the result matches what you see in the viewport.

**Is the result good for subdivision?**
Yes. An all-quad grid with few poles is exactly what Subdivision Surface likes.

---

## How it works inside

- **Surface preparation.** The evaluated source mesh is copied, small holes are filled and loose fragments are separated. A signed distance field of the surface is built so that later steps can measure "how far from the original" at any point.
- **Orientation field.** For every point of the surface Quadsmith computes a preferred direction for edges, based on principal curvature, detected sharp edges, symmetry and the flow guides you drew. The field is smoothed so that the grid turns gently.
- **Position field.** A second field places grid points along those directions at the requested spacing. In Adaptive mode the spacing shrinks where curvature is high.
- **Quad extraction.** The two fields are combined into a mesh made only of four-sided faces. Poles (vertices with three or five edges) are pushed away from loops you marked as important.
- **Projection and clean-up.** New vertices are projected back onto the source surface, the centre line is welded for symmetric results, normals are recalculated and smooth shading is applied.
- **Report and detail transfer.** Face counts, quad share, pole count and the largest distance to the source are measured for the report. If requested, a UV unwrap is created and the source detail is baked into a normal map or projected through Multires.
- **Background work.** Heavy calculations run in worker threads, so the interface stays responsive and long batches can be paused.

---

## Compatibility and limits

- **Blender**: 4.2 or later, installed as an extension from a ZIP file.
- **System**: Windows x64. More CPU cores make large meshes and batches noticeably faster.
- **Input size**: comfortable up to a few million triangles; above that, decimate or voxel remesh first.
- **Topology**: results are all-quad. Very thin parts (whiskers, cloth edges, wires) may need a higher density or a separate pass.
- **Animation loops**: automatic loops follow the shape and your guides; extremely specific facial-animation layouts may still need manual touch-ups.
