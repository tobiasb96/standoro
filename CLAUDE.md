# CLAUDE.md — Standoro

This file documents the codebase structure, development conventions, and workflows for AI assistants working on Standoro.

---

## Project Overview

**Standoro** is a macOS menu bar application written entirely in Swift/SwiftUI. It helps users maintain good posture and productivity through:

- AirPods-based posture monitoring (CoreMotion)
- Sit/stand interval reminders (Scheduler)
- Pomodoro-style focus sessions
- Calendar integration (notification muting during meetings)
- Gamified activity challenges
- Persistent activity statistics (SwiftData)

The app has **no external dependencies** — it relies exclusively on Apple system frameworks.

---

## Technology Stack

| Layer | Technology |
|---|---|
| UI | SwiftUI |
| Persistence | SwiftData |
| Reactivity | Combine |
| Motion | CoreMotion |
| Calendar | EventKit |
| Notifications | UserNotifications |
| Language | Swift 5.0 |
| Minimum macOS | 15.0 (Sequoia) |
| Xcode | 26.0 |

---

## Repository Structure

```
standoro/
├── CLAUDE.md                        # This file
├── README.md                        # User-facing documentation
├── Standoro.xcodeproj/              # Xcode project (do not edit manually)
└── Standoro/                        # All application source code
    ├── StandoroApp.swift            # App entry point, ModelContainer setup
    ├── MenuBarView.swift            # Menu bar popover content
    ├── MenuBarLabelView.swift       # Menu bar icon/label
    ├── SidebarView.swift            # Settings sidebar navigation
    ├── Standoro.entitlements        # Sandbox entitlements
    ├── Assets.xcassets/             # App icons and color assets
    │
    ├── Focus/                       # Pomodoro timer & scheduling
    │   └── Scheduler.swift
    │
    ├── Move/                        # Activity challenges
    │   ├── ChallengeModels.swift
    │   └── PopupChallengeCard.swift
    │
    ├── Posture/                     # Motion detection & posture analysis
    │   ├── MotionService.swift      # Main orchestrator
    │   ├── Motion/
    │   │   ├── MotionData.swift     # Unified motion data model
    │   │   └── MotionProvider.swift # Protocol + AirPods implementation
    │   ├── Analyzers/
    │   │   ├── BaseAnalyzer.swift
    │   │   ├── PostureAnalyzer.swift
    │   │   └── StandupDetector.swift
    │   └── Notifications/
    │       └── NotificationService.swift
    │
    ├── Settings/                    # User preferences & configuration UI
    │   ├── SettingsModels.swift     # UserPrefs SwiftData model
    │   ├── PermissionManager.swift
    │   ├── CalendarManager.swift    # CalendarService implementation
    │   ├── AudioService.swift
    │   ├── Components/              # Reusable SwiftUI components
    │   └── Views/                   # Settings screen views
    │
    └── Stats/                       # Activity tracking & analytics
        ├── ActivityRecord.swift     # SwiftData model for activity
        └── StatsService.swift       # Aggregation and persistence logic
```

---

## Architecture

### Pattern: MVVM + Combine + SwiftData

All core services are `@MainActor`-isolated `ObservableObject` classes. They publish state via `@Published` properties consumed by SwiftUI views. Persistent data goes through SwiftData's `ModelContainer`/`ModelContext`.

### Service Layer

| Service | File | Responsibility |
|---|---|---|
| `MotionService` | `Posture/MotionService.swift` | Orchestrates motion detection, posture analysis, standup detection |
| `Scheduler` | `Focus/Scheduler.swift` | Manages sit/stand cycles, Pomodoro sessions, posture nudges |
| `CalendarService` | `Settings/CalendarManager.swift` | EventKit integration, meeting detection, notification muting |
| `StatsService` | `Stats/StatsService.swift` | Persists `ActivityRecord` entries, computes aggregated stats |
| `NotificationService` | `Posture/Notifications/NotificationService.swift` | Sends all local notifications, implements exponential backoff |
| `PermissionManager` | `Settings/PermissionManager.swift` | Centralises permission requests and status observation |
| `AudioService` | `Settings/AudioService.swift` | Audio feedback for challenges |

### Motion Data Pipeline

```
AirPodsMotionProvider (CMDeviceMotion)
  → MotionData (Euler angles: pitch, roll, yaw)
    → PostureAnalyzer  → posture quality (good/poor/unknown/calibrating)
    → StandupDetector  → isStanding Bool
      → NotificationService (alert if poor posture sustained)
      → StatsService (record session activity)
```

### Data Models (SwiftData)

**`UserPrefs`** — Single persistent instance storing all user settings:
- Timing: `maxSitMinutes`, `maxStandMinutes`
- Posture: `postureMonitoringEnabled`, `postureNudgesEnabled`, `poorPostureThresholdSeconds`, `postureSensitivityDegrees`, `calibratedPitch`, `calibratedRoll`, `isCalibrated`
- Pomodoro: `pomodoroModeEnabled`, `focusIntervalMinutes`, `shortBreakMinutes`, `longBreakMinutes`, `intervalsBeforeLongBreak`
- Session state: `currentPhase`, `currentSessionType`, `isRunning`, `isPaused`, `nextFireTime`, `remainingTimeWhenPaused`, `phaseStartTime`, `completedFocusSessions`
- Features: `moveChallengesEnabled`, `challengeAudioFeedbackEnabled`, `calendarFilter`, `autoStartEnabled`, `showMenuBarCountdown`

**`ActivityRecord`** — One record per completed session:
- `id: UUID`, `sessionId: UUID`, `timestamp: Date`
- `kind: String` — `"focus"`, `"shortBreak"`, `"longBreak"`
- `secondsElapsed: Double`
- `postureGoal: String` — `"sit"`, `"stand"`, `"ignored"`
- `postureReminders: Int`, `skipped: Bool`, `challengeCompleted: Bool`

---

## Code Conventions

### Thread Safety
- All services and ViewModels are annotated `@MainActor`.
- Never dispatch UI updates from background queues; use `await MainActor.run { }` if needed in async contexts.

### Combine Usage
- Use `@Published` for observable state.
- Use `PassthroughSubject` for one-shot events (e.g., triggering a challenge popup).
- Prefer `sink` with `AnyCancellable` stored in a `Set<AnyCancellable>`.

### SwiftData
- `ModelContainer` is created once in `StandoroApp` and injected via `.modelContainer()`.
- Services receive `ModelContext` through initializers — never create ad-hoc contexts.
- Fetch with `#Predicate` macros where filtering is needed.

### SwiftUI
- Use `@Environment(\.modelContext)` inside views for direct SwiftData access only when the service layer is insufficient.
- Prefer small, focused views over monolithic bodies.
- Extract reusable components into `Settings/Components/`.

### Naming
- Services end in `Service` (e.g., `NotificationService`, `CalendarService`).
- SwiftData models are plain nouns (`UserPrefs`, `ActivityRecord`).
- Analyzers end in `Analyzer` or `Detector`.
- Protocol conformances for motion providers live in `MotionProvider.swift`.

### Error Handling
- Use optional values with sensible defaults rather than throwing errors in UI paths.
- Log errors to `Console.app` with the subsystem `com.standoro` for visibility.
- Sandbox-related failures (calendar, motion) should gracefully degrade — never crash.

---

## Build & Development

### Requirements
- macOS 15.0 (Sequoia) — required for AirPods CoreMotion API
- Xcode 26.0+

### Building

```bash
# Open in Xcode
open Standoro.xcodeproj

# Command-line build
xcodebuild -scheme Standoro -destination 'platform=macOS' build

# Command-line run (after build)
xcodebuild -scheme Standoro -destination 'platform=macOS' build run
```

Use `Cmd+R` in Xcode for the fastest iteration cycle.

### No Test Targets

There are currently no XCTest or Swift Testing targets in the project. When adding tests, create a new `StandoroTests` target in Xcode and add it to the scheme.

### No CI/CD

No automated pipeline exists. All builds and distributions are done manually via Xcode → Product → Archive.

---

## Permissions & Entitlements

The app runs sandboxed. Required entitlements (defined in `Standoro.entitlements`):

| Entitlement | Purpose |
|---|---|
| `com.apple.security.app-sandbox` | Sandbox enabled |
| `com.apple.security.network.client` | Reserved for future network features |
| `com.apple.security.device.motion` | AirPods CoreMotion access |
| `com.apple.security.personal-information.calendars` | EventKit calendar access |
| `com.apple.security.automation.apple-events` | Calendar automation |
| `com.apple.security.files.user-selected.read-only` | User-selected file access |

**Never remove sandbox entitlements.** Adding new system capabilities requires adding the corresponding entitlement key.

---

## Key Design Decisions

1. **No external dependencies.** The project intentionally uses only Apple frameworks to minimise supply chain risk and simplify distribution.

2. **Single `UserPrefs` instance.** All settings live in one SwiftData model instance (fetched with `#Predicate { _ in true }`). This avoids synchronisation complexity.

3. **Exponential backoff in notifications.** `NotificationService` doubles the delay between repeated posture alerts (1s → 2s → 4s → … capped at 300s) to avoid alert fatigue.

4. **Quaternion → Euler conversion.** Raw `CMDeviceMotion` uses quaternions; `PostureAnalyzer` converts to pitch/roll/yaw for human-readable thresholds and calibration.

5. **Calendar muting.** The `Scheduler` checks `CalendarService.isInMeeting` before sending notifications, with a 15-minute event cache to avoid repeated EventKit queries.

6. **`@MainActor` everywhere.** Rather than dispatching selectively, all business logic runs on the main actor. CoreMotion callbacks are explicitly dispatched to `DispatchQueue.main` before processing.

---

## Common Tasks for AI Assistants

### Adding a new user preference
1. Add the property to `UserPrefs` in `Settings/SettingsModels.swift`.
2. Expose it via `@Published` in whichever service consumes it.
3. Add UI controls in the appropriate view under `Settings/Views/`.

### Adding a new notification type
1. Define a notification identifier constant in `NotificationService.swift`.
2. Create a helper method following the existing pattern (build `UNMutableNotificationContent`, schedule with `UNUserNotificationCenter`).
3. Call it from the relevant service (`Scheduler`, `MotionService`, etc.).

### Adding a new statistics field
1. Add the property to `ActivityRecord` in `Stats/ActivityRecord.swift`.
2. Update `StatsService` to populate and aggregate the new field.
3. Update any Stats views to display it.

### Extending motion analysis
1. Implement the `MotionProvider` protocol for a new data source, or add a new `Analyzer` class subclassing `BaseAnalyzer`.
2. Wire it into `MotionService` following the existing `PostureAnalyzer`/`StandupDetector` pattern.

---

## Glossary

| Term | Meaning |
|---|---|
| Phase | A sit or stand interval managed by `Scheduler` |
| Session | A Pomodoro unit: focus, shortBreak, or longBreak |
| Nudge | A gentle posture reminder sent at a random interval (15–45 min) |
| Calibration | Recording the user's "good posture" baseline pitch/roll values |
| Poor posture | Deviation beyond `postureSensitivityDegrees` sustained for `poorPostureThresholdSeconds` |
| isStanding | Boolean published by `StandupDetector` based on pitch/vertical orientation |
