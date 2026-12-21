# ADR-002 — Mobile client to SANAD server boundary

**Status:** Security constraints recorded; authentication transport remains undecided.  
**Date:** 2026-12-21  
**Branch:** `feature/android-calendar-readonly`

## Context

The inspected SANAD predecessor is a Next.js App Router server application backed by PostgreSQL. Its owner authentication uses an HTTP-only `commander_session` cookie. Secure deployments set `Secure; SameSite=None; Partitioned`. State-changing requests also pass `requireOwnerApi`, which checks the session and applies CSRF checks using Fetch Metadata, Origin matching, and JSON content type.

A bundled Capacitor application normally runs from a local WebView origin, which differs from the HTTPS origin of a remotely hosted SANAD server. A direct cross-origin fetch therefore cannot be assumed to work with the existing cookie and CSRF design. Browser cookie behavior in an Android WebView must be measured, not presumed.

## Decision constraints

1. Keep the SANAD server as the authoritative owner of server-side tasks, account/session policy, and persistent data.
2. Keep Android Calendar Provider access on-device. Calendar event content must not be sent to the server in this integration phase.
3. The mobile client must communicate with the server only over HTTPS outside local development.
4. Do not use wildcard CORS, disable Origin/CSRF checks, trust arbitrary forwarded headers, or expose server secrets in the mobile bundle.
5. Do not store the owner passphrase, long-lived bearer credentials, or session cookies in JavaScript `localStorage` or `sessionStorage`.
6. Do not weaken or replace the existing web login flow merely to make the mobile client connect.
7. Keep the mobile client optional. Loss of server connectivity must not cause calendar data to be copied to another service or silently queued for external transmission.

## Options requiring evaluation

### A. Same-origin hosted client

Serve the mobile-facing web UI from the same HTTPS origin as the SANAD API. This may preserve the current cookie model, but a production Capacitor remote-origin setup and native plugin registration/security model must be verified. Do not assume that a remote website loaded in a WebView is equivalent to a bundled Capacitor app.

### B. Native authenticated transport

Keep the UI bundled locally and route authenticated API requests through a narrowly scoped native transport. This could use short-lived, revocable credentials held by Android Keystore-backed storage, with a server-side authentication contract designed specifically for native clients. This requires a formal threat model, token lifecycle/revocation design, replay protection, rate limiting, and independent security review. It is not implemented or approved by this ADR.

### C. Direct cross-origin browser requests

Do not select this as the default. It would require explicit credentialed CORS allowlisting, cookie compatibility testing, and a CSRF design that correctly distinguishes the trusted native client without opening a browser-origin bypass. Merely enabling CORS does not solve authentication or CSRF.

## Current recommendation

Preserve the existing server and web authentication unchanged. Treat the mobile client as a separate client type and evaluate options A and B with a small security-focused proof of concept before selecting one. No credential transport is selected yet.

For the first calendar bridge milestone, no server connection is necessary: the native bridge can be tested locally and its event results displayed locally in a minimal diagnostic screen, without storing or transmitting event content. This is the smallest way to validate the approved calendar capability while the broader mobile authentication decision remains open.

## Required evidence before choosing a transport

- Record the exact production and local WebView origins.
- Demonstrate login, authenticated read requests, state-changing requests, logout, expiry, and revocation on Android 10.
- Verify cookie behavior and CSRF checks if evaluating same-origin or browser-cookie options.
- Verify CORS preflight and strict origin allowlisting if any cross-origin option is considered.
- If native tokens are considered, document storage in Android Keystore, expiry, rotation, revocation, replay defenses, and what happens after device loss.
- Confirm that credentials never enter web storage, logs, analytics, crash reports, or the calendar data path.
- Confirm that calendar event fields are never included in API requests.
- Require independent security review before enabling remote authenticated access from the mobile client.

## Out of scope

This ADR does not add CORS headers, API routes, token issuance, native networking plugins, secure-storage plugins, login UI, database tables, or server changes. It does not configure hosting, DNS, TLS, deployment, or production secrets.

## Rollback

Documentation-only change. Revert this ADR on the feature branch; no runtime behavior, credentials, permissions, database, or production configuration has changed.
