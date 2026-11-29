# 🏋️‍♂️ PRO MAX GYM — Medenine HQ (Full-Stack Fitness Club Ecosystem)

![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android%20%7C%20Web-E11D24?style=for-the-badge)
![Expo](https://img.shields.io/badge/Expo_SDK_54-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/NativeWind_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Status](https://img.shields.io/badge/Access-Proprietary_Client_Project-amber?style=for-the-badge)

> **🔒 Commercial & Proprietary Notice:** This repository serves as the **Public Architecture & Product Case Study** for **Pro Max Gym (Medenine, Tunisia)**. The production source code is maintained in a private repository (`ProMax-GYM-Core`) to protect client business logic and member data infrastructure.

---

## ⚡ Executive Overview

**Pro Max Gym — Medenine HQ** is a high-contrast **Crimson (`#E11D24`) & Obsidian (`#0A0A0C`)** cross-platform mobile application and real-time front-desk Web Admin Dashboard built for an elite strength & hypertrophy club.

It replaces paper membership cards, generic workout notebooks, and WhatsApp broadcast clutter with a unified digital ecosystem connecting athletes on the gym floor directly to the front desk in real time.

---

## 🔥 Core Engineering Highlights

### 1. Real-Time Live Floor Crowd Meter (`Supabase Realtime WebSockets`)
- Athletes tap **`● IN`** when stepping onto the gym floor and **`● OUT`** when leaving.
- Every active phone and the front-desk Admin Dashboard update immediately via **Supabase Postgres Changes WebSockets** (`public.profiles.is_on_floor`), displaying exact live occupancy ratios and incrementing the athlete's daily consistency streak (`🔥 days`).

### 2. Custom "Iron Passkey" Authentication & Live Onboarding Gate
- **Dumbbell Rack Passkey:** Members authenticate using their **Phone Number** combined with their **Favorite Dumbbell Weight (`5kg`–`50kg`)** selected from an interactive visual rack.
- **Zero-Dead-End Pending Approval Flow:** Immediately after sign-up, unapproved athletes (`is_active = false, vip_label = 'PENDING'`) enter an interactive **"⏳ Pending Approval — Complete Your Athlete Profile"** screen where they upload their WebP avatar, pick their Training Phase (`BULKING MODE 🦍`, `CUTTING MODE ⚡`, `PR HUNTER 🏆`), log their Body Weight, and enter their Bench/Squat/Deadlift Personal Records.
- **Instant Live Unlock:** The moment the front-desk Admin sets their `dd/mm` expiration date and clicks **Approve** in `/admin`, a Realtime WebSocket event transitions the member's phone straight into the main `/(tabs)` app without re-logging in.

### 3. Local-First "Iron Log" Workout & PR Engine (`Zustand + AsyncStorage`)
- **Zero-Latency Gym Floor Logging:** Workout splits (**PPL**, **Bro Split**, **Upper/Lower**), custom exercises, sets, weights, and reps are stored **100% locally on the device** for instant response even in low-signal gym zones.
- **Cloud-Synced PR Telemetry:** Whenever an athlete completes a set that breaks their Personal Record (or edits their Best Lifts in their Digital Athlete Pass), their `pr_summary` and `best_squat_pr` sync automatically to `public.profiles` so the Admin and Club Pass reflect their latest strength milestones.

### 4. Gamified Consistency Leaderboard & Unlockable Monthly Championship Prize
- Ranks all active club athletes by verified training consistency (`streak_days`).
- Features an Admin-controlled **Monthly Reward Banner** that toggles live between a locked teaser (`MONTHLY REWARD: SOON 🔒`) and an interactive prize showcase with an expandable high-resolution reward modal.

### 5. Adaptive Club Media Pipeline (`WebP Compression & Dynamic Aspect Ratios`)
- **Client-Side WebP Compression:** All member avatars and Admin media uploads (`feed`, `rewards`, `coaches`, `products`) are proportionally resized (up to `1080px` max dimension) and encoded to lightweight `.webp` binaries before uploading to Supabase Storage buckets (`avatars` and `club-media`).
- **Smart `<AdaptiveFeedImage />` Component:** Dynamically calculates each photo's natural aspect ratio (`4:5` vertical portrait to `16:9` landscape) so vertical gym photos never crop athletes' heads or shoes, complete with a Tap-to-Expand Fullscreen Zoom Modal.

---

## 🏛️ System Architecture

```mermaid
flowchart TB
  subgraph Client["Expo SDK 54 Cross-Platform App (iOS • Android • Web)"]
    Auth["(auth) Iron Passkey Login & Pending Athlete Setup"]
    Tabs["(tabs) 6-Tab Member Experience\nHub • Feed • Iron Log • Ranks • Coaches • Shop"]
    Admin["/admin Web Command Center\nOverview & Approvals • Feed • Reward • Coaches • Shop"]
    Store["Zustand Persisted Store (useGymStore)\n100% Local Workout Splits & Sets + Cloud Telemetry"]
  end

  subgraph Backend["Supabase Cloud Backend"]
    PG[("PostgreSQL Database + RLS\nprofiles • feed_posts • post_favorites\nleaderboard_rewards • coaches • products\nfloor_checkins • consistency_days")]
    RT["Supabase Realtime WebSockets\nLive Floor Count & Instant Member Approval"]
    ST["Supabase Storage Buckets\navatars/* & club-media/* (WebP)"]
  end

  Auth <--> PG
  Tabs <--> Store
  Store <--> PG
  Admin <--> PG
  RT --> Store
  RT --> Admin
  Auth --> ST
  Admin --> ST
```

---

## 📱 Product Modules Breakdown

| Module | Route | Key Capabilities |
| :--- | :--- | :--- |
| **Club Hub** | `/(tabs)` | Enlarged Digital Member Pass Card, Rank & Expiry (`dd/mm`), Tappable Training Phase, Best PRs bar, **Live Floor Crowd Meter**, Today's Split Quick-Launch, and Club News preview. |
| **Club Feed** | `/(tabs)/feed` | Official Medenine HQ announcements, pinned broadcasts, uncropped adaptive WebP photos with fullscreen zoom, video links, and live favorite counters. |
| **Iron Log** | `/(tabs)/iron-log` | Local-first workout logger (`PPL`, `Bro Split`, `Upper/Lower`), custom exercise builder, set weight/rep controls, automatic PR detection, and integrated Rest Timer. |
| **Leaderboard** | `/(tabs)/leaderboard` | Live consistency rankings (`🔥 days`), Top 3 Podium, and clickable Monthly Championship Prize modal. |
| **Coaches** | `/(tabs)/coaches` | Certified Pro Max Gym personal trainers directory with specialties, session pricing, and 1-tap WhatsApp booking. |
| **Pro Max Shop** | `/(tabs)/shop` | 2-column supplement & lifting gear catalog with TND pricing, uncropped showcase cards, and zoomable product specification modal. |
| **Admin Portal** | `/admin/*` | Password-gated desktop & tablet command center for approving members, setting `dd/mm` expiry dates, monitoring full athlete telemetry (`Phase`, `Body Weight`, `Passkey`, `PRs`, `Floor Status`), and managing Feed, Rewards, Coaches, and Shop inventory. |

---

## 🗂️ Repository Folder Structure (Production Core)

```text
ProMax-GYM/
├── app/                           # Expo Router file-based navigation
│   ├── _layout.tsx                # Root Stack + AppProviders + AthletePassModal
│   ├── (auth)/                    # login.tsx, signup.tsx, pending-approval.tsx
│   ├── (tabs)/                    # index.tsx (Hub), feed, iron-log, leaderboard, coaches, shop
│   └── admin/                     # index.tsx (Overview), feed, leaderboard, coaches, shop
├── src/
│   ├── components/
│   │   ├── brand/ProMaxLogo.tsx   # Custom SVG Medenine HQ emblem
│   │   ├── layout/                # AppHeader.tsx, Screen.tsx
│   │   └── ui/                    # AdaptiveFeedImage, MemberAvatar, AppModal, Button, Input, Card
│   ├── features/
│   │   ├── admin/                 # AdminLayoutShell, AdminOverview, AdminFeed, AdminReward, AdminCoaches, AdminShop
│   │   ├── auth/                  # LoginScreen, SignupScreen, PendingAthleteSetupScreen, DumbbellRackCard
│   │   ├── hub/ClubHubScreen.tsx  # Main Member Dashboard & Live Floor Crowd Meter
│   │   ├── feed/FeedScreen.tsx    # Official Club Broadcasts
│   │   ├── iron-log/              # Local-first Workout Tracker & PR Engine
│   │   ├── leaderboard/           # Consistency Leaderboard & Prize Modal
│   │   ├── coaches/               # Personal Trainers & WhatsApp Booking
│   │   ├── shop/                  # Supplement Bar & Gear Catalog
│   │   └── profile/               # AthletePassModal (Full Digital Pass & Live PR Editor)
│   ├── providers/AppProviders.tsx # Auth session hydration & Global Supabase Realtime listener
│   ├── services/supabase/         # client.ts, authService.ts, clubSyncService.ts, adminService.ts, storageService.ts
│   ├── store/useGymStore.ts       # Persisted Zustand state store
│   ├── theme/tokens.js            # Crimson (#E11D24) & Obsidian (#0A0A0C) design tokens
│   └── types/database.ts          # Strict TypeScript interfaces for all Supabase tables & RPCs
└── supabase/migrations/           # 001 to 006 PostgreSQL schema, RLS policies & RPC functions
```

---

## 👨‍💻 Author

**Wajdi** — Full-Stack & Mobile Software Engineer  
- GitHub: [@wajdi0mk](https://github.com/wajdi0mk)
