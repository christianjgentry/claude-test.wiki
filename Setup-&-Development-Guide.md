# Setup & Development Guide

## Prerequisites

* **Node.js** — Version 18 or higher recommended
* **npm** — Comes with Node.js

---

## Installation

```
git clone <repository-url>
cd claude-test
npm install
```

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server with HMR (http://localhost:5173) |
| `npm run build` | Run TypeScript type-check (`tsc -b`) then Vite production build |
| `npm run preview` | Locally preview the production build |
| `npm run lint` | Run ESLint |

---

## Development Workflow

### Starting the Dev Server

```
npm run dev
```

Opens the app at `http://localhost:5173` with hot module replacement. Changes to React components, styles, and stores will reflect instantly without a full page reload.

### Building for Production

```
npm run build
```

This runs two steps:

1. **TypeScript compilation** (`tsc -b`) — Validates types across the project
2. **Vite build** — Bundles, minifies, and outputs to `dist/`

The `dist/` directory contains a static SPA ready for deployment.

### Previewing the Build

```
npm run preview
```

Serves the production build locally for testing before deployment.

---

## Project Configuration Files

| File | Purpose |
| --- | --- |
| `vite.config.ts` | Vite build configuration (React plugin + Tailwind CSS plugin) |
| `tsconfig.json` | Root TypeScript config (references app and node configs) |
| `tsconfig.app.json` | App TypeScript settings (ES2020, strict mode, react-jsx) |
| `tsconfig.node.json` | Node-specific TypeScript settings (for Vite config) |
| `package.json` | Dependencies, scripts, project metadata |
| `index.html` | HTML entry point (loads src/main.tsx) |

---

## Key Dependencies

### Production

| Package | Version | Purpose |
| --- | --- | --- |
| react | 19.x | UI library |
| react-dom | 19.x | DOM rendering |
| zustand | 5.x | State management with persist middleware |
| @dnd-kit/core | ^6.3.0 | Drag and drop engine |
| @dnd-kit/sortable | ^10.0.0 | Sortable list functionality |
| @dnd-kit/utilities | ^3.2.2 | DnD helper utilities |
| uuid | ^11.0.0 | UUID v4 generation |
| date-fns | ^4.1.0 | Date formatting |
| lucide-react | ^0.468.0 | Icon components |
| react-hot-toast | ^2.4.1 | Toast notifications |

### Development

| Package | Version | Purpose |
| --- | --- | --- |
| vite | 6.x | Build tool and dev server |
| typescript | ~5.7 | Static type checking |
| @tailwindcss/vite | ^4.0.0 | Tailwind CSS Vite integration |
| tailwindcss | ^4.0.0 | Utility-first CSS framework |
| @vitejs/plugin-react | ^4.3.4 | React JSX/HMR support |
| @types/uuid | ^10.0.0 | TypeScript types for uuid |

---

## Data Storage

All data is stored in the browser's localStorage under two keys:

* `kanban-auth` — User accounts and session
* `kanban-boards` — Boards, columns, and tasks

To reset all data, clear these keys from localStorage via browser DevTools:

```
localStorage.removeItem('kanban-auth')
localStorage.removeItem('kanban-boards')
```

---

## Deployment

The app is a static single-page application with no server requirements. It can be deployed to any static hosting provider:

* **Vercel** — `vercel --prod` or connect Git repo
* **Netlify** — Set build command to `npm run build` and publish directory to `dist`
* **GitHub Pages** — Deploy the `dist/` directory
* **Any static host** — Upload the `dist/` directory contents

---

## Extending the Application

### Adding a New Feature

1. Define any new types in `src/types/index.ts`
2. Add store logic in the appropriate store (`src/stores/`)
3. Create components in the relevant `src/components/` subdirectory
4. If the feature needs derived data, create a custom hook in `src/hooks/`

### Future Production Considerations

* Replace localStorage persistence with a backend API and database
* Implement server-side authentication with secure session tokens
* Add environment variable configuration (`.env` files with Vite's `import.meta.env`)
* Set up CI/CD pipeline for automated testing and deployment
* Add error boundary components for graceful error handling
* Implement real-time collaboration via WebSockets
