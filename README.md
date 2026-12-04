# AI Road Builder

A responsive static website that generates a connected 12-scene road-construction time-lapse prompt sequence for Google Flow.

## Features
- Choose road type, lane layout, surface, environment, visual style, duration, aspect ratio and camera.
- 12 stages from untouched terrain to completed road reveal.
- Continuity instructions preserve road alignment, width, landscape and camera between scenes.
- Copy individual prompts or all prompts.
- Download prompts as a TXT file.
- Mobile-friendly layout.

## Publish on GitHub Pages
1. Create a public repository named `ai-road-builder`.
2. Upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root.
3. Commit the files to the `main` branch.
4. Open Settings → Pages, select Deploy from a branch, choose `main` and `/(root)`, then Save.

## Google Flow
Generate the prompts and paste each scene into Google Flow. Reuse the same reference image and camera framing where possible to help maintain continuity.

## Limitation
This website creates creative video prompts only. It does not produce videos or provide engineering, surveying, road-design, safety or construction instructions.
