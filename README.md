# InternHub — Internship Dashboard

A small React + TypeScript application for exploring internship listings. It uses a local JSON file as a mock API and includes search, combined filters, a details route and a client-side application form.

## Requirements

- Node.js 18 or newer
- npm
- Git (for pushing the project to GitHub)

## Run locally

1. Extract the ZIP file.
2. Open the `internship-dashboard` folder in VS Code.
3. Open the VS Code terminal (**Terminal → New Terminal**).
4. Install dependencies:

   ```bash
   npm install
   ```

5. Start the development server:

   ```bash
   npm run dev
   ```

6. Open the local URL printed by Vite (usually `http://localhost:5173`).

To check the production build:

```bash
npm run build
```

## Features

- Internship cards loaded from `public/mock-data.json` using the browser's native `fetch` API.
- Search by internship title or company.
- Location and category filters; all active filters combine with AND logic.
- Details route at `/internships/:id`.
- Apply form with name, email and cover-note validation.
- A success state after a valid application. The submission is stored only in component state; it is not sent to a backend.
- Loading, error and no-results states.
- Responsive layout for desktop and smaller screens.
- A short simulated delay and a 12% simulated load failure to make loading/error handling testable. Refresh the page to retry after a simulated error.

## Architecture

The UI was split into components by responsibility, following the component-decomposition approach from React's *Thinking in React* guide.

```text
BrowserRouter
└── App
    └── Routes
        └── AppLayout
            ├── Sidebar / Topbar
            └── Outlet
                ├── HomePage
                │   ├── SearchBar
                │   ├── FilterSelect (Location)
                │   ├── FilterSelect (Category)
                │   ├── InternshipCard
                │   │   └── Badge
                │   └── StateMessage
                └── InternshipDetailsPage
                    ├── Badge
                    ├── ApplyForm
                    └── StateMessage
```

### State decisions

- `useState` is used for the search text, selected filters, form fields, validation messages and local application confirmation. These are independent, straightforward state values with direct update handlers.
- `useEffect` in `useInternships` loads the JSON once when the hook mounts. An `AbortController` prevents an outdated request from updating an unmounted component.
- `useMemo` derives unique filter options and the filtered list from the source data and current filter values.
- `useReducer` was not necessary here. The form and filter state are small and do not have a complex set of related transitions. If the form later gained multiple steps, draft persistence or many coordinated actions, a reducer could make those transitions easier to manage.
- Search and filter state lives in `HomePage`, the nearest common parent of the controls and results. The details page owns its own application state. This avoids passing state through unrelated components.

## Main folders

```text
public/
  mock-data.json
src/
  components/     Reusable UI components
  hooks/          Data-fetching hook
  pages/          Route-level screens
  types/          Shared TypeScript interfaces
  App.tsx
  main.tsx
  styles.css
```

## Notes

This is a frontend-only practice project. Internship data is static mock data, and application submissions are not saved after the page is refreshed. No API key or backend is required.
