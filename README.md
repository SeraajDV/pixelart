# Pixart

A browser-based pixel art editor.

**Live demo:** https://pixart-editor.netlify.app

## Overview

Draw on a 16 × 16 canvas, pick colors from the PICO-8 palette or a custom color, and export your artwork as a PNG.

## Features

- Pen, bucket fill and eraser tools.
- 16 PICO-8 colors plus a custom color picker.
- Undo recent edits and clear the canvas.
- Export the canvas as a PNG image.
- The editor is lazy-loaded as a separate JavaScript chunk.

## Tech stack

- React 19, TypeScript, Vite
- Tailwind CSS 4 and Lucide icons
- ESLint

## Getting started

Requires Node.js and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. No environment variables are needed.

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Type-check and create a production build. |
| `npm run preview` | Serve the production build locally. |
| `npm run lint` | Run ESLint. |

## Project structure

```text
src/
  App.tsx                         # App shell and lazy-loaded editor
  components/
    pixel-canvas.tsx              # Composes the editor
    pixel-canvas/
      color-palette.tsx           # Palette and custom color picker
      editor-toolbar.tsx          # Tools and actions
      pixel-grid.tsx              # Interactive 16 × 16 grid
      use-pixel-editor.ts         # Editor state and actions
      pixel-operations.ts         # Pixel manipulation helpers
      export-png.ts               # PNG generation
      constants.ts, types.ts
```

## Deployment

Deployed on Netlify as a static Vite site (build command `npm run build`, publish directory `dist`).
