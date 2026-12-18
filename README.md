# Advanced React to-do · Context, hooks and memoization

A **React** to-do list that saves its data in the browser. It was built to practice the **Context API**, **custom hooks** and **memoization** (`useMemo`, `useCallback` and `React.memo`), with tests in **Vitest**.

Built as an exercise for the EBAC course module on advanced React. The app's interface is in Portuguese.

## Features

- Add tasks of up to 200 characters, rejecting text with only spaces.
- Complete, reopen and delete tasks.
- Filter by all, pending and done.
- Counters and a progress bar.
- Tasks saved in `localStorage`, kept after a reload.
- Recovery from invalid data and a warning when storage fails.
- Dark theme, mobile-first layout and keyboard navigation.

## Technical decisions

- `TodoProvider` holds `todos` and `filter`. Components read them through the `useTodos` hook.
- The form text lives in local state, so typing doesn't update the Context or re-render the list.
- The `useLocalStorage` hook reads the saved value with format validation and persists changes with `useEffect`.

### Memoization

- `TodoList` uses `useMemo` to recompute the filter only when the list or the filter changes.
- `TodoStats` uses `useMemo` to count the completed tasks.
- `TodoItem` uses `React.memo` and receives stable callbacks through `useCallback`.
- Completing a task replaces only that task's object. The others keep their reference and don't re-render.

## Tests

The tests cover adding, completing, reopening and deleting tasks, the three filters, empty text, form focus, persistence after remounting, invalid data and unavailable `localStorage`.

## Tech stack

- React 19 and JavaScript
- Vite
- Vitest, Testing Library and jsdom
- Mobile-first CSS

## Getting started

Requirements: Node.js 22.12 or newer and npm.

```bash
npm ci
npm run dev
```

Open the address Vite prints (usually http://localhost:5173).

| Command | What it does |
|---|---|
| `npm test` | Runs the tests |
| `npm run build` | Builds the production version into `dist/` |
| `npm run preview` | Serves the production version locally |

## Project structure

```text
src/
  components/   # form, filters, list, item and stats
  context/      # TodoContext, TodoProvider and useTodos
  hooks/        # useLocalStorage
  App.jsx
  main.jsx      # entry point with the Provider
tests/          # behavior tests
```

## Author

Built by **Lucas de Oliveira**, Python back-end developer.

[ilucasoliveira.dev](https://ilucasoliveira.dev/en/) · [LinkedIn](https://www.linkedin.com/in/ilucasoliveira/) · [GitHub](https://github.com/ilucasoliveira)
