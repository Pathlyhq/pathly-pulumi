# Changelog

## [0.1.1](https://github.com/Pathlyhq/pathly-pulumi/compare/v0.1.0...v0.1.1) (2026-12-08)


### Bug Fixes

* publish under npm scope [@pathly](https://github.com/pathly) (account pathly) ([4d91fba](https://github.com/Pathlyhq/pathly-pulumi/commit/4d91fbadd0bf188172dd99e2454e77b0eb470f61))

## 0.1.0 — 2026-09-23

- Initial release: TypeScript dynamic provider for Pathly API v1.
- Resources: `Scenario` (HTTP only), `Webhook`, `MaintenanceWindow`, `SlaTarget`.
- Provider config: `apiToken` (secret), `apiUrl`, with `PATHLY_API_TOKEN` / `PATHLY_API_URL` fallbacks.
- Browser journeys remain console-only (no credentials in Pulumi state).
