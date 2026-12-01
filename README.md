# Trackling

### Daily accountability, with a companion that reflects consistency.

Trackling is an iPhone-first habit and progress app built with React Native, Expo and TypeScript. It brings daily check-ins, weight trends, calorie totals and private progress photos into one place, with an animated companion that responds to recent consistency.

This repository is a public portfolio showcase. Application source code remains private.

## Product experience

- **Daily accountability:** record workouts, creatine, food logging, weight and calorie-target completion.
- **Meaningful progress:** view weight trends, measured-day coverage and consistency over time. Missing observations remain unknown rather than becoming false successes or failures.
- **A motivating companion:** animated reactions, recent-consistency moods, selectable themes and reduced-motion support.
- **Private progress photos:** local copies, timeline review and side-by-side comparisons, with explicit export and deletion controls.
- **User-controlled reminders:** weekday/weekend preferences, snooze and intentional handling of overnight check-ins.
- **Optional account backup:** preview a recovery snapshot before restoring it; local tracking does not require an account.

## Engineering highlights

**Honest data semantics.** A calorie total does not prove a complete food log. Imported values, manual confirmation and later corrections have distinct meanings, with revision history retained.

**Local ownership and recovery.** Daily tracking works locally. Optional backups are snapshots with previewed restore and conflict handling. Demo profiles are isolated from personal records.

**Native integration boundaries.** Apple integrations use explicit availability checks and native adapters. Shortcut receipts are designed to avoid applying the same action twice after retries or interrupted acknowledgement.

## Technology

React Native · Expo · Expo Router · TypeScript · local persistence · optional Supabase authentication and backup · native Apple integrations

See [Architecture](ARCHITECTURE.md) for the system overview and key tradeoffs.

## Status and limitations

Reviewed December 1, 2026. The source README identifies this as an implemented application awaiting native/device validation, **not a device-tested release**. No GitHub releases were present when checked. Public App Store availability has not been verified, so no download link is provided.

- HealthKit read/import, widgets, Siri shortcuts, Live Activities and one-off AlarmKit alerts have implementation source, but require native compilation, provisioning and physical-device verification before being described as production-ready.
- Health reads are reviewed snapshots, not automatic background synchronization.
- Account backup excludes photos and is not continuous multi-device sync.
- Local records and photo copies are app-private but are not separately encrypted.
- Optional AI review is disabled pending server configuration; this showcase does not claim active AI coaching.
- Source documentation records JavaScript checks and domain tests. Those historical results were not rerun for this showcase and do not establish native runtime behavior.

## Screenshots

No verified production demo screenshots were identified in the reviewed source tree. Design references are illustrative, so they are not presented here as application captures.

## About this repository

This showcase contains a curated product description and a high-level architecture summary. It includes no application source, user records, deployment configuration or private repository links.
