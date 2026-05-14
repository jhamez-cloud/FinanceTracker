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
- **State**: React useState (no external state management)
- **Structure**: Single-component app in `src/App.jsx`
- **Styling**: CSS in `src/App.css`

The main App component handles:
- Transaction list management (add/view/filter)
- Income/expense calculations
- Form handling for new transactions

Data is stored in-memory only (no persistence).