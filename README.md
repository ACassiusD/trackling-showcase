# Trackling

A daily progress companion for iPhone. Track habits, calories and weight, then see your consistency reflected in an animated pet. The dashboard brings daily check-ins and longer-term progress together without requiring a food database or an account.

**[App Store](https://apps.apple.com/ca/app/trackling/id6820161352) · [How it's built](ARCHITECTURE.md) · [Privacy](https://www.spoonfedbytes.com/on-track-privacy-policy/)**

<p>
  <img src="assets/dashboard.png" alt="Trackling daily dashboard" width="280">
  <img src="assets/app-store.jpg" alt="Trackling companion and consistency summary" width="280">
</p>

## Features

- **Daily tracking:** record calorie totals, weight, workouts, creatine and scheduled routines. Confirm when your food log is complete and correct earlier entries.
- **Progress you can follow:** a two-week habit calendar, weight trend charts and goal milestones show changes over time.
- **An animated companion:** pet moods and reactions make daily check-ins more engaging, with selectable themes and reduced-motion support.
- **Progress photos:** keep a device-local timeline and compare photos side by side, with controls for alignment, export and deletion.
- **iPhone integration:** connect selected Apple Health data, check progress through widgets, use shortcuts and set reminders.
- **Optional accounts:** use local tracking without signing in, or add an account for cloud backup and restore.

## Technical overview

| Part | Built with / purpose |
| --- | --- |
| App and navigation | React Native, Expo and Expo Router |
| Tracking logic | TypeScript modules for schedules, calorie entries, trends, goals and pet progress |
| Device storage | AsyncStorage for tracking records; local files for progress photos |
| Accounts and backup | Supabase authentication and backup snapshots |
| iPhone features | Native adapters and dedicated providers for Health imports, widgets, shortcuts and reminders |
| Verification | TypeScript checks, linting and Node-based domain tests |

## Engineering decisions

**Save before displaying success.** Tracking changes pass through a shared save queue. The app persists the new state before updating the interface, so a failed write does not appear as a successful check-in.

**Keep calculations outside screens.** Habit schedules, calorie corrections and weight trends live in TypeScript modules that can be exercised without rendering the app.

**Separate device data from cloud backup.** Everyday tracking stays local. Cloud features handle account ownership, validated backup snapshots and restore; photo files stay on the device.

## Further reading

- [Architecture](ARCHITECTURE.md) — the main components and the path from a check-in to a saved record.
- [Engineering notes](ENGINEERING.md) — save ordering, tracking semantics, backup boundaries and testing.

---

Available on the App Store. This repository showcases the product and technical design; application source remains private. Screenshots: creator-supplied dashboard and official store companion image.
