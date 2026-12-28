# NoteHub — Next.js App Router

The NoteHub application migrated from React/Vite to Next.js with an App Router architecture.

Part of the GoIT Full-Stack Developer course.

## Live demo

[Open the deployed application](https://06-notehub-nextjs-sable-eight.vercel.app)

## Tech stack

- Next.js
- React
- TypeScript
- TanStack Query
- Axios
- Formik
- Yup
- CSS Modules

## Features / learning objectives

- Notes list, search, creation and deletion
- Server and client component separation
- Individual note details routes and loading/error states

## Local setup

Install Node.js LTS and dependencies:

```bash
npm ci
```

Create `.env.local` with your own `NEXT_PUBLIC_NOTEHUB_TOKEN` for the GoIT NoteHub API. Variables prefixed with `NEXT_PUBLIC_` are exposed to the browser; use only a development token intended for the exercise.

```bash
npm run dev
```

Open http://localhost:3000. Use `npm run build` to create a production build and `npm start` to run it.
