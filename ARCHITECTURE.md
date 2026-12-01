# Trackling architecture

This is a conceptual summary of the implementation described in the private project documentation. It omits deployment identifiers and operational configuration.

```mermaid
flowchart TD
    UI[React Native screens and Expo Router] --> Domain[Tracking rules and progress calculations]
    Domain --> Local[Local records and revision history]
    UI --> Photos[Device-local photo copies]
    Local --> Backup[Optional authenticated backup snapshots]
    Backup --> Restore[Preview and confirmed restore]
    Restore --> Local
    Apple[Apple native adapters] --> Review[Reviewed imports and durable action receipts]
    Review --> Domain
    Local --> Projection[Read-only progress projections]
    Projection --> Widgets[Widgets and Live Activity]
```

## Responsibilities

| Layer | Responsibility |
| --- | --- |
| Screens | Daily check-ins, progress, photos, goals and settings |
| Domain logic | Calendar dates, completeness, corrections, trends and consistency |
| Local persistence | Personal records, durable receipt handling and isolated demo profiles |
| Photos | Explicit local copy, comparison, export and app-copy deletion |
| Optional cloud | Authentication, personal-stat backup snapshots and confirmed restore |
| Native adapters | Health preview/import, shortcuts, reminders and progress projections |

## Decisions that matter

- **Unknown is a real state.** Missing data is preserved as missing; imported calories do not automatically confirm a complete food log.
- **Corrections are traceable.** Revising a confirmed daily total reopens its completeness check and preserves correction history.
- **Dates need domain rules.** Calendar boundaries, time zones and overnight reminders affect which day receives an action.
- **One authority for tracking.** Native shortcuts enqueue durable receipts; native code does not directly edit the app's tracking state. Saved receipt identifiers support duplicate suppression.
- **Projections stay limited.** Widgets show saved progress and link back to the app. Their refresh timing is controlled by iOS.
- **Recovery is deliberate.** Backup restore is previewed and confirmed. Photo storage remains device-local.

## Validation boundary

The app has a verified public App Store listing. The engineering validation notes below describe the reviewed source documentation, not a current audit of the distributed release.

The project documents type checking, linting, domain/contract tests, JavaScript exports and native project generation. Native generation is not proof of Swift compilation or hardware behavior. The reviewed notes identified device verification work for Apple permissions, delivery timing, widgets, shortcuts, photos and account recovery; its current completion status was not independently audited. No reliability, security certification or performance benchmark is asserted by this summary.
