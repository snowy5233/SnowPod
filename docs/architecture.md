# SnowPod Architecture

This document describes the current architecture of SnowPod (as forked from AntennaPod's `develop` branch) and the intended long-term architecture. It reflects the findings of the Phase 0 audit; see `docs/portability-audit.md` for the per-module dependency details and `docs/desktop-roadmap.md` for the desktop plan.

## Current architecture

SnowPod is a Gradle multi-module Android application (GPL-3.0). Modules are grouped in layers:

| Layer | Modules | Role |
|---|---|---|
| Core data | `model`, `event`, `storage:database`, `storage:preferences`, `storage:importexport`, `storage:database-maintenance-service` | Feed/episode POJOs, EventBus events, raw SQLite persistence (`PodDBAdapter`, `DBReader`, `DBWriter`) |
| Network | `net:common` (OkHttp client), `net:ssl`, `net:download:*`, `net:discovery` | HTTP, downloads, feed discovery |
| Parsing | `parser:feed`, `parser:media`, `parser:transcript` | RSS/Atom parsing, media metadata, transcripts |
| Playback | `playback:base` (abstractions), `playback:service` (Media3/ExoPlayer, foreground `PlaybackService`), `playback:cast` | Playback engine |
| Sync | `net:sync:service-interface` (SPI), `net:sync:gpoddernet` (gpodder.net + Nextcloud clients), `net:sync:service` (queue + `SyncService` Worker), `net:sync:wear-interface` | Synchronisation |
| UI | `ui:*` (15 modules), `app`, `app-wearos` | Android UI, Glide, notifications, widgets |
| Misc | `system`, `ui:i18n` | Utility classes, translatable strings |

Key dependency chain: `model` and `event` are at the bottom; `parser:*`, `net:*`, `storage:*` depend on them; `playback:*` and `net:sync:service` sit above; the `ui:*` modules and `app` consume everything.

### Synchronisation architecture (existing)

The existing design is already provider-based and is the cleanest extension point for SnowSync:

- `net:sync:service-interface` defines the SPI:
  - `ISyncService`: `login()`, `getSubscriptionChanges(lastSync)`, `uploadSubscriptionChanges(added, removed)`, `getEpisodeActionChanges(lastSync)`, `uploadEpisodeActions(actions)`, `logout()`.
  - `SynchronizationProvider`: enum of providers (`GPODDER_NET`, `NEXTCLOUD_GPODDER`) resolved from a string identifier.
  - Data types: `EpisodeAction` (PLAY/NEW/DOWNLOAD/DELETE with position/duration/timestamp), `SubscriptionChanges`, `EpisodeActionChanges`, `UploadChangesResponse`.
- `net:sync:service` contains `SyncService` (an AndroidX Work `Worker`), `SynchronizationQueueImpl` (persistent pending-changes queue backed by `SynchronizationQueueStorage`), and `EpisodeActionFilter` (last-write-wins merge of episode actions).
- `SyncService.getActiveSyncProvider()` (`net/sync/service/.../SyncService.java:354`) switches on the selected `SynchronizationProvider` and instantiates `GpodnetService` or `NextcloudSyncService`.
- Credentials live in `storage:preferences` (`SynchronizationCredentials`, `SynchronizationSettings`).

## Intended long-term architecture

```
AntennaPod/SnowPod (Android)  ⇄  SnowSync (Firebase)  ⇄  SnowPod Desktop (Ubuntu)
        └── gPodder.net / Nextcloud providers remain functional as-is
```

- **Android**: unchanged AntennaPod application. A future Firebase provider will be added as a new module implementing the existing SPI, without redesigning the queue or scheduling.
- **Ubuntu desktop**: a new, separate application that reuses JVM-portable modules (`model`, `event`, `parser:*`, the sync protocol types from `net:sync:service-interface`, and the merge semantics of `EpisodeActionFilter`) and implements its **own** desktop sync engine and scheduler against the same protocol. Downloaded media files remain strictly local and are never synchronised. See "Shared vs. platform-specific sync components" below.
- **SnowSync**: separate repository hosting the Firebase backend (Firestore schema, security rules, Cloud Functions). See `docs/desktop-roadmap.md` and the SnowSync repository for the phased plan.

### Principles

1. Minimal diff to upstream modules — prefer adding new modules over editing existing ones, to keep upstream merges cheap.
2. No package/module renames; AntennaPod attribution and GPL-3.0 licensing preserved.
3. Shared code first: anything both Android and desktop need goes into a JVM/KMP-clean module before it is wired into either app.
4. Existing features (gPodder.net, Nextcloud sync, Wear OS) stay functional.

### Shared vs. platform-specific sync components

Verified per-class against the source (see `docs/portability-audit.md` for the full breakdown):

**Shared (reusable on both platforms):**
- `net:sync:service-interface`: `ISyncService`, `SynchronizationProvider`, `SynchronizationQueue` (interface), `EpisodeAction`, `SubscriptionChanges`, `EpisodeActionChanges`, `UploadChangesResponse`, `SyncServiceException` — pure Java apart from trivially substitutable `android.util.Log`/`android.text.TextUtils`/`androidx.annotation` imports.
- `EpisodeActionFilter` merge semantics (last-write-wins on episode actions) — the logic is portable; a desktop implementation replicates or shares it after substituting `Log`/`ArrayMap`/`Pair`.
- `GuidValidator` (pure Java) and `LockingAsyncExecutor` (RxJava3 core only).
- The gpodder.net/Nextcloud HTTP clients in `net:sync:gpoddernet` (OkHttp) — reused by Android as-is.

**Android-only (retained unchanged):**
- `SyncService` (WorkManager `Worker`, notifications, Android DB apply logic) — the Android sync *engine*.
- `SynchronizationQueueImpl` (WorkManager work requests, EventBus events, preferences) and `SynchronizationQueueStorage` (`SharedPreferences`).

**Desktop-only (to be built):**
- A desktop synchronisation engine and scheduler (own queue persistence, own apply logic against the desktop database), speaking the same `ISyncService`-style protocol to SnowSync.

Both engines talk to the same SnowSync backend; neither replaces the other.
