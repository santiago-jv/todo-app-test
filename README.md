# Task board

React and TypeScript task manager with a Zustand store. The sidebar, task list, cards and form live in `src/components/`. State changes are centralized in `src/store/useTodoStore.ts`.

## Local development

Start the Vite server, create a task through the form and check that the corresponding card appears in the list. Use `npm run lint` to check the source.

```sh
npm ci
npm run dev
```

Run `npm run build` to check the production build locally.
