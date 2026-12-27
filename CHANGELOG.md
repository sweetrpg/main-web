
## 0.20.1 - 2026-12-27

### Fixed
- Add accessible name to avatar menu button



## 0.20.0 - 2026-12-11

### Added
- Add About page with third-party credits
- Replace the Catalog card image with a Public Domain photo


### Documentation
- Publish terms of service and privacy policy, effective 2026-11-23
- Add the feature work checkpoint pointer


### Fixed
- Align opentelemetry sibling crates to 0.33
- Link to the Font Awesome and Feather license pages



## 0.19.0 - 2026-11-04

### Added
- Share landing header and footer with legal pages


### Fixed
- Render the footer as a footer element



## 0.18.0 - 2026-11-03

### Added
- Serve terms, privacy and support pages


### Fixed
- Move feedback item above login/logout, shorten its label
- Move feedback item below admin links, directly above log out



## 0.17.4 - 2026-10-08

### Fixed
- Move feedback item below admin links, directly above log out



## 0.17.3 - 2026-10-07

### Fixed
- Move feedback item above login/logout, shorten its label



## 0.17.2 - 2026-10-07

### Fixed
- Move feedback trigger into avatar menu instead of a standalone nav button



## 0.17.1 - 2026-10-07

### Fixed
- Point widget at same-origin /api/0/admin/feedback path



## 0.17.0 - 2026-10-07

### Added
- Embed shared-web feedback widget in nav



## 0.16.0 - 2026-09-08

### Added
- Link the Systems landing card to game-systems-web



## 0.15.0 - 2026-09-04

### Added
- Source app card status from admin-api app-card-status records


### Fixed
- Hide empty status pill on Profile card



## 0.14.4 - 2026-09-02

### Fixed
- Remove "coming soon" badge from profile card
- Rename user settings link to profile
- Update rust-toolchain



## 0.14.3 - 2026-08-29

### Fixed
- Drop redundant onload hack, reveal avatar fallback on image error



## 0.14.2 - 2026-08-28

### Fixed
- Link Game Room card to game-room-web's landing page



## 0.14.1 - 2026-08-28

### Fixed
- Point avatar menu's Profile link at users-web's real profile route



## 0.14.0 - 2026-08-26

### Added
- Rename Shelf to Game Room across suite



## 0.13.0 - 2026-08-23

### Added
- Add Game Systems link to navigation panel
- Extract user-facing strings into rust-i18n locale resources


### Fixed
- Retry the shared session Redis connection instead of giving up once



## 0.12.0 - 2026-08-19

### Added
- Add app switcher grid next to avatar menu



## 0.11.0 - 2026-08-19


## 0.11.0 - 2026-08-18

### Added
- Add theme stylesheet to main.html


### Documentation
- Add ArgoCD deployment badge


### Fixed
- Propagate trace context to admin-api



## 0.10.1 - 2026-08-17


## 0.10.1 - 2026-08-17

### Changed
- Rename shared_assets_url to shared_url in templates and routes


### Documentation
- Rename SHARED_ASSETS_URL to SHARED_URL and add ASSETS_URL


### Fixed
- Correct main.css stylesheet path
- Use local image name instead of full registry path



## 0.10.1 - 2026-08-17

### Changed
- Rename shared_assets_url to shared_url in templates and routes


### Documentation
- Rename SHARED_ASSETS_URL to SHARED_URL and add ASSETS_URL



## 0.10.0 - 2026-08-14

### Added
- Route generic error status codes to shared-web


### Fixed
- Descriptive text for catalogue server



## 0.9.0 - 2026-08-11

### Added
- Honor shared session expiry field


### Changed
- Migrate static assets to shared_assets_url



## 0.8.1 - 2026-08-09

### Fixed
- Update shared static asset paths for assets-web's css/img/js reorg



## 0.8.0 - 2026-08-08

### Added
- Always-present menu with mystery-man icon, email subtitle


### Fixed
- Hide the fallback letter once the Gravatar image loads
- Match catalog-web's nav horizontal padding



## 0.7.0 - 2026-08-08

### Added
- Render a Gravatar image in the avatar circle



## 0.6.0 - 2026-08-07

### Added
- Fade version footer while scrolling over content



## 0.5.0 - 2026-08-05

### Added
- Link the logo back to / to clear a stale login_error



## 0.4.0 - 2026-08-05

### Added
- Serve SVG logo variants on the landing hero



## 0.3.0 - 2026-08-04

### Added
- Replace plain-text user identity with the shared avatar menu
- Add guarded Sentry error reporting
- Add maintenance badge to app cards
- Add TLS for local ingress


### Fixed
- Cap banner width to 80% of viewport on landing page
- Strip leading v from tagged build version to avoid double-v footer
- Render a specific message per login-error reason
- Authenticate to the shared session Redis
- Rename avatar menu's Admin link to Administration
- Set ADMIN_API_URL so banners/maintenance-mode badges render



## 0.2.2 - 2026-08-02


## 0.2.2 - 2026-08-02

### Fixed
- Keep theme menu closed until toggled (#165)
- Surface auth-web's login_error redirect as a banner



## 0.2.1 - 2026-08-01

### Fixed
- Scope card background image to its own card
- Point shared session Redis at the correct host/DB (#163)



## 0.2.0 - 2026-08-01

### Added
- Add AdminClient for banner message integration (#155)
- Truncate build hash to 8 characters in footer
- Fix card backgrounds and improve UI (#159)
- Read-only shared session, rename hub to landing, fix build hash panic (#160)


### Documentation
- Add coverage badge, ci: build arm64 image alongside amd64


### Fixed
- Correct memory quantity suffix from milli to mebibytes (#156)
- Ingress config
- Card backgrounds not loading
- Remove hover underline from card links



## Unreleased

### Added
- Read-only shared session support: shows a "log in"/"log out" link in the nav, reading the
  session `auth-web` establishes (Redis-backed, fail-open on a Redis outage). No Auth0 code of
  its own - `auth-web` is the suite's sole login owner.

### Fixed
- `build_hash` no longer panics on the local-dev placeholder value (shorter than the template's
  8-character slice); the placeholder itself is now `deadbeef` instead of `unset`.

### Changed
- Renamed the `hub`/`Hub` CSS classes, template IDs, and `HubTemplate` struct to
  `landing`/`Landing` - this app is a landing page, not a hub.

## 0.1.2 - 2026-07-28

### Fixed
- Remove HPA and PDB from dev overlay



## 0.1.1 - 2026-07-27

### Fixed
- Release workflow permissions, restore debug.yml, fresh k8s manifests
- Add missing card back images
- Add card background



## 0.1.0 - 2026-07-27

### Fixed
- Release workflow permissions, restore debug.yml, fresh k8s manifests



## 0.1.0 - 2026-07-27

### Added
- Rewrite main-web as an Axum/Askama Rust service


### Fixed
- Secret version
- Point prepare-release at the new Main Web project


# Changelog

## Unreleased

### Added

- Rewrite as an Axum/Askama Rust web service, replacing the dormant, never-deployed
  Python/Flask skeleton. Serves the SweetRPG Hub landing page at `/`.
