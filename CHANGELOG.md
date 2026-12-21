# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `0465a66`)
- Add SECURITY.md (2026-12-02, `3db7c3a`)
- Add docs directory (2026-12-02, `dbe69a7`)
- Add CHANGELOG.md (2026-12-02, `06108ef`)
- Add Wiki documentation link to README (2026-11-24, `770d21f`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `6353b50`)
- Add scrollable notification history to the panel (#26) (2026-09-20, `57075eb`)
- Add notification display routing and sharing snooze offers (#12) (2026-09-13, `9f6301b`)
- Add notification font size setting (#5) (2026-09-11, `47db2f7`)

### Fixed

- add Default impl for State, drop unused serde dep (2026-12-15, `180e355`)
- allow rapid SUPER+, notification dismissal (#42) (2026-09-28, `c389e73`)
- Fix crash-watch and Taildrop notification activation (#41) (2026-09-27, `b91ec72`)
- select a live stack when dismissing notifications (2026-09-27, `cf7fd87`)
- Fix fullscreen routing diagnostics and security test setup (2026-09-27, `0e8b0cf`)
- Fix history clearing and full-message expansion (2026-09-20, `3f3ec5a`)
- Fix repeated close clicks opening the next notification (#22) (2026-09-15, `5959174`)
- Fix escaped HTML in notification previews (#14) (2026-09-12, `2f5a880`)
- Fix notification lifecycle and security review regressions (2026-09-11, `ae32ec5`)
- replace helper symlinks with validated launchers (2026-09-09, `971c6dc`)
- update http_server.py fixture for the consolidated transport API (2026-09-09, `007ed98`)
- rebuild safe derived offers after restore (2026-09-09, `cbb009a`)
- preserve validated named icon hints (2026-09-09, `1adb527`)

### Changed

- extend osv-scanner ignore expiry to 2027-06-15 (2026-12-15, `afdb563`)
- use ignoreUntil key osv-scanner v2.3.8 expects (2026-12-15, `e03160d`)
- refresh scanner deps, ignore semgrep-pinned advisories (2026-12-15, `6cd4772`)
- bump pillow to 13.0.0, urllib3 to 2.8.0, semgrep to 1.187.0 (2026-12-02, `2313e5b`)
- standardize to GPL-3.0-or-later (2026-11-30, `58dd404`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `6830671`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `a187731`)
- Update component ID: omapager → sigmaos-pager (2026-11-24, `afa86df`)
- SigmaOS fork branding (2026-11-23, `491c198`)
- Step aside for fullscreen windows so they can be scanned out (2026-09-27, `bf3f825`)
- Dismiss-all clears one stack instead of every notification (#36) (2026-09-27, `b3cfbea`)
- Switch licence to MIT (#29) (2026-09-21, `5cde92a`)
- Install system Pillow for helper regression tests (2026-09-20, `5a04f71`)
- Decode sender icon files outside the shell (2026-09-15, `58ee6c0`)
- Keep web-notification icons delivered as image-path hints (#20) (2026-09-15, `65907d4`)
