# Changelog

## 0.1.17

- Qualify DSH Version Manager routes, compatibility evaluation and package on DSH 0.4.0-rc.2.

## 0.1.16

- Qualify DSH Version Manager routes, compatibility evaluation and package on DSH 0.4.0-rc.1 (Cordis 4.3.0 `connection:authentication` colon key fallback alongside legacy `connection.authentication`).

## 0.1.15

- Qualify DSH Version Manager routes, compatibility evaluation and package on DSH 0.3.0-rc.5.

## 0.1.14

- Qualify DSH Version Manager routes, compatibility evaluation and package on DSH 0.3.0-rc.4.

## 0.1.13

- Qualify DSH Version Manager routes, compatibility evaluation and package on DSH 0.3.0-rc.3.

## 0.1.12

- Qualify DSH Version Manager routes, compatibility evaluation and package on DSH 0.3.0-rc.2.

## 0.1.11

- Sync CI workflow action updates (`actions/checkout` 7.0.1, `actions/setup-node` 7.2.0).

## 0.1.10

- Preserve batch update check progress and results while switching between Plugins and Skills in the same panel.

## 0.1.9

- Qualify the version-management routes and package on DSH 0.2.2-rc.5.

## 0.1.8

- Fix bounded vertical scrolling and automatically expand version checks.
- Add confirmed sequential batch updates and opt-in migration from local archives to the same named stable npm bundle.
- Validate source, identity, compatibility and archive digest; snapshot before writes, serialize mutations, verify installed state and attempt rollback on failure.
- Retain all admission hardening from 0.1.7.

## 0.1.7

- Apply DSH Host/Origin and authentication admission to every HTTP route before owner authorization, body parsing or profile service access. Refuse missing, throwing and invalid synchronous checks.
- Refuse asynchronous host verdicts and consume rejected promises so an incompatible host check cannot leave an unhandled rejection.
- Apply the same synchronous contract to owner admission: consume rejected promises/thenables, refuse invalid rejection statuses and catch unreadable service or principal fields before any route work.
- Keep owner authorization, HTTP method checks, explicit write confirmation and route disposal. Add regressions for rejected asynchronous checks and unavailable connection services across all 16 routes.
- Retain the 0.1.6 client presentation and existing Node.js/DSH version ranges. See the [bilingual release notes](docs/release-notes-0.1.7.md).

## 0.1.6

- Keep long names and source paths from squeezing version and action columns; contain table scrolling on narrow windows. See the [bilingual release notes](docs/release-notes-0.1.6.md).
