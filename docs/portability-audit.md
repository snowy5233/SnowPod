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
| `net:sync:service-interface` | JVM-clean | Pure Java SPI + data types — the shared protocol surface |
| `net:sync:gpoddernet` | Mostly portable | OkHttp-based gpodder.net and Nextcloud clients |
| `net:sync:service` | Android-bound | WorkManager `Worker`, notifications, RxJava/RxAndroid |
| `ui:*`, `app`, `app-wearos` | Android-bound | Fragments, Views, Glide, widgets, notifications, Wear OS |
| `system` | Mixed | Contains both utility and Android-specific helpers |

## Cross-cutting Android dependencies

- **Build**: every module applies the Android library plugin via `common.gradle`; JVM reuse requires either KMP conversion or source-set sharing from a non-Android consumer.
- **Scheduling**: WorkManager drives `SyncService`; desktop needs its own scheduler.
- **Eventing**: greenrobot EventBus is JVM-compatible; desktop can use it or map to coroutine flows.
- **RxJava/RxAndroid** in `net:sync:service`: RxAndroid is Android-only.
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
