## Mentor Grid – Developer Guide

Production-ready React (Vite + TypeScript + Tailwind + shadcn-ui) app with Supabase for auth, database, and Edge Functions.

### Tech Stack
- React 18, TypeScript, Vite
- Tailwind CSS, shadcn-ui (Radix)
- TanStack Query
- Supabase (Auth, Postgres, Edge Functions)

---

## 1) Prerequisites
- Node.js 18+ and npm 9+
- Git
- Optional (recommended for DB/functions): Supabase CLI `npm i -g supabase`

Verify:
```powershell
node -v
npm -v
```

---

## 2) Install & Run
```powershell
# From the project root
npm install

# Start dev server at http://localhost:8080
npm run dev

# Type-check/lint
npm run lint

# Build for production
npm run build

# Preview production build (serves on http://localhost:4173)
npm run preview
```

Dev server port is configured in `vite.config.ts` (host `::`, port `8080`).

---

## 3) Required Configuration (What you must change)

### A. Supabase project credentials
Update your Supabase URL and anon key in:
- `src/integrations/supabase/client.ts`

Replace the placeholders with your project’s values from Supabase → Project Settings → API.

```ts
// src/integrations/supabase/client.ts
const SUPABASE_URL = "https://YOUR-PROJECT-REF.supabase.co";
const SUPABASE_PUBLISHABLE_KEY = "YOUR-ANON-KEY";
```

Notes:
- These are currently hardcoded. For production, consider moving them to Vite env vars (e.g. `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`) and reading via `import.meta.env`.
- After changing values, restart the dev server.

### B. Supabase Auth redirect URLs
Add the following to Supabase → Authentication → URL Configuration:
- `http://localhost:8080` (development)
- Your production domain (when deployed)

If using OAuth providers, configure provider callback URLs to point to your domain(s).

## 4) Application Structure (high-level)
- `src/App.tsx`: Routes for all pages (dashboard, onboarding, admin, etc.)
- `src/pages/*`: Page-level components
- `src/components/*`: UI and feature components
- `src/integrations/supabase/*`: Supabase client and generated DB types
- `supabase/migrations/*`: SQL for schema and policies
- `supabase/functions/*`: Edge Functions

---

## 5) Common Tasks

### Update routes or add pages
Edit `src/App.tsx`. Add `<Route path="/your-path" element={<YourComponent />} />`.

### Query data
Use the exported `supabase` client from `src/integrations/supabase/client.ts` and TanStack Query for fetching/caching.

### Styling
Tailwind is enabled in `index.css` and `tailwind.config.ts`. shadcn-ui components live under `src/components/ui/`.

---

## 6) Production Notes
- Build artifacts: `dist/` (via `npm run build`)
- Host on any static host (Vercel/Netlify/etc). Ensure your Supabase Auth redirect URLs include your production domain.
- If you change the site origin, add it to Supabase Auth → Redirect URLs and CORS settings (if applicable).

---

## 7) Quick Checklist (what you must set)
- Supabase URL and anon key in `src/integrations/supabase/client.ts`
- Supabase Auth redirect URLs (dev + prod)
- Run all SQL migrations in `supabase/migrations/`
- Configure calendar OAuth (if used): provider credentials, callback URIs
- Update branding assets (`public/favicon.ico`, images) and content as desired

---

## 8) Scripts Reference
```json
{
  "dev": "vite",
  "build": "vite build",
  "build:dev": "vite build --mode development",
  "lint": "eslint .",
  "preview": "vite preview"
}
```
