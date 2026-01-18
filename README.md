# Dogstudio — React + three.js demo

A small demo project that renders a stylized dog model with matcap-based shading and interactive project titles. Built with React, Vite, @react-three/fiber and drei.

## Features

- GLTF dog model rendered via `@react-three/fiber`.
- Matcap textures used for stylized shading and smooth lighting transitions.
- Branch meshes use their own diffuse/normal maps while sharing the matcap for consistent lighting.
- GSAP/ScrollTrigger animations for scene transitions.
- Simple static footer placed bottom-center of section 4 (no depth effect).

## Project structure (important files)

- `src/` - source code
  - `App.jsx` - main layout and sections. Section 4 contains a static footer placed inside the left column and centered at the bottom.
  - `components/Dog.jsx` - loads the GLB model, textures, sets up matcap materials and custom shader modifications.
  - `App.css` - layout and styles, includes rules positioning `.static-footer` inside `#section-4`.
- `public/` - static assets
  - `matcap/` - matcap textures used by the app
  - `models/` - GLB/DRC model files
  - normal/diffuse maps (e.g. `branches_diffuse.jpeg`, `branches_normals.jpeg`)

## Quick start

Requirements: Node 16+ (LTS) or Node 18+, npm

Install dependencies:

```powershell
npm install
```

Run development server:

```powershell
npm run dev
```

Build for production:

```powershell
npm run build
```

Preview the production build locally:

```powershell
npm run preview
```

## Notes / implementation details

- Matcap & textures:
  - Matcap textures live under `public/matcap/`. The dog and branch materials both use a `MeshMatcapMaterial` so they share matcap lighting.
  - Branches keep their diffuse (`map`) and normal map while using the same `matcap` value to create consistent shading across the model.
  - In `src/components/Dog.jsx` we set `branchNormalMap.flipY = false` (three.js expects non-flipped normal textures when used as `normalMap` in this setup).

- Custom shader:
  - `onBeforeCompile` is used on the matcap materials to add custom uniforms and perform a matcap crossfade, controlled by GSAP.
  - Both the dog and branch materials have the same `onBeforeCompile` handler so they react consistently to matcap swaps.

- Footer placement:
  - A static footer was added into the left column of `#section-4` and positioned with CSS to be horizontally centered and anchored near the bottom of that column.
  - The footer is intentionally kept free of interactive/depth classes so it remains static.

## Development tips

- If the branches look visually incorrect, try checking the model UVs for the matcap mapping or tweak the `matcap` assignment.
- To change the matcap used by the scene, update the texture passed to the matcap material (or use the existing GSAP-driven uniform blend already implemented in `Dog.jsx`).

## Scripts

- `npm run dev` — start Vite dev server
- `npm run build` — build production assets
- `npm run preview` — serve the production build locally

## License

This repository has no license specified. Add one if you plan to publish or share.

---

If you want, I can extend the README with screenshots, a short contributor guide, or a section describing how matcap textures were generated/selected.
# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
