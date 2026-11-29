# Pro Max Gym — Architecture Rules

## Folder responsibilities

| Folder | Responsibility |
|---|---|
| `app/` | Expo Router routes and navigation **only**. Route files import screens from `src/features/*` and contain no business logic. |
| `src/features/<feature>/` | All real logic and UI for a feature. When a feature grows, split it into `components/`, `hooks/`, `services/`, `store/`, `types/`, `utils/`, `constants/` — only the subfolders it actually needs. |
| `src/components/ui/` | Generic, brand-styled building blocks (Button, Card, Modal, Input, Skeleton…). No feature knowledge. |
| `src/components/layout/` | Screen shells, headers, tab bar pieces. |
| `src/services/supabase/` | Supabase client and shared remote helpers. |
| `src/services/database/` | Expo SQLite setup and migrations (offline Iron Log data). |
| `src/store/` | Global Zustand stores (app-wide only; feature stores live in their feature). |
| `src/hooks/`, `src/utils/`, `src/constants/`, `src/types/` | Cross-feature shared code. |
| `src/theme/` | Pro Max design tokens (colors, spacing, typography). |
| `supabase/migrations/`, `supabase/seed/` | SQL schema, RLS policies, seed data. |
| `docs/` | Product specification, design reference screenshots, architecture notes. |

## Rules

1. Features never import from another feature's internals — share via `src/` shared folders.
2. Import alias: `@/` → `src/`, `@assets/` → `assets/`.
3. Permissions are enforced in Supabase RLS, never only in the UI.
4. **Admin is separate.** The mobile app (iOS + Android) is the member app only. No admin screens, routes, or admin-only code ship in this app. The admin dashboard architecture will be decided later.
5. Do not create empty placeholder files just to fill folders (`.gitkeep` is used only so git tracks empty folders).

## Design reference

`docs/design-reference/` holds the prototype screenshots and `pro_max_gym_mvp_pitch_deck.tsx` (the original React **web** prototype). It is a visual/logic reference only: it is excluded from TypeScript, never imported, and its features are filtered by the MVP spec (e.g. no reservations, discounts, referral, VIP renewal, booking calendar).
