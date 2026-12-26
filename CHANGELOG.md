# Changelog

All notable changes to Tiny Day are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and releases use
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Updated the Expo 57 patch set and build dependencies for compatibility and security fixes.

- Free time on Today and the timeline now opens up when you complete a task, and it no longer reports a free slot that runs past bedtime.

### Documentation

- Updated README, architecture, Play Store preparation, and security-support
  documentation for the released v1.1.0 navigation, task flows, APK, and
  supported version.

## [1.1.0] - 2026-07-22

- Replaced the one-tap “move to tomorrow” task action with an explicit rescheduling sheet that requires a valid date and future time.
- Completed tasks whose scheduled slot has passed now explain that they must be rescheduled before becoming active again, instead of offering a misleading “Mark not done” action.
- Replaced the font-dependent time-picker close glyph with a centered, touch-friendly vector close button.
- Embedded the complete daily timeline—including finished tasks—directly on Today, replacing the separate timeline, reminder, and evening check-in shortcut row.
- Added an in-place task editor to task details so active tasks can be renamed and their schedule, duration, priority, reminder, flexibility, and notes can be updated without breaking focus state.
- Simplified Today to the room overview and timeline, moved compact Now/Next actions into Room, placed progress/replan after the timeline, and reordered navigation to Today, Room, Plan, Profile.

### Added

- Explicit calendar-date and time pickers in New Task, allowing tasks to be
  scheduled on any day while retaining natural-language suggestions.
- Reminder and flexibility controls remain directly visible in New Task for
  quicker review and fewer taps.
- Custom reminder lead times in New Task.
- Expandable Week days in Plan with full task controls, including restoring a
  task accidentally marked complete.
- Reversible demo tasks, routines, and day history from Profile for testing all
  major flows without changing personal data.
- Optional, read-only device calendar connection with permission handling,
  seven-day event import, duplicate protection, manual resync, and disconnect.
- Community documentation and GitHub contribution templates.
- GitHub Actions validation for TypeScript and Expo project health on pushes
  and pull requests.
- Play Store listing copy, privacy disclosures, graphic assets, and production
  release preparation.

### Changed

- Android release builds now exclude emulator-only x86 binaries and enable R8
  code minification plus unused-resource shrinking to reduce APK size while
  targeting the ARM64 architecture used by current test devices.
- Today, Plan, and Room now explain their roles and how today’s completion
  progress connects them.
- Today’s task time picker lists only future 15-minute slots; elapsed times are
  neither shown nor saved.
- Font loading now references only the five faces actually used by the UI.

### Fixed

- Onboarding day-shape setup now provides a one-tap reset to default times.
- Replaced the unclear static “open” Week cards with explicit View/Hide day
  controls and useful empty-day guidance.
- Replaced font-based Week arrows with consistently centered vector chevrons.
- Bottom sheets now scroll when their content and keyboard cannot fit on a
  short phone display.
- New Task no longer permits selecting or saving dates earlier than today.
- Focus mode now gives the Complete action a full-width row so its label does
  not wrap on narrow Android screens or with larger text.
- Quick Add now defaults to tomorrow when opened from the Plan tab instead of
  incorrectly adding an unspecified task to today.
- The Quick Add sheet now resizes and stays above the Android keyboard on
  shorter phone displays.

## [1.0.0] - 2026-07-19

### Added

- Offline-first Expo application with local Zustand and AsyncStorage data.
- Guided onboarding for name, day shape, planning style, notifications,
  calendar preference, and room theme.
- Natural-language task capture, review, prioritization, duration estimates,
  and gentle timeline generation.
- Today dashboard with Now, Next, and Important views plus expanded timeline.
- Focus timer with pause, extend, and completion controls.
- “My day went wrong” repair flow that protects must-do and fixed tasks while
  moving or shortening flexible work.
- Evening reflection with mood, gentle statistics, and explicit leftover-task
  choices instead of automatic carry-over.
- Tomorrow, Week, Backlog, and Routine planning views.
- Layered illustrated Room that responds to time of day, weather, and progress.
- Local priority-based notifications, quiet hours, privacy-safe lock-screen
  text, notification center, and settings.
- Light, dark, reduced-motion, and high-contrast preferences.
- Responsive tablet navigation and layouts.
- Expo EAS preview APK workflow and experimental local standalone build script.
- Complete 65-screen visual design reference under `docs/screens/`.

### Changed

- Replaced placeholder branding with the Tiny Day sage, amber, and paper mark
  across the launcher icon, adaptive icon, splash, favicon, and app UI.
- Removed the logo's background tile on the welcome screen and adjusted sizing
  to prevent clipping.
- Added setup progress, step count, and back navigation to onboarding.
- Replaced font-glyph tab icons with consistent drawn icons.
- Updated date formatting to match the product design.
- Removed all haptic feedback to preserve the app's quiet interaction model.
- Hardened font and splash startup behavior and deferred notification syncing
  away from the first frame.

### Fixed

- Corrected the EAS dependency/lockfile state so cloud Android builds succeed.
- Replaced the white Android launch screen with theme-aware branding.
- Prevented font-loading errors from blocking the app indefinitely.
- Verified the EAS APK on two physical Android devices over wireless debugging.

[Unreleased]: https://github.com/royalpinto007/Tiny-Day/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/royalpinto007/Tiny-Day/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/royalpinto007/Tiny-Day/releases/tag/v1.0.0
