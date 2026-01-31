# Kanban Todo App — Project Overview

A modern, web-based Kanban task management application built with React 19, TypeScript, and Vite. Users can organize tasks visually across customizable boards and columns with drag-and-drop support, labels, due dates, and persistent local storage.

---

## Key Highlights

| Area | Details |
| --- | --- |
| **Framework** | React 19 + TypeScript 5.7 |
| **Build Tool** | Vite 6 |
| **Styling** | Tailwind CSS v4 |
| **State Management** | Zustand 5 (persisted to localStorage) |
| **Drag & Drop** | @dnd-kit (core + sortable) |
| **Auth** | Client-side SHA-256 hashing (demo/prototype grade) |
| **Backend** | None — fully client-side SPA |
| **Testing** | Vitest (unit/integration) + Playwright (E2E) — ~115 tests across 16 files |

---

## Core Capabilities

* **Multi-board management** — Create, rename, and delete Kanban boards. Each board auto-generates "To Do", "In Progress", and "Done" columns.
* **Task lifecycle** — Create, edit, delete tasks with titles, descriptions, labels (10 color options), and due dates with overdue indicators.
* **Drag & drop** — Move tasks within and across columns using @dnd-kit with keyboard accessibility (Tab, Space, Arrow keys).
* **Client-side auth** — Signup/login with SHA-256 password hashing via the Web Crypto API. Session persisted in localStorage.
* **Responsive UI** — Collapsible sidebar, toast notifications, keyboard shortcuts (Escape to close modals, 'b' to toggle sidebar).
* **Automated regression testing** — Full test suite with Vitest for unit/integration tests and Playwright for end-to-end browser tests. All tests must pass before any task is considered complete.

---

## Project Status

This application is a **fully functional client-side prototype**. It demonstrates strong architectural practices (normalized state, memoized components, clean separation of concerns) but is designed for demo/prototype purposes — there is no server backend, no database, and no production-grade security.

**For production readiness**, the app would need:

* Backend API and database for persistent storage
* Server-side authentication and session management
* ~~Testing infrastructure (unit, integration, E2E)~~ — Done
* CI/CD pipeline and deployment configuration

---

## Documentation

* [Architecture & Tech Stack](Architecture-&-Tech-Stack)
* [Features & Components](Features-&-Components)
* [Data Model & State Management](Data-Model-&-State-Management)
* [Setup & Development Guide](Setup-&-Development-Guide)
* [Testing Architecture & Usage](Testing-Architecture-&-Usage)
