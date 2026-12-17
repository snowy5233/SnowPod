# Portability Audit (Phase 0)

Audit of Android-specific dependencies per module, based on inspection of the Gradle build files and source imports at commit `3ba7f7d7c` (AntennaPod `develop`). Goal: identify what can be shared between Android and a future Ubuntu desktop application.

Legend: **JVM-clean** = usable on desktop with no or trivial changes; **Android-bound** = needs replacement or abstraction; **Shared-candidate** = extractable for reuse.

## Summary table

| Module | Verdict | Android-specific dependencies |
|---|---|---|
| `model` | Shared-candidate | `androidx.media` (constants only), Android lint config; otherwise POJOs |
| `event` | Shared-candidate | `androidx.core` (minor); plain event classes for greenrobot EventBus |
| `parser:feed` | JVM-clean | Only annotation processor + `model` dependency; no framework code |
| `parser:media` | JVM-clean | Idem |
| `parser:transcript` | JVM-clean | Idem |
| `net:common` | Mostly portable | OkHttp (JVM library) + `net:ssl` (Android key store / Conscrypt) |
| `net:ssl` | Android-bound | Android KeyStore/Conscrypt assumptions |
| `net:download:*`, `net:discovery` | Mostly portable | OkHttp-based; service bindings are Android |
| `storage:database` | Android-bound | Raw `android.database.sqlite`; Robolectric in tests |
| `storage:preferences` | Android-bound | AndroidX `SharedPreferences` |
| `storage:importexport` | Android-bound | SAF / `documentfile` |
| `playback:base` | Shared-candidate | Small: `PlayerStatus`, `MediaItemAdapter`, `RewindAfterPauseUtils`; depends on Media3 session types via `ui:episodes` |
| `playback:service` | Android-bound | Media3/ExoPlayer, foreground service, notifications |
| `playback:cast` | Android-bound | Google Cast |
| `net:sync:service-interface` | Shared-candidate | Pure Java SPI + data types; `EpisodeAction`/`EpisodeActionChanges`/`SubscriptionChanges` use `android.util.Log`/`android.text.TextUtils`/`androidx.annotation` (trivially substitutable on JVM); `SynchronizationQueue` interface depends only on `model` |
| `net:sync:gpoddernet` | Mostly portable | OkHttp-based gpodder.net and Nextcloud clients |
| `net:sync:service` (module) | Mixed — see per-class breakdown below | Contains both the Android-only sync engine and portable merge logic |
| `ui:*`, `app`, `app-wearos` | Android-bound | Fragments, Views, Glide, widgets, notifications, Wear OS |
| `system` | Mixed | Contains both utility and Android-specific helpers |

## Per-class breakdown: `net:sync:service`

Verified against source imports (commit `3ba7f7d7c`):

| Class | Portability | Evidence |
|---|---|---|
| `SyncService` | **Android-only** | `androidx.work.Worker`, notifications, permissions, `DBReader`/`DBWriter` (Android SQLite) — this is the Android sync *engine* |
| `SynchronizationQueueImpl` | **Android-only** | `Context`, WorkManager work requests, `SyncServiceEvent` (EventBus), `UserPreferences` |
| `SynchronizationQueueStorage` | **Android-only** | `Context` + `SharedPreferences` for the pending-changes queue |
| `EpisodeActionFilter` | **Portable after trivial substitutions** | Merge logic is pure; uses `android.util.Log`, `androidx.collection.ArrayMap`, `androidx.core.util.Pair` (all replaceable on JVM) |
| `GuidValidator` | **Fully portable** | Pure Java, no imports beyond the JDK |
| `LockingAsyncExecutor` | **Portable** | Uses only RxJava3 core (`Completable`, `Schedulers`); the module's `rxandroid` dependency is not imported here |

`net:sync:service` also declares `rxandroid`, but no class in it imports `AndroidSchedulers`; RxAndroid is actually consumed only by `net:discovery`.

**Conclusion:** the module is not shareable as a whole. What is shared is (a) the SPI and data types from `net:sync:service-interface`, and (b) the *semantics* of `EpisodeActionFilter` (last-write-wins merge) and the pending-queue concept. The engines — Android's WorkManager-based `SyncService`/`SynchronizationQueueImpl` and a future desktop scheduler/queue — are separate implementations on each platform, both speaking the same protocol to SnowSync.

## Cross-cutting Android dependencies

- **Build**: every module applies the Android library plugin via `common.gradle`; JVM reuse requires either KMP conversion or source-set sharing from a non-Android consumer.
- **Scheduling**: WorkManager drives `SyncService`; desktop needs its own scheduler.
- **Eventing**: greenrobot EventBus is JVM-compatible; desktop can use it or map to coroutine flows.
- **RxJava/RxAndroid**: `net:sync:service` uses only RxJava3 core (JVM-portable); RxAndroid (`AndroidSchedulers`) is used in `net:discovery` only.
- **Singletons/Context**: `ClientConfigurator`, `UserPreferences`, `DBReader` assume an Android `Context`.

## Synchronisation integration point (for SnowSync)

The cleanest future integration, requiring **no redesign**:

1. Add a `SNOWSYNC` value to `SynchronizationProvider` (plus its identifier string).
2. New module `net:sync:snowsync` implementing `ISyncService` with Firebase Auth/Firestore calls; data model maps 1:1 onto `EpisodeAction`/`SubscriptionChanges`.
3. Extend `SyncService.getActiveSyncProvider()` switch (`net/sync/service/.../SyncService.java:354`) with the new case.
4. Add an authentication UI fragment alongside the existing gPodder/Nextcloud ones; extend `SynchronizationCredentials`/`SynchronizationSettings` for tokens.
5. `SynchronizationQueueImpl`/`EpisodeActionFilter` (pending queue, last-write-wins merge) need no changes.
6. Listening history is not part of the current SPI — SnowSync will keep it an append-only event log, applied client-side; extending the SPI for it is a Phase 1+ decision.

Existing gPodder.net and Nextcloud synchronisation remain untouched by this plan.

## Desktop blockers (what must be replaced)

- UI: all `ui:*` modules → new JavaFX UI.
- Playback: Media3/ExoPlayer → VLCJ behind a ported `playback:base` interface.
- Persistence: `android.database.sqlite` → JDBC SQLite with the AntennaPod schema as reference.
- Preferences: `SharedPreferences` → `java.util.prefs` or a desktop config file.
- Scheduling/context: WorkManager, notifications, `Context` singletons → desktop equivalents.
