# Trackling

### A friendly companion for consistent daily routines.

**[Download on the App Store](https://apps.apple.com/ca/app/trackling/id6820161352) · [Developer website](https://www.spoonfedbytes.com/) · [Technical architecture](ARCHITECTURE.md) · [Privacy policy](https://www.spoonfedbytes.com/on-track-privacy-policy/)**

An iPhone habit and progress app that combines daily check-ins, weight trends, calorie logging and an animated companion. Local tracking works without an account; cloud backup and sharing are optional.

React Native · Expo · TypeScript · Expo Router · Apple native integrations

## At a glance

| | |
| --- | --- |
| Product | Daily accountability and personal progress |
| Platform | iPhone · publicly listed on the App Store |
| Core engineering | Local persistence, correction history, calendar rules, backup/restore and native adapters |
| Explore | [Architecture and tradeoffs](ARCHITECTURE.md) |

## See the app

<a href="https://apps.apple.com/ca/app/trackling/id6820161352"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/d3/71/eb/d371eb01-c89b-a101-8ccf-dc1401f70d28/2_appstore.png/300x667bb.webp" alt="Trackling companion and consistency overview — official App Store screenshot" width="280"></a>

*Official App Store screenshot, linked from Apple's public listing. Tap the image to see the full store gallery. Store artwork may change independently of this repository.*

## What you can do

- **Check in:** log daily routines, calorie totals and weight.
- **See progress:** follow trends, consistency and milestones.
- **Stay motivated:** a companion responds to recent habits without treating missing data as failure.
- **Keep control:** optional accounts and backups; progress photos remain on the device.

## Engineering at a glance

| Area | Design focus |
| --- | --- |
| Data integrity | Missing observations remain unknown; calorie totals and food-log completeness have separate meanings. Corrections retain revision history. |
| Local ownership | Tracking state is local, with isolated demo profiles and optional snapshot-based recovery. |
| Native boundaries | Reviewed Health imports and durable shortcut receipts feed application rules; widgets use progress projections. |
| Time and reliability | Calendar boundaries, overnight actions, retries and duplicate receipt handling are explicit domain concerns. |

**[Explore the architecture →](ARCHITECTURE.md)** — system diagram, component responsibilities, data flow, tradeoffs and validation boundaries.

## Availability and scope

Trackling is publicly available on the App Store. Earlier private engineering notes describe pending native/device checks; those notes are historical and do not establish the validation status of the currently distributed build. This showcase has not independently tested that build.

Photos remain device-local and are excluded from cloud backups. Backup snapshots should not be confused with continuous multi-device sync. Optional AI review availability is not verified. Native features depend on device, OS version and permissions.

The App Store listing links to the developer's privacy page on Spoonfed Bytes. A separate Trackling marketing website is not listed; the developer website link above is labeled accordingly.

Public listing and links reviewed December 1, 2026. Availability can vary by region.

## About this showcase

This is a public portfolio overview of a private-source application. It contains curated documentation and public store imagery, without application source code, user records, credentials, deployment identifiers or private repository links.
