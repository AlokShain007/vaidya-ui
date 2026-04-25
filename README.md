# VAIDYA — Elder Care UI (React + Vite + Tailwind)

VAIDYA is a **frontend UI prototype** for an elder-focused, at-home healthcare experience. It’s built to demonstrate a calm, accessible interface for families to explore services, plans, and a mock booking flow.

**Important**: this is **UI-only**. There is **no backend** and **no real booking**; form submission is simulated.

## What’s included

- **Pages / routes**
  - `/` — Home (hero, quick actions, plans, contact sections)
  - `/services` — Services listing
  - `/booking` — Booking form (mock submit)
  - `/plans` → redirects to `/#plans`
  - `/contact` → redirects to `/#contact`
- **Elder Mode**
  - A UI accessibility toggle labeled **“Elder Mode”**
  - Persists to `localStorage` under the key `vaidya_ui`
- **Mock data**
  - Services, plans, and homepage content live in `src/mock/data.js`

## Tech stack

- **React** (frontend UI)
- **Vite** (dev server + build)
- **React Router** (routing)
- **Tailwind CSS** (styling + design tokens in `tailwind.config.js`)
- **ESLint** (linting)

## Requirements

- **Node.js**: use a modern LTS (Node 18+ recommended)
- **npm**: comes with Node

## Setup & run

Install dependencies:

```bash
npm install
```

Start the dev server:

```bash
npm run dev
```

Vite will print a local URL (commonly `http://localhost:5173`).

## Build & preview (production-like)

Create a production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Lint

```bash
npm run lint
```

## Project structure

```text
newVadh/
  public/                 # static assets
  src/
    components/           # UI building blocks (Navbar, Footer, Layout, etc.)
    pages/                # route pages (Home, Services, Booking, 404)
    mock/                 # mock content used by UI
      data.js
    state/                # small UI state container (Elder Mode)
      ui.jsx
    App.jsx               # routes
    main.jsx              # app bootstrap (Router + UIProvider)
    index.css             # Tailwind + global styles
  index.html              # Vite entry HTML
  tailwind.config.js      # theme tokens (vaidya colors, shadows, etc.)
  vite.config.js          # Vite config
```

## Notes / behavior

- **Booking is mocked**: the submit button waits briefly and then shows a “Request received (mock)” message.
- **Query param support**: booking page supports preselecting a service, e.g. `/booking?service=Medicine%20Delivery`.

## Troubleshooting

- **Port already in use**
  - Stop the other process, or run Vite on another port:

```bash
npm run dev -- --port 5174
```

- **Install errors / weird dependency state**

```bash
rm -rf node_modules package-lock.json
npm install
```

## License

If you want a license file added (MIT/Apache-2.0/etc.), tell me which license you prefer.
