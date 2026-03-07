# Frontend audit (React + Vite + mixed JS/TS/CSS + Firebase)

## What exists today

This repository currently has **two different frontend folders**:

1. `frontend/` (active app)
   - Mixed JavaScript + TypeScript setup.
   - React client code is mainly in `frontend/client`.
   - Tailwind is configured and used.
   - Firebase Hosting/Firestore/Storage config is present.
2. `Frontend/` (capital F)
   - Looks like a separate starter Vite React app scaffold.
   - Minimal sample app with independent `package.json` and `src/`.

## Evidence of mixed stack in `frontend/`

- JavaScript/JSX files: pages, components, contexts in `frontend/client/**/*.jsx`.
- TypeScript files: tooling/server/utils in `frontend/**/*.ts` (for example `vite.config.ts`, `server/*.ts`, `client/lib/utils.ts`).
- Tailwind CSS pipeline:
  - `tailwind.config.ts`
  - `postcss.config.js`
  - Tailwind directives in `client/global.css`
- Traditional/custom CSS also exists:
  - `client/global.css` (large custom stylesheet + Tailwind layers)
  - `client/g2.css`

## Firebase configuration found

- Client SDK initialization and exports:
  - `client/firebase.js` (`initializeApp`, Auth, Firestore, Storage)
- Project-level Firebase deployment/rules:
  - `firebase.json` (hosting + firestore + storage)
  - `firestore.rules`
  - `firestore.indexes.json`
  - `storage.rules`

## Why it feels distorted

The current structure blends multiple approaches at once:

- React app code in JS/JSX, but build/server/config in TS.
- Tailwind utility classes and a large handcrafted global CSS theme file together.
- A second independent `Frontend/` app beside `frontend/`, which increases confusion for contributors.

## Recommended cleanup order (safe, incremental)

1. **Pick one canonical frontend folder**
   - Keep `frontend/` as source of truth.
   - Archive/remove `Frontend/` after confirming it is unused by CI/deploy scripts.

2. **Unify language strategy**
   - Option A: keep JS/JSX for feature code and TS only in tooling/server (document clearly).
   - Option B: migrate app files from `.jsx` to `.tsx` progressively.

3. **Clarify CSS strategy**
   - Keep Tailwind for components and restrict custom CSS to tokens/layout primitives.
   - Split `global.css` into smaller purpose-based files if it keeps growing.

4. **Document Firebase boundaries**
   - Keep secrets in env when needed; retain public config in client init.
   - Add a short README section listing what each Firebase file controls (hosting, rules, indexes).

5. **Add a contributor map**
   - Include a quick “where to edit what” section in `frontend/README.md`.

## Quick orientation for new contributors

- App entrypoint: `frontend/client/App.jsx`
- Global styles + Tailwind directives: `frontend/client/global.css`
- Tailwind config: `frontend/tailwind.config.ts`
- Vite client config: `frontend/vite.config.ts`
- Dev server/backend bridge: `frontend/server/index.ts`
- Firebase client config: `frontend/client/firebase.js`
- Firebase deploy config: `frontend/firebase.json`
