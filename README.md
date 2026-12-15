# Pro Max Gym

A gym club app built with Expo and Supabase: a member app (iOS, Android, web) plus admin screens for the club owner. It is an independent MVP built around a gym use case. It was never sold, delivered or used by a real gym, and it has no real users.

This repository is the public case study. The source is in a private repository and is available on request.

## What is built

- **Accounts with admin approval.** Members sign up, then wait on a pending screen where they fill in their athlete profile (photo, training phase, body weight, personal records). When an admin approves them, the app moves them into the main tabs without a manual refresh.
- **Club feed.** Posts with images, pinning, favourites with counters and external video links. Images keep their aspect ratio and open in a fullscreen viewer.
- **Leaderboard.** Members ranked by consistency days, with your own rank and an admin-controlled monthly reward banner.
- **Check-in.** Members tap IN or OUT on the hub, which shows a live floor count (check-ins older than 3 hours no longer count). One consistency day is recorded per member per day, and the streak is kept in sync by a database trigger.
- **Coaches.** A trainer directory with specialties, session prices and a WhatsApp link.
- **Shop catalogue.** A product catalogue with prices and a detail view.
- **Image upload.** Avatars and admin images are resized to at most 1080 px, encoded as WebP and stored in Supabase Storage.
- **Admin screens.** Member approval and expiry dates, feed posts, the monthly reward, coaches and products.
- **Realtime refresh.** Club data updates across devices through Supabase Realtime.
- **Iron Log.** A workout logger with PPL, Bro and Arnold splits, custom exercises, sets, reps, weights, a rest timer and PR detection. Data is stored on the device with Zustand and AsyncStorage. The best-lift summary is copied to the member profile.

## Technical notes

- **Approval flow.** The pending screen listens for the approval update over Realtime and polls every 10 seconds as a backup, so a missed event does not leave a member stuck (`src/features/auth/PendingAthleteSetupScreen.tsx`).
- **Realtime lifecycle.** One channel covers the club tables. Events are debounced by 300 ms into a single resync. The channel is closed when the app goes to the background and reopened, with a full resync, when it returns (`src/providers/AppProviders.tsx`).
- **Database.** PostgreSQL schema in SQL migrations, with PL/pgSQL functions for member approval, floor status and consistency tracking, plus triggers for streaks and favourite counts.

## Stack

Expo SDK 58, Expo Router, React Native, TypeScript, NativeWind, Zustand with AsyncStorage, and Supabase (PostgreSQL, Auth, Storage, Realtime, PL/pgSQL functions).

## Status

**Works:** the features listed above under "What is built" are connected to Supabase in the code, except Iron Log, which is local only.

**Limited:**
- Iron Log has no dated workout history and is not synced beyond the best-lift summary.
- Members choose their own password, admins use individual accounts, and permissions are enforced by database policies. This has been tested only against a local database, not a live Supabase project.
- The project has not been deployed or tested with real members.
- Some installed libraries are not used yet: React Query, react-hook-form, zod and the translation setup.

**Not built:** payments, reservations or booking, push notifications, automated app tests, and any hosted deployment.

## Author

Wajdi, [@wajdi0mk](https://github.com/wajdi0mk)
