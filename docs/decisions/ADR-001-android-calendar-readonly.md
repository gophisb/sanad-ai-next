# ADR-001 — Read-only Android Calendar integration

**Status:** Accepted as the implementation candidate; not installed or implemented yet.  
**Date:** 2026-12-21  
**Applies to:** SANAD AI NEXT, Android Calendar bridge only  
**Branch:** `feature/android-calendar-readonly`

## Context

SANAD NEXT currently has architecture documents but no application scaffold, `package.json`, Capacitor configuration, or Android project. The calendar bridge must therefore remain independent of an assumed frontend framework or server topology until those are deliberately selected.

The approved first step is limited to reading appointments from the Android Calendar Provider. It does not authorize calendar writes, reminders/alarms, microphone access, database persistence, network transmission, APK release, or changes to `main`.

## Decision

Use `@capgo/capacitor-calendar` as the preferred integration candidate, behind a SANAD-owned read-only adapter. Do not expose the plugin object directly to application features.

Verified from the plugin repository at decision time:

- Current repository package version: `9.1.1`.
- Peer dependency: `@capacitor/core ^9.0.0`.
- License: MPL-2.0.
- Android implementation uses Android `CalendarContract`.
- The plugin's own `android/src/main/AndroidManifest.xml` declares no calendar permissions.
- The API includes `requestReadOnlyCalendarAccess()` and `listEventsInRange()`; it also contains write-capable methods, which SANAD must not expose or call.

Capacitor 9 is generally available. Its documented minimums include Node.js 24 and Android API 26. The user's previously reported Node.js 26 and Android 10 (API 29) meet those version floors, but this does **not** prove that a compatible Android SDK/Gradle build environment is installed or that the app builds on the user's phone.

## Required integration boundary

1. Declare only `android.permission.READ_CALENDAR` in the host Android app manifest.
2. Do not declare or request `WRITE_CALENDAR`.
3. Expose only a narrow `CalendarReader` interface to SANAD:
   - inspect current read-permission state;
   - request read-only permission after explicit user opt-in;
   - list events inside a bounded time window with a conservative result limit.
4. Keep all plugin write APIs inaccessible to application features. No create, update, delete, calendar-management, or event-editor calls.
5. Read on demand; keep results in memory for the active request only.
6. Do not persist event data, log event content, or transmit it to SANAD's server, a model provider, analytics, or any external endpoint.
7. Return explicit permission/provider/query errors; never convert an error into an empty event list.
8. Keep the bridge optional: SANAD must remain usable when permission is denied, revoked, or the provider is unavailable.

## Compatibility and release gate

- Match Capacitor packages and this plugin to the same major version.
- Before installation, inspect the selected app scaffold, exact package versions, Android Gradle Plugin/Gradle/JDK/SDK requirements, and the build environment actually available.
- Before distribution, review MPL-2.0 obligations for the way the plugin is incorporated and shipped.
- Test on the target Android 10 device. Framework minimum-version compatibility is not device-level acceptance evidence.

## Explicitly unresolved

This ADR does not choose the SANAD web/mobile frontend framework, the hosting topology, or how the mobile client authenticates to the existing server. It does not authorize creating a full application scaffold. Those choices must be made from the actual SANAD NEXT requirements before app code is added.

## Acceptance evidence required

- Manifest contains READ only; no WRITE permission.
- Runtime prompt appears only after the user enables calendar access.
- Permission denial/revocation and provider failure are handled without crashes.
- Requested date window and result limit are enforced.
- Recurring and all-day events/time zones are handled correctly.
- Static inspection confirms no write-capable plugin method is called or exposed.
- Tests confirm no calendar event content is persisted, logged, or sent externally.
- Record actual Android device/model, OS version, test data, expected/actual results, and evidence.

## Rollback

Because this is a documentation-only decision at this stage, rollback consists of reverting this ADR on this feature branch. No runtime dependency, permission, native project, database, or user data has been changed.
