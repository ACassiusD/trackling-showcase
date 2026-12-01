# Trackling

A daily progress companion for iPhone. Track habits, calories and weight, then see your consistency reflected in an animated pet.

**[App Store](https://apps.apple.com/ca/app/trackling/id6820161352) · [How it's built](ARCHITECTURE.md) · [Privacy](https://www.spoonfedbytes.com/on-track-privacy-policy/)**

<p>
  <img src="assets/dashboard.png" alt="Trackling daily dashboard" width="280">
  <img src="assets/app-store.jpg" alt="Trackling companion and consistency summary" width="280">
</p>

## The app in 30 seconds

- **Log your day:** calories, weight, workouts and daily routines.
- **See your progress:** weight trends, habit history and milestones.
- **Build consistency:** an animated companion responds to your habits.
- **Stay in control:** track locally without an account, with optional cloud backup.

## Technical overview

| Part | Built with / purpose |
| --- | --- |
| App and navigation | React Native, Expo and Expo Router |
| Tracking logic | TypeScript functions for habits, dates, trends and pet progress |
| Device storage | AsyncStorage for tracking records; local files for progress photos |
| Accounts and backup | Supabase authentication and backup snapshots |
| iPhone features | Health imports, widgets, shortcuts and reminders |

**Engineering focus:** reliable local saves, clear tracking rules, and a shared state that keeps the dashboard and progress views consistent.

[Read the short architecture overview →](ARCHITECTURE.md)

---

Available on the App Store. This repository showcases the product and technical design; application source remains private. Screenshots: creator-supplied dashboard and official store companion image.
