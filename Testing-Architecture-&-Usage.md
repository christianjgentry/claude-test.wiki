# Testing Architecture & Usage

This document describes the automated regression testing framework for the Kanban Todo App, including how to run tests, the test inventory, and guidelines for adding new tests.

---

## Regression Rule

> **After completing ANY todo, feature, or bug fix, the full test suite MUST be run to ensure no breaking changes were introduced.**

```
npm run test:run     # All Vitest unit/integration tests
npm run test:e2e     # All Playwright E2E tests
```

A task is NOT considered complete until all tests pass. If a test fails, fix the regression before moving on to the next task.

---

## Testing Stack

| Tool | Purpose | Version |
| --- | --- | --- |
| **Vitest** | Unit and integration test runner | Latest |
| **React Testing Library** | Component rendering and interaction | Latest |
| **@testing-library/user-event** | Simulated user interactions (click, type, tab) | Latest |
| **@testing-library/jest-dom** | Custom DOM matchers (toBeInTheDocument, toHaveValue, etc.) | Latest |
| **jsdom** | Browser environment simulation for Vitest | Latest |
| **@vitest/coverage-v8** | Code coverage via V8 | Latest |
| **Playwright** | End-to-end browser testing | Latest |

---

## NPM Scripts

| Command | Description |
| --- | --- |
| `npm test` | Run Vitest in watch mode (development) |
| `npm run test:run` | Single-pass Vitest run (CI-friendly) |
| `npm run test:coverage` | Vitest with V8 coverage report |
| `npm run test:e2e` | Run Playwright tests headlessly |
| `npm run test:e2e:ui` | Run Playwright with interactive UI |
| `npm run test:e2e:headed` | Run Playwright with visible browser |

---

## Test File Locations

Tests are **co-located** next to their source files. E2E tests live in a top-level `e2e/` directory.

### Test Infrastructure

| File | Purpose |
| --- | --- |
| `vitest.config.ts` | Vitest configuration: jsdom environment, setup file, V8 coverage, CSS disabled |
| `playwright.config.ts` | Playwright configuration: Chromium, auto-start dev server on :5173, HTML reporter |
| `src/test/setup.ts` | Global test setup: jest-dom matchers, localStorage mock, Web Crypto API polyfill, cleanup |
| `src/test/helpers.ts` | Shared utilities: resetAllStores(), seedUser(), seedBoard(), seedTask() |

---

## Test Inventory

### Utility Unit Tests (~18 tests)

| File | Tests | Coverage |
| --- | --- | --- |
| `src/utils/auth.test.ts` | 5 | SHA-256 hashing: format, determinism, known values, empty string |
| `src/utils/date.test.ts` | 10 | formatDueDate (Today/Tomorrow/formatted), isDueDateOverdue (past/present/future) |
| `src/utils/id.test.ts` | 3 | UUID v4 format validation, uniqueness across 100 calls |

### Zustand Store Tests (~37 tests)

| File | Tests | Coverage |
| --- | --- | --- |
| `src/stores/authStore.test.ts` | 9 | signup, login, logout, duplicate email, wrong password, currentUser computed getter |
| `src/stores/boardStore.test.ts` | 20 | All 11 store actions: board/column/task CRUD, moveTask between columns, reorderTask within column, cascade deletes |
| `src/stores/uiStore.test.ts` | 8 | setActiveBoard, toggleSidebar, setSidebarOpen, openTaskDetail, closeTaskDetail |

### Custom Hook Tests (~13 tests)

| File | Tests | Coverage |
| --- | --- | --- |
| `src/hooks/useBoard.test.ts` | 7 | userBoards filtering by user, activeBoard selection and ownership check, activeColumns ordering, getTasksForColumn |
| `src/hooks/useKeyboardShortcuts.test.ts` | 6 | 'b' toggles sidebar, Escape closes task modal, shortcuts suppressed on INPUT/TEXTAREA/contentEditable |

### Component Integration Tests (~27 tests)

| File | Tests | Coverage |
| --- | --- | --- |
| `src/components/auth/LoginForm.test.tsx` | 6 | Renders inputs, empty field validation, non-existent email error, successful login, switch to signup callback |
| `src/components/auth/SignupForm.test.tsx` | 7 | Validation (display name, email format, password length), creates user + welcome board + 5 sample tasks, duplicate email error |
| `src/components/task/TaskCard.test.tsx` | 7 | Renders title/labels/dueDate, opens detail modal on click, overdue styling. Mocks @dnd-kit/sortable |
| `src/components/task/TaskDetailModal.test.tsx` | 7 | Edit title/description on blur, add label, delete task with confirmation dialog, close modal |

### E2E Tests — Playwright (~20 tests)

| File | Tests | Coverage |
| --- | --- | --- |
| `e2e/auth.spec.ts` | 5 | Full signup flow, login with existing credentials, wrong password error, logout, form switching |
| `e2e/board.spec.ts` | 6 | Default columns visible, create new board, switch between boards, rename board, delete board, add column |
| `e2e/task-crud.spec.ts` | 6 | Create task, open detail modal, edit title, add description, add label, delete with confirmation |
| `e2e/drag-and-drop.spec.ts` | 3 | Drag task between columns, reorder within column, drag overlay visibility during drag |

**Total: ~115 tests across 16 test files**

---

## Test Infrastructure Details

### localStorage Mock (setup.ts)

jsdom does not reliably persist localStorage between tests. The setup file provides a controlled mock with `getItem`, `setItem`, `removeItem`, and `clear` methods. The mock is cleared after each test to ensure isolation.

### Web Crypto API Polyfill (setup.ts)

The app uses `crypto.subtle.digest("SHA-256", ...)` for password hashing. jsdom does not provide `crypto.subtle`, so the setup file polyfills it using Node.js `crypto.createHash`. This ensures `hashPassword()` works identically in tests.

### Zustand Store Reset (helpers.ts)

Zustand stores are module-level singletons. The `resetAllStores()` helper calls `setState()` on each store to restore initial values. This MUST be called in `beforeEach` for any test that interacts with stores.

### Data Seeding Helpers (helpers.ts)

* `seedUser(overrides?)` — Creates a user directly in authStore (bypasses signup flow)
* `seedBoard(userId, title?)` — Creates a board with 3 default columns, returns boardId and columnIds
* `seedTask(columnId, boardId, title?)` — Creates a task in a column, returns taskId

### @dnd-kit Mocking (TaskCard tests)

TaskCard uses `useSortable` from @dnd-kit/sortable, which requires a DndContext wrapper. For unit-level component tests, @dnd-kit/sortable and @dnd-kit/utilities are mocked via `vi.mock()` to return neutral values (no transform, no dragging state).

---

## E2E Testing Approach

### Playwright Configuration

* Runs Chromium only (sufficient for a client-side SPA)
* Auto-starts the Vite dev server via the `webServer` config directive
* Screenshots captured on test failure
* Traces recorded on first retry

### Drag-and-Drop E2E Testing

The app uses @dnd-kit with a PointerSensor that requires 5px of movement before activating a drag. E2E drag tests:

1. Get the bounding box of the source element
2. Simulate `mousedown` at the element center
3. Move incrementally (>5px) to trigger the PointerSensor activation
4. Move to the target drop zone coordinates
5. Release with `mouseup`
6. Verify state via localStorage inspection (more resilient than DOM assertions for drag-and-drop)

### localStorage State Verification

E2E tests verify drag-and-drop results by reading the `kanban-boards` key from localStorage and inspecting the persisted Zustand state. This is more reliable than DOM-based assertions for positional operations.

---

## Adding New Tests

### Unit/Integration Tests

1. Create a `.test.ts` or `.test.tsx` file next to the source file
2. Import `resetAllStores` from `src/test/helpers` if testing stores, hooks, or components
3. Call `resetAllStores()` in `beforeEach`
4. Use seed helpers to set up test data
5. Run `npm test` to verify in watch mode

### E2E Tests

1. Create a `.spec.ts` file in the `e2e/` directory
2. Each test should clear localStorage in `beforeEach` and create a fresh user
3. Use Playwright locators (`getByText`, `getByLabel`, `getByRole`) for resilient selectors
4. Run `npm run test:e2e:headed` to debug visually

### Conventions

* Test files are always co-located with their source (except E2E tests in `e2e/`)
* Use `vi.useFakeTimers()` for any date-dependent tests
* Mock external libraries (like @dnd-kit) only when they require context wrappers
* Prefer `userEvent` over `fireEvent` for component interaction tests
* Use `waitFor` for async operations (login, signup)
