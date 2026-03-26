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

The app is split into four components. `App.jsx` is the only stateful root — it owns `transactions` and passes data/callbacks down.

| Component | File | Owns state | Props |
|---|---|---|---|
| `App` | `App.jsx` | `transactions` | — |
| `Summary` | `Summary.jsx` | none | `transactions` |
| `TransactionForm` | `TransactionForm.jsx` | form fields | `onAdd` |
| `TransactionList` | `TransactionList.jsx` | `filterType`, `filterCategory` | `transactions` |

**Data flow:**
- `App` passes `transactions` to `Summary` and `TransactionList`.
- `App` passes `handleAdd` as `onAdd` to `TransactionForm`, which builds the transaction object and calls it.
- `TransactionList` manages its own filter state internally.

**Transaction shape:** `{ id, description, amount (number), type ("income"|"expense"), category, date (YYYY-MM-DD) }`

**Categories** are a hardcoded array defined in both `TransactionForm` and `TransactionList`: `["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`.

**No persistence** — state resets on page reload.
