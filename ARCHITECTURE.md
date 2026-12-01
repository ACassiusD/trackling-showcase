# How Trackling is built

[Project overview](README.md) · [Engineering notes](ENGINEERING.md)

Trackling is a React Native app built with Expo and TypeScript. Tracking records are saved on the device. Supabase adds accounts and backup; iPhone integrations connect the app to system features.

## The main parts

```mermaid
flowchart TD
    Screens["Screens: Today, Photos, Settings"] --> State["Shared app state"]
    Rules["TypeScript tracking rules"] --> State
    State --> Disk["AsyncStorage: saved tracking records"]
    State --> Views["Charts, daily tasks and companion"]
    State --> Cloud["Optional Supabase backup"]
    Native["iPhone integrations"] --> State
```

| Part | What it does |
| --- | --- |
| **Screens** | Expo Router handles navigation. Reusable React Native components display the dashboard, charts, pet and forms. |
| **Tracking rules** | TypeScript functions calculate scheduled habits, daily progress, weight trends and pet state. |
| **Shared state** | A React context gives screens the same records, current date and save operations. |
| **Local storage** | AsyncStorage persists tracking state as JSON. Progress photos are handled separately as local files. |
| **Cloud features** | A separate context handles sign-in, backup lists, snapshot validation and restore. |
| **iPhone features** | Native adapters and dedicated providers connect Health imports, widgets, shortcuts and reminders to the app. |

## What happens when you save a check-in?

1. The screen submits a change to the shared app state.
2. The change joins a save queue so overlapping updates run in order.
3. Tracking and pet rules produce the next state.
4. The app writes that state to AsyncStorage.
5. After the write succeeds, React updates the dashboard, charts and companion. A failed save reports an error instead of applying the change.

## Why this structure?

- **One set of records:** screens read shared state, so each view does not maintain its own version of progress.
- **Logic outside screens:** calculations can be tested without rendering the UI.
- **Local tracking:** basic check-ins do not need a network connection or account.
- **Separate integrations:** cloud and native behavior have their own providers rather than being embedded in every screen.

## Backup is separate from everyday saving

Everyday edits save locally. Cloud backup stores validated snapshots under the signed-in account; restore passes through the app's restore flow. Progress photo files remain on the device.

*Based on the current private source structure and save implementation reviewed December 1, 2026. This overview describes the code organization, rather than certifying every feature in the distributed build.*
