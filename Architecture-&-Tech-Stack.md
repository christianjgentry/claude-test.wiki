# Architecture & Tech Stack

## Technology Choices

### Core Framework: React 19 + TypeScript 5.7

The application uses React 19 with the new JSX transform (`react-jsx`) and strict TypeScript configuration. Key TypeScript compiler options include `noUnusedLocals`, `noUnusedParameters`, and `noFallthroughCasesInSwitch` for code quality enforcement.

### Build Tool: Vite 6

Vite provides fast development server startup with HMR (Hot Module Replacement) and optimized production builds. The configuration is minimal — just the React plugin and Tailwind CSS vite plugin.

### Styling: Tailwind CSS v4

Tailwind v4 is integrated via the `@tailwindcss/vite` plugin for zero-config setup. Styles are utility-first with custom color constants defined in `src/constants/colors.ts` for label palettes.

### State Management: Zustand 5

Zustand was chosen over Redux or Context API for its minimal boilerplate and built-in `persist` middleware. The app uses three stores with a normalized data structure for O(1) entity lookups.

### Drag & Drop: @dnd-kit

The `@dnd-kit` library provides accessible, performant drag-and-drop with keyboard support. Three packages are used: `@dnd-kit/core` for the DnD engine, `@dnd-kit/sortable` for list sorting, and `@dnd-kit/utilities` for CSS transform helpers.

### Utilities

| Package | Purpose |
| --- | --- |
| `uuid` (v11) | Generating unique IDs for all entities |
| `date-fns` (v4) | Date formatting and overdue checking |
| `lucide-react` | SVG icon components |
| `react-hot-toast` | Toast notification system |

---

## Project Structure

```
src/
├── main.tsx                    # React DOM entry point
├── App.tsx                     # Root component (auth gate)
├── index.css                   # Global styles + Tailwind imports
│
├── types/                      # TypeScript interfaces
│   └── index.ts                # User, Board, Column, Task, Label
│
├── stores/                     # Zustand state stores
│   ├── authStore.ts            # Auth state (persisted)
│   ├── boardStore.ts           # Board/column/task CRUD (persisted)
│   └── uiStore.ts              # UI state (not persisted)
│
├── hooks/                      # Custom React hooks
│   ├── useBoard.ts             # Derived board data
│   ├── useTaskDragAndDrop.ts   # DnD sensor config + handlers
│   └── useKeyboardShortcuts.ts # Global key bindings
│
├── utils/                      # Pure utility functions
│   ├── auth.ts                 # SHA-256 password hashing
│   ├── id.ts                   # UUID generation
│   └── date.ts                 # Date formatting helpers
│
├── constants/
│   └── colors.ts               # Label color palette (10 colors)
│
└── components/
    ├── layout/                 # App shell components
    │   ├── MainLayout.tsx
    │   ├── AppHeader.tsx
    │   └── Sidebar.tsx
    │
    ├── auth/                   # Authentication flow
    │   ├── AuthPage.tsx
    │   ├── LoginForm.tsx
    │   └── SignupForm.tsx
    │
    ├── board/                  # Board-level components
    │   ├── BoardView.tsx
    │   ├── BoardSettings.tsx
    │   └── EmptyBoardState.tsx
    │
    ├── column/                 # Column components
    │   ├── Column.tsx
    │   ├── ColumnHeader.tsx
    │   └── AddColumnButton.tsx
    │
    ├── task/                   # Task components
    │   ├── TaskCard.tsx
    │   ├── TaskForm.tsx
    │   ├── TaskDetailModal.tsx
    │   └── TaskDragOverlay.tsx
    │
    └── ui/                     # Shared UI primitives
        ├── Button.tsx
        ├── Input.tsx
        ├── Modal.tsx
        ├── Badge.tsx
        ├── DatePicker.tsx
        └── ConfirmDialog.tsx
```

---

## Design Patterns

### Normalized State

All entities (boards, columns, tasks) are stored as flat `Record<string, T>` maps rather than nested objects. This enables O(1) lookups by ID and prevents unnecessary re-renders when unrelated entities change. Relationships are maintained through ID references (`Board.columnOrder`, `Column.taskIds`, `Task.columnId`).

### Memoized Components

`TaskCard` and `Column` components are wrapped in `React.memo()` to prevent re-renders when sibling items change during drag operations. This is critical for smooth drag-and-drop performance with many tasks.

### Store Separation

State is split across three Zustand stores by concern:

* **authStore** — User accounts and session (persisted to `kanban-auth`)
* **boardStore** — All board/column/task data (persisted to `kanban-boards`)
* **uiStore** — Transient UI state like active board and sidebar visibility (not persisted)

### Custom Hook Abstraction

The `useBoard` hook derives computed data (user's boards, active board, columns with tasks) from the raw stores, keeping components clean and preventing direct store coupling. The `useTaskDragAndDrop` hook encapsulates all @dnd-kit sensor configuration and event handling logic.

### Portal-Based Modals

The `Modal` component uses React portals to render modals outside the component tree, preventing z-index and overflow issues. The `TaskDragOverlay` similarly renders the drag preview via @dnd-kit's `DragOverlay` for smooth visual feedback.
