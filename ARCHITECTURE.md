# Architecture notes

Short notes on how the project is organised. The source is in a private repository and is available on request.

## Layout

| Folder | Contents |
|---|---|
| `app/` | Expo Router routes: `(auth)`, `(tabs)` for the member app, and `admin` for the admin screens. Route files import screens from `src/features/`. |
| `src/features/` | Screens and feature logic: auth, hub, feed, iron-log, leaderboard, coaches, shop, profile and admin. |
| `src/components/` | Shared UI building blocks and layout pieces. |
| `src/services/supabase/` | Supabase client and the auth, club sync, admin and storage helpers. |
| `src/store/` | Zustand store, persisted with AsyncStorage. |
| `src/providers/` | App providers, session sync and the Realtime subscription. |
| `src/theme/` | Design tokens. |
| `supabase/migrations/` | SQL schema, functions, triggers and access policies. |

## Data flow

- Club data (profiles, feed, rewards, coaches, products, check-ins) is read from Supabase and kept in the Zustand store.
- Supabase Realtime changes trigger a debounced resync of that data.
- Iron Log data lives only in the local store.

## Status

Members choose their own password, admins use individual accounts, and permissions are enforced by database policies. This has been tested only against a local database, not a live Supabase project. Database permission tests exist; app tests do not.
