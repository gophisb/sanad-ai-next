# SANAD NEXT — Android Calendar Read-Only Bridge

**Status:** Design specification only. No Android project, application code, permission, database change, or APK has been created.
**Target branch:** `foundation/architecture-transfer`
**Scope:** Read events from the Android Calendar Provider on the user's device. No calendar writes.

## 1. Decision

Use Android's built-in `CalendarContract` provider through a small local Capacitor Android plugin, but only after the SANAD NEXT web application scaffold exists and its Capacitor version is verified.

Android 10 (API 29) is within Capacitor's documented Android support range. The bridge must be tested on the actual target phone; framework support alone is not device validation.

## 2. Permission boundary

- Request `android.permission.READ_CALENDAR` only when the user explicitly enables calendar reading.
- Do not declare or request `android.permission.WRITE_CALENDAR`.
- If permission is denied or revoked, return a clear permission state and continue to let SANAD work without calendar access.
- Explain before requesting access that event titles and times can be read by SANAD.
- Do not request microphone, contacts, location, or unrelated permissions as part of this bridge.

## 3. Minimal bridge contract

Expose one read-only method to the web layer:

```ts
type CalendarAccess =
  | { status: "granted" }
  | { status: "denied" }
  | { status: "not_requested" }
  | { status: "unavailable"; reason: string };

type CalendarEvent = {
  id: string;
  title: string;
  startAt: string; // ISO-8601 with explicit offset
  endAt: string;   // ISO-8601 with explicit offset
  timeZone: string | null;
  calendarLabel?: string;
};

type CalendarReader = {
  getAccessStatus(): Promise<CalendarAccess>;
  requestReadAccess(): Promise<CalendarAccess>;
  listEvents(input: {
    from: string; // ISO-8601 instant
    to: string;   // ISO-8601 instant
    limit?: number;
  }): Promise<{ events: CalendarEvent[] }>;
};
```

The native implementation must:
- Query only the requested time window and enforce a conservative maximum result limit.
- Return only fields required for appointment understanding and reminders.
- Handle recurring event instances correctly; prefer the provider's Instances view for a bounded time range rather than treating a recurring master event as one occurrence.
- Handle null titles, all-day events, time zones, deleted/hidden calendars, and provider absence without crashing.
- Never expose account email addresses, attendee details, descriptions, or private notes in the first version.
- Never log event titles, descriptions, account identifiers, or raw calendar rows.

## 4. Data handling

- Calendar data is read on demand and held in memory only for the active request.
- Do not copy calendar events into SANAD's database in this phase.
- Do not send calendar data to a model provider, server, analytics service, or external endpoint.
- The language/model layer may receive a minimal event summary only after a separately designed local privacy boundary is approved.
- Calendar event IDs are opaque provider identifiers; do not treat them as globally stable identifiers outside the device/provider.

## 5. Error and safety behavior

Return explicit states for permission denied, provider unavailable, invalid time range, and query failure. Never interpret an error as an empty calendar.

The plugin exposes read operations only. No insert, update, delete, reminder mutation, or calendar selection mutation method is permitted in this phase.

## 6. Acceptance tests on Android 10

Before calling the bridge complete, verify on the actual device:

1. Permission is absent before user opt-in.
2. Granting read permission returns only events in the requested range.
3. Denying permission leaves SANAD usable and returns a clear denied state.
4. Revoking permission in Android settings is handled without a crash.
5. Events from a locally available synchronized Google calendar appear only if that calendar is present in the device Calendar Provider and sync has completed.
6. Recurring events produce the correct occurrences in the requested range.
7. All-day events and time-zone boundaries are represented correctly.
8. Large calendars respect the result limit and do not freeze the UI.
9. No event content is written to logs, remote services, or the SANAD database.
10. Static inspection confirms there is no `WRITE_CALENDAR` permission or write-capable bridge method.

Record device model, Android version, test date, test data setup, expected result, actual result, and evidence for every test.

## 7. Explicitly out of scope

- Creating, editing, or deleting calendar events.
- Writing reminders into the calendar.
- Scheduling or speaking notifications.
- Background services, exact alarms, boot receivers, or battery-optimization changes.
- Speech recognition, speech synthesis, and AI interpretation.
- Database schema changes, external APIs, cloud sync, deployment, and production release.
- Merging this work into `main`.

## 8. Implementation gate

Do not implement this bridge until the SANAD NEXT application scaffold and its current dependency versions have been inspected. Then choose the smallest compatible Capacitor version and native plugin shape. Build and test on a separate feature branch. Do not add unrelated dependencies or expand permissions.
