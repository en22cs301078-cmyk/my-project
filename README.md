# LittleShield

LittleShield is a responsive vaccination management dashboard built with React and TypeScript. It helps parents track child vaccination schedules, manage records, and receive reminders from a clean, modern interface.

## Features

- User registration and login flow (mocked in-browser)
- Child profile management
- Vaccination schedule tracking
- Timely appointment reminders
- Secure local storage for demo data
- Admin-style analytics and settings pages

## Tech stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn-ui / Radix UI
- React Router DOM
- React Query
- React Hook Form + Zod
- LocalStorage for demo persistence

## Getting started

### Prerequisites

- Node.js 18+ installed
- npm available

### Install dependencies

```sh
cd child-health-guardian-app-main/child-health-guardian-app-main
npm install
```

### Run the app

```sh
npm run dev
```

Then open:

- `http://localhost:8080`

## Project structure

- `src/pages/` - top-level page components
- `src/components/` - reusable UI and feature components
- `src/context/` - authentication and language providers
- `src/hooks/` - custom hooks for vaccination data and utilities
- `src/lib/` - shared helper utilities
- `public/` - static assets

## Notes

- The current implementation uses browser `localStorage` for users and vaccination records.
- There is no external backend or database configured yet.

## Scripts

- `npm run dev` - start development server
- `npm run build` - build production assets
- `npm run preview` - preview production build locally
- `npm run lint` - run ESLint

## Contact

For changes or branding updates, edit the relevant source files in `src/`.
