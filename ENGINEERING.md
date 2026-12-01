# Trackling engineering notes

[Project overview](README.md) · [Architecture](ARCHITECTURE.md)

These notes explain a few implementation decisions behind daily tracking. They describe the reviewed source, which can differ from the currently distributed release.

## Saving a check-in

The shared React context owns tracking state and exposes a commit operation. Each commit receives the latest state, applies a change and persists the result.

Writes run through a promise queue. If someone saves a weight entry and immediately checks off a workout, the second operation uses the result of the first instead of both starting from an older copy.

The sequence is:

1. Wait for earlier saves.
2. Calculate the next tracking state and reconcile pet rewards.
3. Serialize the state to AsyncStorage.
4. Publish the saved state to React.

If storage fails, the app reports the error and leaves the displayed state unchanged. The queue catches failures so later saves can still run. During startup, a failed load blocks writes rather than replacing unreadable records with an empty profile.

**Tradeoff:** saving a JSON state snapshot keeps the persistence model straightforward, but it is not a relational database or a transaction spanning local storage and the cloud.

## Calories and completeness are different facts

A daily calorie total answers “how much has been recorded?” A food-log confirmation answers “is the day complete?”

For example, recording a total without marking the log complete leaves the completeness check unanswered. The calorie entry function validates whole, non-negative totals, then applies the total and completion decision separately.

This distinction also matters when correcting an earlier day or importing data: a numerical total alone cannot establish that all food has been logged.

## Trends need enough observations

Progress functions calculate a seven-day weight trend and track how many days contain measurements. Milestone calculations use a minimum coverage rule before qualifying a trend-based result.

That separates a single reading from a supported trend. Progress summaries also count known and unknown habit answers, rather than silently converting every missing answer into a failure.

Calendar and schedule rules live in domain modules so screens can use the same definitions.

## Accounts and recovery

The cloud layer is separate from local tracking. It authenticates the account, validates backup payloads and checks account ownership when fetching or saving snapshots.

Account changes deserve special handling because the device may already hold someone else's local profile. The cloud provider detects ownership conflicts and includes a local recovery step in its profile replacement flow.

Backups are recovery snapshots, not a shared live database. Photo files are handled separately on the device.

## Testing approach

The project separates TypeScript domain functions from React screens. Its test command uses Node's test runner, alongside type checking and Expo lint.

Useful checks include date boundaries, calorie corrections, progress coverage, backup validation and native action contracts. These checks exercise rules and data handling; device permissions, native UI and notification delivery require runtime testing.

## Where the design could grow

A larger history or more complex queries could justify a database-backed local store. Continuous multi-device editing would require a conflict-resolution model beyond backup and restore. Both changes would affect the persistence design rather than simply adding another screen.
