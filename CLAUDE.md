# Shibarkitek

Static single-page 3D home planner for Residensi Brightwood 16-7 (Type C). Deployed on Vercel from `main`; no build step.

## Structure
- `index.html`: the whole app (HTML, CSS, one ES module script). Libraries load via the import map from jsDelivr: three 0.187.0, three-mesh-bvh 0.9.18, three-gpu-pathtracer 0.0.28 (path tracer is lazy-loaded on "Render photoreal").
- `vercel.json`: static hosting config.

## Key concepts in the script
- Units are millimetres in plan coordinates (x east, y north, z up). `v3(x,y,z)` maps to three.js (X, Z_up→Y, -y→Z).
- `T_WALLS` / `T_ITEMS`: Brightwood template. Walls are axis-aligned rects with `ops` (door/win/slide openings). Items are parametric (`CAT` + builder in `B`).
- `S` is the whole project state (walls, items, slots, light, cams); saved to localStorage key `bw-studio-v2`, exportable as JSON.
- `camera` is driven by OrbitControls or walk mode; `rcam` is what renders and path-traces (level camera + vertical lens shift for straight verticals, see `syncCam`).
- Rendering is on demand (`inv()` marks dirty).

## Conventions
- Keep it a single static file unless there's a strong reason.
- Test locally with any static server (`npx serve .`); `file://` breaks ES modules.
- Plan dimensions come from a non-to-scale sales brochure; site measurements override.

## Assets (added for realism)
- `assets/models/*.glb` meshopt-compressed; catalogue in `ASSET` (index.html) with real size `d:[w,d,h]` mm, optional `ry` (deg), `s` scale, `m:'ceil'` for ceiling-hung, `lamp` (light height offset). Loaded lazily by `loadAsset`, geometry dequantized for the path tracer.
- `assets/tex/<id>_{d,n,r}.webp` PBR sets; `TEXDIM` gives real tile size in metres. Presets reference them with `tx`. UVs are in metres (`boxUV`, `planeUV`).
- `assets/hdri/*.hdr` pure skies chosen by hour in `hdriFor`; sun direction found from the brightest pixel.
- `assets/weights/rt_ldr_alb_nrm.tza` for the oidn-web denoiser (WebGPU only; skipped otherwise).
- Keep total assets small: 1k textures, WebP, meshopt. Credit any CC-BY asset in README.
