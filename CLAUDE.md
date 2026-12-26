# blp-fe

Web app for Birulangit Photography POS: React 18 + Vite 4 + TypeScript, Chakra UI v2, Redux Toolkit, React Router v6, Formik + Yup.
Domain, the contract with the backend, and the git workflow: see `../CLAUDE.md` (exists only in the local workspace).

## Two generations of code

- **Active**: `src/ui/**` (pages + components), `src/controller`, `src/interactor`, `src/repositories`, `src/interfaces`, `src/entities`, `src/utils`, `src/theme`. All new code goes here.
- **Legacy** (leftover from the Circle K POS project, not routed, scheduled for deletion): `src/pages/**` and `src/component/**`. Use it only as reference when porting logic (e.g. `component/Cart`, `component/ProductList`) into `src/ui`. Its endpoints (`VITE_APP_API_BASE_URL`, `/product`, `/category`) no longer exist in the backend.

## Data flow

Mirrors the backend: component → controller → interactor → repository (axios). Full example: `src/ui/dashboard/transaction/main-transaction.tsx`.

- Per-resource contracts in `src/interfaces/`, data shapes in `src/entities/`.
- Repositories build URLs from `import.meta.env.VITE_APP_API_URL` + `/v1/<resource>` and return `res.data.data`.
- Env: the browser only sees `import.meta.env.VITE_*` (defined in `.env`, template `.env.example`).

## Routing & auth

- All routes live in `src/app.tsx` (`createBrowserRouter`). Dashboard pages are children of `/dashboard`, wrapped in `ManagerEmployeeProtectedRoute` (role 1/2).
- Auth state lives in the Redux `AuthReducer` (`src/utils/redux/reducer/auth-reducer.ts`); tokens in `localStorage` (`accessToken`, `refreshToken`).
- `<Auth>` in `src/main.tsx` runs `keepLogin` before the app renders, so the user is already in the store when the first route is evaluated.

## UI

- Style with Chakra props + theme tokens (`useTheme()` → `theme.colors.primary/secondary/border/ring`); defined in `src/theme/`.
- Responsive via breakpoint objects: `flexDir={{ base: 'column', md: 'row' }}`.
- Files in `src/ui/` are kebab-case, one `export default function` component per file; sub-components go in a sibling `component/` folder.
- `npm run lint` runs with `--max-warnings 0`.
