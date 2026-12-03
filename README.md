<!-- Banner: add docs/banner.png here -->

<h1 align="center">FORGE</h1>

<p align="center">A training and project log for one person: gym sessions with AI-generated routines, PR tracking, focus sessions and project tasks — all on device.</p>

<p align="center">
  <img alt="Expo" src="https://img.shields.io/badge/Expo-SDK-000020?logo=expo&logoColor=white" />
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-App-61DAFB?logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-Workout_AI-4285F4?logo=google&logoColor=white" />
  <img alt="Zustand" src="https://img.shields.io/badge/State-Zustand-2D3748?logoColor=white" />
</p>

## What is FORGE?

Lifting progress and side-project progress fail for the same reason: nobody wrote it down. FORGE is a single-user mobile app that keeps both logs in one place — a gym module with templates, live sessions, history and personal records, plus projects and tasks with focus sessions — and uses Gemini to draft workout routines when you do not want to plan one yourself. State lives on the device through AsyncStorage, so the app works without an account or a server.

## Screenshots

Captured from `npx expo start --web` (Expo SDK 54 via react-native-web) in a 1440×900 browser viewport. No Gemini key was needed for these screens.

| | |
|---|---|
| ![Home](docs/screenshots/01-home.png) | ![Gym](docs/screenshots/02-gym.png) |
| Home: focus and fitness cards, today's tasks, morning greeting. | The Gym tab: templates, live session, history and personal records. |
| ![Focus session](docs/screenshots/03-focus.png) | ![Pulse](docs/screenshots/04-pulse.png) |
| A focus session with 15/25/45/60-minute presets and a start control. | Pulse: weekly focus and training totals with trend charts. |

These are **fresh-install states**. FORGE keeps all state in AsyncStorage, so every counter reads zero until you log a task, workout or session; the Projects and Daily Log tabs are empty-state screens for the same reason and are not pictured.

Web support needed `react-dom`, `react-native-web` and `@expo/metro-runtime`, which the `web` script required but `package.json` did not list; they are added here so `npm run web` works from a clean clone.

## Features

### Implemented

| Area | What it does | Where |
| --- | --- | --- |
| Gym sessions | Live workout flow with per-exercise logging | `src/app/gym-workout.tsx`, `gym-session-detail.tsx` |
| Templates | Reusable workout templates | `src/app/gym-templates.tsx` |
| History & PRs | Session history and personal-record tracking | `src/app/gym-history.tsx` |
| AI routines | Gemini-drafted workout suggestions with a preview screen | `src/app/gym-ai-preview.tsx`, `@google/generative-ai` |
| Preferences | Units and training preferences | `src/app/gym-preferences.tsx` |
| Projects & tasks | Project list with task creation | `src/app/(tabs)/projects.tsx`, `add-task.tsx` |
| Focus timer | Focus sessions alongside tasks | `src/app/focus.tsx` |
| Insights | Charts over logged data (`react-native-gifted-charts`) | `src/app/(tabs)/pulse.tsx`, `log.tsx` |
| Notifications | Local notifications and per-app settings | `expo-notifications`, `notification-settings.tsx` |
| Persistence | Device-local state with Zustand + AsyncStorage | `src/store/` |

### Status / Roadmap

- **Single user, single device.** There is no backend, account system or sync; data lives in AsyncStorage and is lost with the app.
- **The AI path needs a client-side key.** `EXPO_PUBLIC_GEMINI_API_KEY` is bundled into the client, which is fine for personal use but not for a distributed build.
- The README previously described "Insights & Logs" as complete; the charts exist but are driven only by locally logged data.

## Architecture

```
FORGE/
├─ app.json                 # Expo config (name, scheme "forge", icons, splash)
├─ eas.json                 # EAS build profiles
├─ src/
│  ├─ app/                  # expo-router routes
│  │  ├─ (tabs)/            # index, gym, projects, log, pulse
│  │  ├─ gym-workout.tsx, gym-templates.tsx, gym-history.tsx,
│  │  │  gym-preferences.tsx, gym-session-detail.tsx, gym-ai-preview.tsx
│  │  ├─ focus.tsx, add-task.tsx, notification-settings.tsx
│  │  └─ _layout.tsx
│  ├─ components/ , hooks/ , constants/ , utils/
│  └─ store/                # Zustand state
└─ assets/
```

```mermaid
flowchart LR
    U[User] --> APP[Expo / React Native]
    APP --> ST[(AsyncStorage via Zustand)]
    APP -->|routine prompt| G[Gemini]
    APP --> N[Local notifications]
    APP --> C[Charts over logged sessions]
```

## Tech stack

| Layer | Choice |
| --- | --- |
| Runtime | Expo SDK with expo-router, React Native, TypeScript |
| State | Zustand + AsyncStorage |
| UI | expo-image, expo-linear-gradient, `@expo/vector-icons`, reanimated, gesture-handler |
| Charts | react-native-gifted-charts |
| AI | `@google/generative-ai` (Gemini) |
| Build | EAS (`eas.json`), Android package `com.arshvirsk.FORGE` |

## Setup

### Prerequisites

- Node.js 18+ and npm
- Expo Go on a device, or an emulator
- A Gemini API key for the AI routine screen

### Install and run

```bash
git clone https://github.com/ArshvirSk/FORGE.git
cd FORGE
npm install
npx expo start            # then press a / i / w
```

```powershell
git clone https://github.com/ArshvirSk/FORGE.git
Set-Location FORGE
npm install
npx expo start
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `EXPO_PUBLIC_GEMINI_API_KEY` | Client-side key for AI workout generation |

### Build

```bash
eas build --profile preview --platform android
```

## Status

The gym logging loop (templates → session → history → PRs), projects/tasks and focus timer are implemented and persist locally. Cloud sync, multi-device accounts and any server-side AI proxying are not.

## License

MIT — see [LICENSE](LICENSE).

---

Built by [Arshvir Singh Kalsi](https://github.com/ArshvirSk)
