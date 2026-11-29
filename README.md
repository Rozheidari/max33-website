# MAX33 Website

An animated landing page for **MAX33**, built with React and Vite. The website brings the driver’s racing identity and fan shop together, giving visitors a place to explore helmet designs and buy MAX33 merchandise. The experience is designed around motion and direct pointer interaction, making it feel responsive and playful as visitors explore the page.

> **Mouse-triggered experience:** key animations and visual responses are triggered by mouse movement and interaction. For the intended experience, open the site on a desktop or laptop and move your pointer across the page. Touch devices do not provide the same mouse input, so some interactions may feel different.

[Preview of the MAX33 website](max33-preview.gif)

## Features

- Animated MAX33 landing page
- Mouse-triggered visual interactions
- Responsive web-based experience
- React component architecture
- Fast development and production builds powered by Vite
- TypeScript support

## Tech stack

- [React](https://react.dev/)
- [Vite](https://vite.dev/)
- TypeScript
- npm

## Getting started

### Prerequisites

Install [Node.js](https://nodejs.org/) (which includes npm). A recent LTS release is recommended.

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Vite will print a local URL in the terminal (typically `http://localhost:5173`). Open it in a desktop browser and move the mouse to experience the interactive animation.

### Create a production build

```bash
npm run build
```

The optimized site is written to the `dist/` directory.

### Preview the production build locally

```bash
npm run preview
```

## Project structure

```text
.
├── public/             # Static assets served as-is
├── src/                # Application source and UI components
├── index.html          # Vite HTML entry point
├── package.json        # Dependencies and npm scripts
├── package-lock.json   # Locked dependency versions
├── tsconfig.json       # TypeScript configuration
└── vite.config.ts      # Vite configuration
```

## Interaction note

This website is **mouse-triggered**: its central interactive behavior responds to mouse input. A mouse or trackpad is recommended. If you are using a touch-only device, the page may remain viewable, but pointer-driven effects may not behave as intended.

## Development

The project uses Vite's development server with hot module replacement. Edit files under `src/` and the browser updates as changes are made. Static files can be placed in `public/`.

