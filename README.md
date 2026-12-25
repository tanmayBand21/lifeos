# LifeOS

LifeOS is an offline-first personal productivity app for Android and iOS. The idea is to bring the parts of a daily routine that are easy to scatter across different apps into one calm place: tasks, habits, focus sessions, and a useful view of the day.

The project is being built with Flutter and Dart. It is an independent learning and portfolio project.

## Where the project stands

This repository is at an early stage. The Flutter project scaffold and the first theme files are in place, but the main LifeOS screens and workflows are still being built. The feature list below describes the direction of the project, not a claim that every feature is already available.

## Product direction

- **Today:** a simple overview of the day and the next useful action.
- **Tasks:** capture tasks, organise them, and track completion.
- **Habits:** build routines and review consistency.
- **Focus:** run focused work sessions from the Home screen.
- **Insights:** see lightweight patterns across tasks, habits, and focus time.
- **Profile:** adjust app preferences.

The planned bottom navigation is Home, Tasks, Habits, Insights, and Profile. Focus is opened from Home rather than taking up a permanent navigation slot.

## Technical direction

- Flutter and Dart
- Local-first storage; no account or backend requirement
- Feature-oriented folders with shared theme and reusable UI
- Android and iOS support

The app is intended to work without signing in or relying on a network connection. Any sample content used during development will be local demo data.

## Run locally

You will need the Flutter SDK and a working Android or iOS development setup.

```bash
flutter pub get
flutter run
```

For iOS builds, use macOS with Xcode installed. Android builds require Android Studio and the Android SDK.

## Next steps

1. Establish the app shell, navigation, and shared design system.
2. Build the Today screen and task workflows.
3. Add habits and focus sessions.
4. Add local persistence and useful insights.
5. Add tests for the core state and user flows.

## Project boundaries

LifeOS is a personal productivity tool, not a team or project-management service. The current repository is not connected to a backend, analytics service, or external account system. Features will be marked as implemented in this README as they are completed.
