# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server at http://localhost:5173
npm run build    # Production build
npm run lint     # Run ESLint
npm run preview  # Preview production build
```

No test suite is configured.

## Architecture

This is a single-file React app — all logic lives in `src/App.jsx`. There are no sub-components, routing, or external state management.

**State in `App.jsx`:**
- `transactions` — array of `{ id, description, amount, type, category, date }`. `amount` is stored as a string (known bug: arithmetic on it produces string concatenation instead of numeric sums).
- `filterType` / `filterCategory` — controls which transactions are shown in the table.
- The add-transaction form has its own controlled-input state (`description`, `amount`, `type`, `category`).

**Categories** are a hardcoded array: `["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`.

**No persistence** — state resets on page reload.
