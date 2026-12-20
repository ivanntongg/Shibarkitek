# Shibarkitek

*Sit. Stay. Render.*

Shiba + bark + arkitek (Malay for architect). An interactive 3D planner for Residensi Brightwood unit 16-7 (Type C). Visitors can move walls, rearrange or upload furniture, swap finishes and render photoreal stills in the browser.

It is a static site: one `index.html`, no build step. three.js and the path tracer load from the jsDelivr CDN.

## Deploy to Vercel

**Option A, drag and drop (no Git)**
1. Go to vercel.com and sign in.
2. Add New → Project → choose "Deploy" from a folder, or run the CLI below.

**Option B, CLI**
```
npm i -g vercel
cd shibarkitek
vercel        # first deploy, answer the prompts (framework: Other, no build command)
vercel --prod # publish to your production URL
```

**Option C, GitHub**
1. Push this folder to a new GitHub repo.
2. In Vercel: Add New → Project → import the repo. Framework preset "Other", leave build command and output directory empty.

## Run locally
Any static server works, for example:
```
npx serve .
```
Opening the file directly from disk will not work, because browsers block ES modules on `file://`.

## What people can do
- **Views:** Overview (ceiling cut away), Living, Dining, Master, Study, Guest, Plan. Orbit, pan and zoom freely.
- **Straight verticals:** a level camera with lens shift (two-point perspective), so walls never lean. Lens is set in mm (35 mm equivalent); 18 to 24 mm suits rooms.
- **Camera shots:** place a camera on the plan (click, drag to aim), move or re-aim it there, set height, lens and tilt. Shots appear in the top bar.
- **Walk mode:** first person at eye height. W A S D or arrows, Shift to hurry, drag to look, click the plan to jump, Esc to exit. On phones: left thumb walks, right thumb looks. Walls and furniture block you; doorways don't.
- **Plan tab:** drag interior walls to resize rooms; walls that meet them follow. Select a wall to set its exact position, thickness, length, and add or edit doors, windows and sliding doors. Add new walls. Room sizes update live.
- **Real furniture:** 28 scanned, photo-textured models (sofas, chairs, tables, sideboard, shelves, ceiling fans, pendants, plants, decor), loaded only when placed.
- **Furniture tab:** 30 made-to-size parametric pieces (sofa, beds, wardrobes, kitchen run, desk, shelving, rugs, lamps, bathroom fittings and more). Upload GLB, glTF (single file), OBJ or FBX models.
- **Selected piece:** width, depth and height, exact X/Y, rotation, lift, per-piece finishes, duplicate, delete, and clearance to the nearest walls in mm.
- **Lighting and power:** downlights, magnetic track lights, linear LED and wall power track (Eubiq style), with a suggested layout pre-loaded. The Plan tab can show lighting and power only, and keeps a live schedule (light points, track metres, track heads, power track metres and adapters) for quoting.
- **Style presets:** 日式原木 Japandi, 中古奶油风 Mid-century cream, 工业风 Industrial, 侘寂风 Wabi-sabi, 现代简约 Modern minimal. One click sets every finish.
- **Finishes tab:** floor, wet-area tiles, walls, ceiling, furniture wood, cabinets, counter, fabrics, bedding, rugs, metal. Presets, custom colours, or upload a photo texture.
- **Light tab:** Day / Evening / Night presets, time of day (6:00 to 23:00), light fittings, ambient fill, sun, sky, ceiling lights, lamps, exposure, field of view, render samples.
- **Render photoreal:** path-traced still on the visitor's GPU, lit by a real HDR sky that changes with the time of day, then cleaned by an AI denoiser (Open Image Denoise via WebGPU). Save image keeps the denoised result.
- **Materials:** real PBR texture sets (colour, normal, roughness) at true scale for floors, tiles, plaster, brick, wood veneers, linen, velvet and leather. Doors, frames and skirting are modelled.
- **Undo:** Ctrl/Cmd+Z. **Keys:** R rotate, Delete remove, Ctrl/Cmd+D duplicate, Esc deselect.
- **Save:** layout is kept in the visitor's browser. Export/Import project as JSON to share a layout.

## Notes
- Dimensions come from the developer's sales plan, which is not to scale. Verify on site before ordering built-ins.
- Uploaded models are not stored; they need re-uploading after a reload (export keeps everything else).
- Rendering speed depends on the visitor's graphics card. Desktop GPUs reach a clean image in under a minute.

## Pinned libraries
three 0.187.0 · three-mesh-bvh 0.9.18 · three-gpu-pathtracer 0.0.28 · oidn-web 0.5.0 (import map in `index.html`).

## Asset credits
- Models, textures and HDR skies from [Poly Haven](https://polyhaven.com), CC0.
- GlamVelvetSofa, SheenChair and SheenWoodLeatherSofa by Wayfair LLC, from the [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets), CC BY 4.0.
- Denoiser weights from [Open Image Denoise](https://github.com/RenderKit/oidn) (Apache 2.0) via oidn-web (MIT).
- Models were optimised with gltf-transform (meshopt geometry, WebP textures at 1k).
