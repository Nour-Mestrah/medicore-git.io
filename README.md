# MediCore — Clinic Management Dashboard

A polished, production-style admin dashboard for managing a small clinic's
doctors, patients, and appointments. Built as an Advanced Web project that
demonstrates the concepts from Sessions 1–5 in a single cohesive app.

## Tech stack

- **Frontend:** React (JSX), TypeScript, TanStack Router, Tailwind CSS
- **State:** React hooks (`useState`, `useEffect`, `useMemo`) + a tiny
  external store with `useSyncExternalStore`
- **Persistence:** `localStorage` (acts as an in-memory database the same
  way the ASP.NET backend would, but client-side for the demo)
- **Backend (planned):** ASP.NET Core Web API (C#) with REST controllers
  for `/api/doctors`, `/api/patients`, `/api/appointments` returning JSON

## Mapping to Sessions 1–5

| Session | Topic | Where it appears |
|--------|-------|------------------|
| 1 | Modern Web Architecture / SPA / JSON | TanStack Router SPA, JSON-shaped data in `src/lib/clinic-store.ts`, REST-style method names ready to swap for `fetch()` |
| 2 | React Fundamentals (JSX, components, props) | `StatCard`, `StatusBadge`, `Sidebar`, `Header`, `ConfirmDialog`, `Skeleton`, `Modal`, `FieldRow` — all reusable, all prop-driven |
| 3 | State & Events (useState, controlled forms, validation) | Login form, doctor/patient/appointment forms in their respective routes — all controlled inputs with `onChange`, `onSubmit`, validation, and error messages |
| 4 | Hooks & Routing (useEffect, fetching, multi-page SPA) | `useEffect` for auth hydration & simulated fetching; `useSimulatedFetch` custom hook with loading skeletons; multi-page SPA navigation via `<Link>` with no full reloads |
| 5 | ASP.NET Core Web API (REST, GET/POST/PUT/DELETE, JSON) | Store API mirrors the planned backend: `addDoctor` → `POST /api/doctors`, `updateDoctor` → `PUT`, `deleteDoctor` → `DELETE`, `useClinicStore` → `GET`. Swap each call for `fetch()` to wire up the real backend. |

## Pages

1. **Login** — full-name / email / role / password with validation
2. **Dashboard** — stat cards, recent appointments, activity feed
3. **Doctors** — searchable cards, add/edit modal, available days, fee
4. **Patients** — table with search + status filter, full CRUD
5. **Appointments** — booking with **duplicate prevention** (same doctor /
   date / time is blocked), inline status changes, filters
6. **Reports** — summary cards + bar charts for status & specialty
7. **Profile** — edit account info, preference toggles

## UX polish

- Sidebar + sticky top header layout
- Toast notifications (sonner) on every create / update / delete
- Confirm dialogs before destructive actions
- Empty states and loading skeletons
- Responsive: collapses cleanly on tablet/mobile
- Semantic design tokens in `src/styles.css` (oklch colors, gradients,
  shadows) — no ad-hoc colors in components

## Connecting the ASP.NET Core backend

The frontend store (`src/lib/clinic-store.ts`) is intentionally shaped like
a REST client. To plug in your real API, replace each method body with a
`fetch()` call, for example:

```ts
addDoctor: async (d) => {
  const res = await fetch("/api/doctors", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(d),
  });
  const created = await res.json();
  state = { ...state, doctors: [...state.doctors, created] };
  emit();
},
```

No UI code needs to change — components only call `store.addDoctor(...)`.

## Project structure

```
src/
  components/
    clinic/         Reusable UI: Sidebar, Header, StatCard, StatusBadge,
                    ConfirmDialog, Skeleton
    ui/             shadcn/ui primitives
  hooks/
    useSimulatedFetch.ts   Tiny custom hook mimicking an API call
  lib/
    clinic-store.ts        In-memory store + auth (REST-shaped API)
  routes/
    index.tsx              /              Login page
    _app.tsx               layout         Auth-gated shell with Sidebar
    _app.dashboard.tsx     /dashboard
    _app.doctors.tsx       /doctors
    _app.patients.tsx      /patients
    _app.appointments.tsx  /appointments
    _app.reports.tsx       /reports
    _app.profile.tsx       /profile
  styles.css               Design system (oklch tokens, gradients, shadows)
```