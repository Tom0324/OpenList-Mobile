# OpenList Mobile DBFix

[中文](README.md) · [DBFix Release](https://github.com/Tom0324/OpenList-Mobile/releases/tag/OpenList-Mobile-v4.2.9-dbfix-20261127) · [License](LICENSE)

> A personal fork of the official OpenList-Mobile app. OpenList backend / frontend remain at `v4.2.9`; this fork only fixes automatic WAL checkpoint calls that could cause `SQLITE_BUSY` and WebDAV HTTP 500 errors, and publishes an arm64 APK signed with `CN=Trim`.

---

## Overview

| Item | Value |
|---|---|
| Upstream | [OpenListTeam/OpenList-Mobile](https://github.com/OpenListTeam/OpenList-Mobile) |
| Purpose | Personal fork with DBFix stability patch |
| Fix branch | `dbfix-20261127` |
| Current Release | [`OpenList-Mobile-v4.2.9-dbfix-20261127`](https://github.com/Tom0324/OpenList-Mobile/releases/tag/OpenList-Mobile-v4.2.9-dbfix-20261127) |
| APK | `OpenList-Mobile-v4.2.9-dbfix-20261127_arm64_CNTrim.apk` |
| SHA256 | `196c897631a9e6054b630f639b65f55f177b1cb0cb3ed35e32c271a3feb708f3` |
| Architecture | `arm64-v8a` only |
| Signature | `CN=Trim`, v1 / v2 / v3 valid |
| OpenList backend / frontend | `v4.2.9`, unchanged |
| License | AGPL-3.0 |

---

## What DBFix changes

This fork disables two automatic WAL checkpoint triggers:

- **Periodic checkpoint**
  `OpenListService.startDatabaseSyncTask()` no longer starts a periodic task. It only stops existing sync work and logs:

```text
Periodic database sync disabled by dbfix
```

- **Lifecycle-triggered immediate checkpoint**
  `OpenListService.forceImmediateDbSync()` no longer forces a TRUNCATE checkpoint. It only logs:

```text
Immediate database sync disabled by dbfix
```

Preserved:

- service start / stop paths;
- `stopDatabaseSyncTask()`;
- OpenList backend / frontend `v4.2.9`;
- existing JSON configuration format.

---

## Background

Automatic WAL checkpoint could collide with active WebDAV `PROPFIND`, storage writes, and database updates, causing:

```text
SQLITE_BUSY
HTTP 500
intermittent directory or file access failures
```

SQLite WAL remains crash-safe. DBFix only removes the forced checkpoint triggers; it does not change the database schema or disable normal reads and writes.

---

## Build

Workflow:

```text
.github/workflows/build_dbfix_unsigned.yml
```

Key versions:

| Item | Version |
|---|---|
| Go | `1.25.0` |
| Java | Temurin 17 |
| Android NDK | `r25c` |
| Flutter | `3.32.7` |
| OpenList backend tag | `v4.2.9` |
| OpenList frontend tag | `v4.2.9` |
| OpenList commit | `0497ee8` |
| Output version | `v4.2.9-dbfix-20261127` |

Steps:

1. Check out `dbfix-20261127`.
2. Initialize OpenList `v4.2.9` backend and frontend.
3. Build the gomobile AAR.
4. Verify DBFix patch markers.
5. Run `flutter build apk --release --split-per-abi --target-platform android-arm64`.
6. Upload the unsigned APK for local `CN=Trim` signing.

---

## Download and verification

Release:
[OpenList-Mobile-v4.2.9-dbfix-20261127](https://github.com/Tom0324/OpenList-Mobile/releases/tag/OpenList-Mobile-v4.2.9-dbfix-20261127)

APK:
[OpenList-Mobile-v4.2.9-dbfix-20261127_arm64_CNTrim.apk](https://github.com/Tom0324/OpenList-Mobile/releases/download/OpenList-Mobile-v4.2.9-dbfix-20261127/OpenList-Mobile-v4.2.9-dbfix-20261127_arm64_CNTrim.apk)

| Item | Value |
|---|---|
| Size | 63,923,418 B |
| SHA256 | `196c897631a9e6054b630f639b65f55f177b1cb0cb3ed35e32c271a3feb708f3` |
| Package | `com.openlist.mobile` |
| versionCode | `157` |
| Signature | `CN=Trim`, v1 / v2 / v3 valid |

Installation notes:

- Uninstall the official signed APK before installing this build.
- Configuration can be restored from a previous JSON backup.
- Only arm64-v8a is provided.

---

## Relationship with XNPlayer

This APK is an external companion service. It is not bundled into XNPlayer and does not participate in the XNPlayer build.

XNPlayer accesses the local OpenList service through WebDAV:

```text
http://127.0.0.1:5244/dav
```

XNPlayer main repo: [Tom0324/XNPlayer](https://github.com/Tom0324/XNPlayer) (private, maintainer-only).

---

## Verified sources

| Project | Link | Role | Status |
|---|---|---|---|
| Official OpenList-Mobile | [OpenListTeam/OpenList-Mobile](https://github.com/OpenListTeam/OpenList-Mobile) | Upstream Flutter app | Upstream reference, unchanged |
| OpenList backend | [OpenListTeam/OpenList](https://github.com/OpenListTeam/OpenList) | Backend / WebDAV service | `v4.2.9`, unchanged |
| This repository | [Tom0324/OpenList-Mobile](https://github.com/Tom0324/OpenList-Mobile) | DBFix fork and private-use APK | Current repository |
| XNPlayer | [Tom0324/XNPlayer](https://github.com/Tom0324/XNPlayer) | External WebDAV client | Private, not part of this build |

---

## Private repository impact

This repository is a standalone APK project and is not a build dependency of any other repository.

If changed to private:

- this repository's Actions build still works;
- the XNPlayer build is unaffected;
- Release pages and APK links become visible only to authorized users;
- anonymous users can no longer download the DBFix APK.

If the APK is only for personal use, making the repository private is safe.

---

## Principles

1. Only change WAL checkpoint triggers; never change OpenList backend / frontend versions.
2. Keep OpenList external to XNPlayer.
3. Build in GitHub Actions and publish through Release assets.
4. Verify DBFix markers, ABI, and SHA256 before release.
5. Preserve compatibility with existing OpenList JSON configuration backups.

## License

This fork inherits [AGPL-3.0](LICENSE). Third-party dependencies and upstream projects are governed by their own licenses.
