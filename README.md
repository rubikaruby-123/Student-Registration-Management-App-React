# CampusFlow – Smart Student Registration & Management System

React + Vite app with working CRUD (React state + localStorage), search/filter/sort/pagination,
four switchable themes, glassmorphism UI and reduced-motion-aware animations.

## Run locally
Requires Node.js 18 or newer.

    npm install
    npm run dev          # opens http://localhost:5173

## Production build
    npm run build        # output in dist/
    npm run preview      # serve the build locally

Static hosts need a fallback to index.html so deep links such as /students work.

## Structure
- src/context – StudentContext (single data source for all CRUD) and ThemeContext
- src/utils/storage.js – repository layer; swap its functions for fetch() calls to add a backend
- src/utils/validation.js – form validation rules
- src/components, src/pages – UI; src/styles – themes.css (CSS variables), global.css, animations.css
