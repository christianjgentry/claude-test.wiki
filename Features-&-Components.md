# Features & Components

## Authentication

### Overview

The app implements client-side authentication suitable for demo/prototype purposes. Passwords are hashed with SHA-256 via the Web Crypto API before storage.

### Components

* **AuthPage** (`src/components/auth/AuthPage.tsx`) — Container that toggles between login and signup forms
* **LoginForm** (`src/components/auth/LoginForm.tsx`) — Email/password login with error handling
* **SignupForm** (`src/components/auth/SignupForm.tsx`) — Registration form (email, display name, password)

### Flow

1. User enters credentials in LoginForm or SignupForm
2. Password is hashed via `hashPassword()` in `src/utils/auth.ts`
3. authStore's `login()` or `signup()` method validates and sets `currentUserId`
4. App.tsx gates on `currentUserId`: null renders AuthPage, non-null renders MainLayout
5. Session persists across page refreshes via Zustand persist middleware

---

## Board Management

### Overview

Users can create multiple Kanban boards. Each board contains an ordered list of columns. Boards are scoped to the authenticated user.

### Components

* **Sidebar** (`src/components/layout/Sidebar.tsx`) — Lists user's boards, "Create Board" button, board selection
* **BoardView** (`src/components/board/BoardView.tsx`) — Main board rendering with DndContext wrapping all columns
* **BoardSettings** (`src/components/board/BoardSettings.tsx`) — Modal for renaming and deleting boards (with confirmation)
* **EmptyBoardState** (`src/components/board/EmptyBoardState.tsx`) — Shown when no board is selected

### Behavior

* Creating a board auto-generates three default columns: "To Do", "In Progress", "Done"
* Users can add additional custom columns via AddColumnButton
* Board deletion requires confirmation via ConfirmDialog
* Active board is tracked in uiStore (not persisted — resets per session)

---

## Column Management

### Components

* **Column** (`src/components/column/Column.tsx`) — Droppable container for tasks; memoized with React.memo
* **ColumnHeader** (`src/components/column/ColumnHeader.tsx`) — Displays column title and task count
* **AddColumnButton** (`src/components/column/AddColumnButton.tsx`) — Button to append a new column to the board

### Behavior

* Columns are rendered in order defined by `Board.columnOrder`
* Each column is a droppable zone that accepts tasks via @dnd-kit
* Column tracks its own `taskIds` array for ordering tasks within it

---

## Task Management

### Overview

Tasks are the core entity. Each task belongs to a column and board, has a title and description, optional labels and due date.

### Components

* **TaskCard** (`src/components/task/TaskCard.tsx`) — Draggable card showing task title, labels (as color badges), and due date. Memoized for drag performance.
* **TaskForm** (`src/components/task/TaskForm.tsx`) — Inline form at the bottom of each column for quick task creation
* **TaskDetailModal** (`src/components/task/TaskDetailModal.tsx`) — Full editing modal for task title, description, labels, and due date
* **TaskDragOverlay** (`src/components/task/TaskDragOverlay.tsx`) — Ghost preview shown during drag operations

### Task Properties

| Property | Type | Description |
| --- | --- | --- |
| title | string | Task name (required) |
| description | string | Detailed notes |
| labels | Label[] | Color-coded tags (name + hex color) |
| dueDate | string or null | ISO date string with overdue detection |
| columnId | string | Current column assignment |
| boardId | string | Parent board (denormalized) |

---

## Drag & Drop

### Implementation

Drag and drop is powered by @dnd-kit with configuration in `src/hooks/useTaskDragAndDrop.ts`.

### Sensors

* **Pointer sensor** — Mouse/touch drag with 8px activation distance
* **Keyboard sensor** — Accessible drag via Tab + Space + Arrow keys using sortableKeyboardCoordinates

### Supported Operations

1. **Reorder within column** — Drag a task up/down within the same column
2. **Move across columns** — Drag a task from one column to another

### Visual Feedback

* Active task card reduces to 0.4 opacity during drag
* DragOverlay renders a TaskDragOverlay component following the cursor
* Target column receives hover state indication

### State Updates

On `dragEnd`, the handler determines if it's a same-column reorder or cross-column move, then calls the appropriate boardStore mutation (`reorderTask` or `moveTask`) to update `Column.taskIds` arrays.

---

## Labels

Users can add labels to tasks from a palette of 10 predefined colors defined in `src/constants/colors.ts`. Labels consist of a name and hex color value, displayed as colored badges on task cards.

---

## Due Dates

Tasks support optional due dates with smart display formatting via `src/utils/date.ts`:

* **Today** — shows "Today"
* **Tomorrow** — shows "Tomorrow"
* **Other dates** — formatted as "MMM d" (e.g., "Jan 15")
* **Overdue** — text turns red when the date is in the past

---

## Shared UI Components

| Component | Location | Purpose |
| --- | --- | --- |
| Button | `src/components/ui/Button.tsx` | Reusable button with primary/secondary/ghost variants |
| Input | `src/components/ui/Input.tsx` | Styled text input |
| Modal | `src/components/ui/Modal.tsx` | Portal-based modal container |
| Badge | `src/components/ui/Badge.tsx` | Colored label badge |
| DatePicker | `src/components/ui/DatePicker.tsx` | Date input wrapper |
| ConfirmDialog | `src/components/ui/ConfirmDialog.tsx` | Confirmation modal for destructive actions |

---

## Keyboard Shortcuts

Defined in `src/hooks/useKeyboardShortcuts.ts`:

| Key | Action |
| --- | --- |
| Escape | Close active modal or task detail |
| b | Toggle sidebar open/closed |
