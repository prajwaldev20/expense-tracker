# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:5173
npm run build     # Production build
npm run lint      # Run ESLint
npm run preview   # Preview production build
```

## Architecture

This is a React 19 + Vite single-page app with no routing, no backend, and no state management library. All state lives in a single `useState`-based component: `src/App.jsx`.

**Data model** — each transaction has: `id`, `description`, `amount` (stored as a string, not a number — this is a known bug), `type` (`"income"` | `"expense"`), `category`, and `date`.

**Known issues in the starter** (intentional for the course):
- `amount` is stored as a string; arithmetic like `reduce((sum, t) => sum + t.amount, 0)` concatenates instead of summing, so totals display incorrectly.
- "Freelance Work" is categorized as `"income"` in description but hardcoded as `type: "expense"`.
- UI is intentionally bare; styling is in `src/App.css` and `src/index.css`.

**Categories** are a hardcoded array in `App.jsx`: `["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`.
