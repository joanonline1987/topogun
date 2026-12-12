<h1 align="center">Topogun - Retopology and Texture Baking Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3fb950?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Topogun - retopology software, map baking, high-poly decimation, surface snapping</i></p>

<p align="center"><img src="./assets/cover.png" alt="Topogun on Windows, reference page banner" width="100%"></p>

<h2 align="center">Get It for Windows 10/11</h2>

<p align="center">
  <a href="https://joanonline1987.github.io/topogun/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Topogun

Topogun is a retopology and map baking application from Topogun, a standalone Windows tool for rebuilding clean game-ready meshes over high-poly sculpts and baking normal, ambient occlusion, and displacement maps from them.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or higher |
| RAM | 4 GB | 16 GB or more |
| GPU | OpenGL 2.1 capable card | OpenGL 3.3 card with 2 GB VRAM |
| Storage | 500 MB free | 2 GB free SSD space |
| Import formats | OBJ, PLY, FBX for source meshes | Same, with high-poly source up to several million triangles |

## Recipes

### Recipe 1: Retopologize a high-poly scan into a game mesh

Rebuild a clean low-poly cage over a dense scanned surface.

1. Go to File > Import and load your high-poly OBJ or PLY.
2. Open the Tools panel and pick Create Poly, then enable Surface Snap so new vertices stick to the reference.
3. Lay down quads edge by edge across major forms, using Create Quad to bridge loops.
4. Use Relax and Tweak Vertices to even out spacing before export.
5. Export via File > Export as OBJ for your DCC.

**Gotcha:** Surface Snap follows the source mesh only when it is set as the active reference object, so confirm the correct layer is selected before drawing.

### Recipe 2: Bake a normal map from high-poly to low-poly

Produce a tangent-space normal map by projecting detail from the sculpt onto your retopo mesh.

1. Load both the low-poly and high-poly meshes and align them on the same axis origin.
2. Open the Bake panel and choose Normal map as the output type.
3. Set the resolution, then adjust the ray distance so the cage envelope covers all high-poly detail.
4. Pick the low-poly as baking target and the high-poly as source.
5. Run the bake and save the result as a TGA or PNG.

**Gotcha:** If the low-poly and high-poly origins differ by even a small offset, the projection skews and you get seams; align transforms before baking.

### Recipe 3: Decimate a dense scan before retopology

Reduce a multi-million triangle scan to a workable density first.
​
1. Import the dense mesh with File > Import.
2. Select it and open the Decimation tool from the toolbar.
3. Set a target percentage or face count and preview the result.
4. Apply the decimation, then save a copy via File > Export to keep the original intact.

**Gotcha:** Aggressive decimation flattens fine detail you may want to bake later, so keep the original high-poly file on disk.

### Recipe 4: Draw quad strips along a limb

Build a continuous quad loop up an arm or leg without crossing edges.

1. Switch to Create Poly mode with Surface Snap enabled.
2. Click the first vertex, then extend edge by edge along the limb axis.
3. Use Create Quad to cap the strip and turn it into a band of quads.
4. Hold Shift to insert extra edge loops where the mesh pinches.
5. Press Escape to finish the strip and inspect in the viewport.

**Gotcha:** Snapping through the far side of a thin mesh can flip new vertices to the back face; orbit and check both sides mid-strip.

### Recipe 5: Bake ambient occlusion for a stylized asset

Generate an AO map to multiply into your albedo later.

1. Load your low-poly and high-poly pair into the scene.
2. Open the Bake panel and select Ambient Occlusion as output.
3. Choose samples and ray distance, then set the output resolution.
4. Click Bake, review the preview, and save as PNG.

**Gotcha:** AO bakes are noisy at low sample counts, so raise samples rather than smoothing the map afterward or you lose contact shadow definition.

### Recipe 6: Fix flipped normals after retopology

Correct faces that render dark or invert on export.

1. Select the retopo mesh in the scene.
2. Open the Normals or Face menu and run Flip Normals on the selected faces.
3. Or use Recalculate Normals to make all faces consistent outward.
4. Export again and confirm in your DCC viewer.

**Gotcha:** Flipping individual faces without checking winding order leaves mixed orientation, so run a full recalculate before export.

## FAQ
​
### Can Topogun open FBX files directly?

Topogun imports OBJ and PLY natively and supports FBX through its import options; check the file dialog format list and convert from your DCC if a version is rejected.

### Does baking require the high-poly and low-poly in the same scene?

Yes. The bake projects between two loaded meshes, so both must be present in the scene and share the same world origin for projection to line up.

### How many triangles can the viewport handle?

Practical limits depend on your GPU and VRAM; dense scans are best decimated before retopology, and multi-million triangle meshes can slow navigation on minimum-spec cards.

### Can I save a partially completed retopo project?

Yes, save the scene from the File menu to keep your layers and reference meshes, then reopen it to continue drawing where you left off.

## Notes

Topogun is a commercial product of Topogun and Windows is a trademark of Microsoft Corporation. Feature names, menus, and file format support follow the shipped version of the application.

<!-- m:93d12d1043 -->
