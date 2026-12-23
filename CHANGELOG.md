# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.0.8] - 2026-12-23

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.3](https://github.com/bfren/docker-alpine-s6/blob/v7.1.3/CHANGELOG.md),
  which includes `tzdata`, so setting `BF_TZ` no longer needs network access when the container starts.

### Security

- Samba updated from 4.23.14 to [4.23.15](https://www.samba.org/samba/history/samba-4.23.15.html), which fixes 15
  vulnerabilities. One let an anonymous client read server memory, including password hashes and other users' session
  keys (CVE-2026-125632). Twelve only affect Active Directory domain controllers.

## [4.0.7] - 2026-12-21

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.2](https://github.com/bfren/docker-alpine-s6/blob/v7.1.2/CHANGELOG.md),
  which moves to Nushell 0.118.0 - your own Nushell scripts may need changes. Samba stays on 4.23.14.

## [4.0.6] - 2026-12-16

### Removed

- Samba 4.23.14 no longer supports the AES-128-GMAC signing algorithm, because it is not secure with multichannel
  connections (CVE-2026-126983). AES-128-CMAC and HMAC-SHA256 are used instead. If your own configuration lists
  AES-128-GMAC in `server smb3 signing algorithms`, Samba ignores it with a warning.

### Security

- Samba updated from 4.23.10 to [4.23.14](https://www.samba.org/samba/history/samba-4.23.14.html), which fixes nine
  vulnerabilities. One let a client act as another user by reauthenticating an existing session (CVE-2026-120972).
  Several others only affect Active Directory domain controllers.
- Base image updated to `bfren/alpine-s6` [7.1.1](https://github.com/bfren/docker-alpine-s6/blob/v7.1.1/CHANGELOG.md),
  which moves to Alpine 3.25.1 and fixes a use-after-free in BusyBox `awk` (CVE-2026-38753).

## [4.0.5] - 2026-12-06

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.0](https://github.com/bfren/docker-alpine-s6/blob/v7.1.0/CHANGELOG.md),
  which moves from Alpine 3.24 to 3.25, `bfren/alpine` 4.1.0 and BusyBox 1.38.0.
- Samba updated to 4.23.10.

## [4.0.4] - 2026-12-03

### Changed

- Base image updated to `bfren/alpine-s6` [7.0.4](https://github.com/bfren/docker-alpine-s6/blob/v7.0.4/CHANGELOG.md),
  which adds `bf pkg install --fallback-revision` and `bf pkg installed`.

## [4.0.3] - 2026-11-25

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.3, which rebuilds BusyBox, figlet and Nushell without changing
  their versions - see the [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

### Fixed

- README: the Quickstart is now numbered steps, including creating the share folders with the right owner.
- `docker-compose.yml` now matches the README Quickstart - it used the old `bfren/samba:3` image.

## [4.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.2, which updates Nushell to 0.117.0 (your own Nushell scripts may
  need changes), keeps the container starting when `BF_TZ` cannot be set, and no longer hides `CURRENT_FILE` and
  `FILE_PWD` from services - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

## [4.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.1, which moves to Alpine 3.24.4 (with security fixes) and rebuilds
  BusyBox, figlet and Nushell - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

## [4.0.0] - 2026-11-05

### Changed

- **Breaking:** base image updated to `bfren/alpine-s6` 7.0.0 - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

[4.0.8]: https://github.com/bfren/docker-samba/compare/v4.0.7...v4.0.8
[4.0.7]: https://github.com/bfren/docker-samba/compare/v4.0.6...v4.0.7
[4.0.6]: https://github.com/bfren/docker-samba/compare/v4.0.5...v4.0.6
[4.0.5]: https://github.com/bfren/docker-samba/compare/v4.0.4...v4.0.5
[4.0.4]: https://github.com/bfren/docker-samba/compare/v4.0.3...v4.0.4
[4.0.3]: https://github.com/bfren/docker-samba/compare/v4.0.2...v4.0.3
[4.0.2]: https://github.com/bfren/docker-samba/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/bfren/docker-samba/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/bfren/docker-samba/compare/v3.2.4...v4.0.0
