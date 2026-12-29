# Changelog

Every release of apogee-permission, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.2.2 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.2.1 (2026-12-29)

### Security

- Uses apogee-auth 0.3.1: signing in no longer
  tells which accounts exist (an unknown email costs a password check, as a wrong password does).

## 0.2.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for variadic methods.

### Added

- `grant`, `revoke`, `syncRoles`, `hasAnyRole`, `hasAllRoles`, `canAny` and `canAll` take names
  one by one, beside the forms that take a list.
- `bench/permission.grav`.

### Changed

- `canAny` and `canAll` look the user up once, not once per permission: the fourth of four
  is found almost 3 times faster.

## 0.1.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-auth 0.2.5, apogee-package 0.1.4.

## 0.1.3 (2026-12-09)

- Needs grav 1.15.1 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own, and with 1.15.0 a dependency's
  named import (grav-cache's `RateLimiter`) outranked the tests' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1, apogee-auth 0.2.4, apogee-config 0.2.1, apogee-console 0.2.5, apogee-package 0.1.3, grav-orbit 0.3.2, apogee-testing 0.1.2.

## 0.1.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-auth, apogee-console, apogee-package.

## 0.1.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-console, apogee-package, grav-db, grav-orbit.

## 0.1.0 (2026-11-25)

- `Access`: roles and permissions for any user, wildcards, a super role, a
  cache that changes drop; the gate hook and the role: and permission: middleware.
- The access tables as Orbit models with their migration; an Orbit store
  (SQLite, MySQL, PostgreSQL) and a memory one.
- Users' access is kept in a bounded LruCache (`permission.max_users`); needs
  grav 1.13.0 or newer.
- `PermissionPackage`: connects itself to an apogee-framework app (settings,
  the gate, the middleware, the migration, `permission:create-role`,
  `permission:show`).

### Dependencies

- Uses apogee-http 0.3.0, apogee-routing 0.3.0, apogee-auth 0.2.2, apogee-console 0.2.2, apogee-package 0.1.0, grav-orbit 0.3.0, apogee-testing 0.1.1 (from their GitHub tags).
