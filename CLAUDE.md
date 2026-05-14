# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A basic expense tracker app built with React and Vite. This is intentionally a starter project with known bugs and messy code that would be improved through development.

## Commands

```bash
npm install    # Install dependencies
npm run dev    # Start dev server (http://localhost:5173)
npm run build  # Build for production
npm run lint   # Run ESLint
npm run preview # Preview production build
```

## Architecture

- **Framework**: React 19 with Vite 7
- **State**: React useState managed in App component (no external state management)
- **Component Structure**:
  - `App.jsx` - root component, manages transactions state and form/filter state
  - `components/Summary.jsx` - displays income, expenses, and balance (calculates internally)
  - `components/TransactionForm.jsx` - add transaction form
  - `components/TransactionList.jsx` - transaction table with filtering
- **Styling**: Each component has its own CSS file in `src/components/`
- **Shared constants**: `CATEGORIES` exported from TransactionForm for reuse

Data is stored in-memory only (no persistence).