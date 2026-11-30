# Changelog

## [0.1.0] - 2026-11-30

Initial release — a Ruby client for the Wahoo Cloud API.

### Added
- OAuth 2.0 authorization flow (standard + PKCE); token refresh; deauthorize.
- Resources with full CRUD: workouts, routes, plans, power zones; user get/update.
- Workout file uploads (async, status polling).
- Read workout summaries and plans-for-workout.
- Webhooks: parse and verify incoming `workout_summary` events.
- First-class models with unit conversion helpers (km, miles, feet, pace,
  human-readable durations) that handle Wahoo's string decimals.
- Automatic pagination with `limit` and `per_page`.
- Automatic retries on 429 and 5xx with configurable backoff.
- Three-window rate limit parsing (day, hour, 5-min).
- Workout type / location / family constants.
- CLI (`wahoo-oauth-token`) to obtain tokens from the terminal.

### Deprecated
- `Workouts#create_summary` — Wahoo deprecated this endpoint (2024-05-01).
  Use `Uploads#create` (workout file uploads) instead.