# Well Within — v0.1
Private-use, mobile-first health observatory. Static web app with no external libraries, analytics, API requests or backend. All entries are local browser storage, not encrypted by the app. Do not commit exports, credentials or real health data. A public GitHub Pages site exposes the application code, not local browser records; other people can load their own empty copy. This is not authentication or secure cloud storage.

## Deploy
Put these files at the repository root. In GitHub Settings > Pages select Deploy from a branch, main, /(root). Open the resulting HTTPS URL in Safari and choose Share > Add to Home Screen. Backup before changing domain, browser or installation; storage may be isolated or cleared. Export JSON regularly.

## Current functionality
Morning and evening optional check-ins, journal with keyboard dictation, manual measurements and time-series charts, strength/mobility/rehab logs, goals, personal experiments, seven-day descriptive review, JSON backup and restore, offline app shell after first successful online load. No fabricated data. All data initially empty.

## Garmin
Not implemented. Verify eligibility, authentication and available fields through official Garmin documentation and the user's own account. Do not embed keys or tokens in static HTML or GitHub. If official access is available, add a private authenticated backend (e.g. Cloudflare Worker) for secrets, token exchange and synchronisation. Confirm whether MFP-origin calorie intake is actually exposed. Design import deduplication and source attribution before enabling sync. No Apple Health or direct MyFitnessPal integration in this release.

## Limitations
Manual metric values only; no automated correlation analysis, AI, clinical advice, cloud sync or configurable check-in questions yet. Mobility measurements require a consistent protocol and units. Review is descriptive, not causal. Browser storage and backups are not a medical record system. This prototype needs real-device testing.
