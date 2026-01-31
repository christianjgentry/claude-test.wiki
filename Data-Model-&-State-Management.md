# Data Model & State Management

## Entity Types

All type definitions live in `src/types/index.ts`.

### User

| Field | Type | Description |
| --- | --- | --- |
| id | string | UUID v4 identifier |
| email | string | Unique email address |
| displayName | string | User's display name |
| passwordHash | string | SHA-256 hash of password |
| createdAt | string | ISO 8601 timestamp |

### Board

| Field | Type | Description |
| --- | --- | --- |
| id | string | UUID v4 identifier |
| userId | string | Owner user ID (foreign key) |
| title | string | Board display name |
| columnOrder | string[] | Ordered array of column IDs |
| createdAt | string | ISO 8601 timestamp |
| updatedAt | string | ISO 8601 timestamp |

### Column

| Field | Type | Description |
| --- | --- | --- |
| id | string | UUID v4 identifier |
| boardId | string | Parent board ID (foreign key) |
| title | string | Column display name |
| taskIds | string[] | Ordered array of task IDs |

### Task

| Field | Type | Description |
| --- | --- | --- |
| id | string | UUID v4 identifier |
| columnId | string | Current column ID (foreign key) |
| boardId | string | Parent board ID (denormalized for fast lookup) |
| title | string | Task name |
| description | string | Detailed notes (can be empty) |
| labels | Label[] | Embedded array of label objects |
| dueDate | string or null | ISO date string or null |
| createdAt | string | ISO 8601 timestamp |
| updatedAt | string | ISO 8601 timestamp |

### Label

| Field | Type | Description |
| --- | --- | --- |
| id | string | UUID v4 identifier |
| name | string | Label display text |
| color | string | Hex color value (e.g., "#ef4444") |

---

## Entity Relationships

```
User (1) ──── owns ────> (many) Board
Board (1) ──── contains ──> (many) Column  [via Board.columnOrder]
Column (1) ──── contains ──> (many) Task   [via Column.taskIds]
Task (1) ──── has ────> (many) Label       [embedded array]
```

* User to Board: one-to-many via `Board.userId`
* Board to Column: one-to-many, ordering via `Board.columnOrder` array
* Column to Task: one-to-many, ordering via `Column.taskIds` array
* Task to Label: one-to-many, embedded directly on the Task entity

---

## Zustand Stores

### authStore (`src/stores/authStore.ts`)

**Persisted** to localStorage key: `kanban-auth`

**State Shape:**

| Field | Type | Description |
| --- | --- | --- |
| users | Record<string, User> | All registered users |
| currentUserId | string or null | Active session user ID |

**Actions:**

| Method | Description |
| --- | --- |
| signup(email, displayName, password) | Create user, hash password, auto-login |
| login(email, password) | Validate credentials, set currentUserId |
| logout() | Clear currentUserId |

**Computed:** `currentUser` getter derives the active User object from `users[currentUserId]`.

### boardStore (`src/stores/boardStore.ts`)

**Persisted** to localStorage key: `kanban-boards`

**State Shape:**

| Field | Type | Description |
| --- | --- | --- |
| boards | Record<string, Board> | All boards across all users |
| columns | Record<string, Column> | All columns across all boards |
| tasks | Record<string, Task> | All tasks across all columns |

**Board Actions:**

| Method | Description |
| --- | --- |
| createBoard(userId, title) | Create board with 3 default columns |
| updateBoard(boardId, updates) | Update board fields |
| deleteBoard(boardId) | Remove board and all its columns/tasks |

**Column Actions:**

| Method | Description |
| --- | --- |
| addColumn(boardId, title) | Append column to board |

**Task Actions:**

| Method | Description |
| --- | --- |
| addTask(columnId, boardId, title) | Create task in column |
| updateTask(taskId, updates) | Update task fields |
| deleteTask(taskId) | Remove task from column and store |
| reorderTask(columnId, oldIndex, newIndex) | Move task within same column |
| moveTask(fromColumnId, toColumnId, fromIndex, toIndex) | Move task between columns |

### uiStore (`src/stores/uiStore.ts`)

**Not persisted** — resets on each session.

| Field | Type | Description |
| --- | --- | --- |
| activeBoardId | string or null | Currently displayed board |
| sidebarOpen | boolean | Sidebar visibility toggle |
| taskDetailId | string or null | Task ID shown in detail modal |

**Actions:** `setActiveBoard()`, `toggleSidebar()`, `openTaskDetail()`, `closeTaskDetail()`

---

## Data Flow

### Persistence

Zustand's `persist` middleware serializes authStore and boardStore to localStorage on every state change and rehydrates on page load. This means:

* User accounts survive page refresh
* All board, column, and task data survives page refresh
* UI state (active board, sidebar) resets each session

### Normalized Lookups

The `useBoard` hook (`src/hooks/useBoard.ts`) derives view-ready data from raw stores:

1. Filters `boards` by `currentUserId` to get user's boards
2. Uses `activeBoardId` to select the current board
3. Maps `Board.columnOrder` to Column entities
4. For each Column, maps `Column.taskIds` to Task entities

This keeps components declarative — they receive fully resolved objects, not IDs requiring further lookups.

### Drag & Drop State Mutations

When a drag ends:

1. `useTaskDragAndDrop` hook determines source/destination columns and indices
2. Same-column: calls `boardStore.reorderTask()` which splices the `taskIds` array
3. Cross-column: calls `boardStore.moveTask()` which removes from source `taskIds`, inserts into destination `taskIds`, and updates `Task.columnId`
4. Zustand persist middleware auto-saves the new state to localStorage
