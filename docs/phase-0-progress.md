# Phase 0 Progress Report

## Scope

Groundwork only: repository/branch setup, architecture audit, desktop technology evaluation, synchronisation integration analysis, baseline build/test verification, and documentation. No Firebase implementation, no desktop module, no dependency upgrades, no refactoring.

## Git

- Working branch: `phase-0-groundwork` (created on origin from `develop`; no commits ahead of `develop` before this phase's work).
- `develop` untouched. No merges performed.
- Working tree was clean at start; no pre-existing uncommitted changes existed.

## Completed work

1. **Architecture audit** of `model`, `event`, `parser:*`, `playback:base`, `net:sync:service-interface`, `net:sync:gpoddernet`, `net:sync:service`, and the Gradle configuration (findings in `docs/architecture.md` and `docs/portability-audit.md`).
2. **Desktop technology evaluation** — JavaFX vs. Compose Desktop; VLCJ vs. GStreamer vs. MPV IPC (`docs/desktop-roadmap.md`).
3. **Synchronisation integration analysis** — identified the `ISyncService`/`SynchronizationProvider` SPI and `SyncService.getActiveSyncProvider()` as the clean integration point for a future SnowSync provider; documented the required (future) changes.
4. **Branding** — `README.md` gained a SnowPod section with explicit AntennaPod attribution; GPL-3.0 notices, package names and modules unchanged.
5. **Baseline build and tests** executed locally (see results below).

## Build results

Environment: sandbox with OpenJDK 21 (installed during this phase), minimal Android SDK assembled manually (platform-36 rev 02, build-tools 36.0.0) because the SDK repository manifest was not reachable; Gradle 9.3.1 via wrapper.

- `./gradlew :app:assembleFreeDebug` — **BUILD SUCCESSFUL** (2m 35s, 752 tasks). Pre-existing warnings only (e.g. `libconscrypt_jni.so` not stripped; Gradle deprecation notices).
- `./gradlew :model:testDebugUnitTest :parser:feed:testDebugUnitTest :parser:media:testDebugUnitTest :net:sync:service:testFreeDebugUnitTest :storage:database:testFreeDebugUnitTest :app:testFreeDebugUnitTest` — **BUILD SUCCESSFUL**; 251 tests, 0 failures, 0 errors, 0 skipped across the executed modules.

Notes/limitations:
- `testFreeDebugUnitTest` at the root failed once because the sandbox killed the Gradle daemon (memory limit); module-level runs with `--max-workers=1/2` and reduced heap completed successfully.
- The Play flavor and emulator/instrumented tests were **not** run (no Play services config, no emulator/KVM in sandbox). CI covers these.
- The first full-repo `testFreeDebugUnitTest` was not retried to completion; app-level and core-module unit tests all passed.

## CI findings

- `.github/workflows/checks.yml` provides: wrapper validation, static analysis (XML format, checkstyle, lint), unit tests (PlayDebug/PlayRelease/FreeRelease), and emulator tests (API 23/30/36). These remain appropriate and unmodified.
- Branding changes (README only) do not affect any CI check.
- Future desktop CI is documented in `docs/desktop-roadmap.md` (separate workflow, path-scoped; not introduced in Phase 0).

## Files created or modified

- `README.md` — SnowPod branding section (AntennaPod content preserved).
- `docs/architecture.md` — current and target architecture.
- `docs/desktop-roadmap.md` — UI/playback technology comparison, staged plan, proposed desktop CI.
- `docs/portability-audit.md` — per-module Android dependency audit and desktop blockers.
- `docs/phase-0-progress.md` — this file.

## Unresolved issues and risks

1. `testFreeDebugUnitTest` (full root task) not verified end-to-end in this sandbox due to memory limits — CI will cover it; not a code problem.
2. Emulator/instrumented tests cannot run in this sandbox.
3. Upstream merge friction is the main long-term risk: any future change to existing modules (e.g. adding a `SNOWSYNC` provider enum value) must be kept minimal.
4. `parser:*`/`model` extraction into a shared JVM module needs a decision (plain Gradle source-set sharing vs. KMP) in Phase 1.
5. Listening-history sync is outside the current `ISyncService` SPI — needs a deliberate extension in a later phase.

## Recommended next steps (Phase 1)

1. In **SnowSync**: define the shared protocol data model (mirroring `EpisodeAction`/`SubscriptionChanges`), Firestore schema and security rules, plus an emulator-based test harness.
2. In **SnowPod**: create the `net:sync:snowsync` module skeleton implementing `ISyncService` behind a feature flag, extend `SynchronizationProvider`, and add authentication UI — keeping gPodder.net/Nextcloud untouched.
3. Decide JVM-sharing strategy (source-set sharing first, KMP only if necessary) before creating the desktop project.

## Post-review correction (architecture consistency)

A documentation review found that `docs/portability-audit.md` (Android-bound) appeared to contradict `docs/architecture.md`/`docs/desktop-roadmap.md` ("shared sync core"). Source verification showed both were partly wrong:

- `net:sync:service` is **mixed**, not wholly Android-bound: `SyncService`, `SynchronizationQueueImpl` and `SynchronizationQueueStorage` are Android-only, while `EpisodeActionFilter` (merge logic), `GuidValidator` and `LockingAsyncExecutor` are portable (the module's `rxandroid` dependency is never imported there).
- The "shared sync core" wording was imprecise: what is shared is the **protocol/data model** (`net:sync:service-interface`) and **merge semantics**, not a sync engine. Android keeps its WorkManager engine unchanged; the desktop will implement its own engine and scheduler; both talk to the same SnowSync backend.

`docs/architecture.md`, `docs/desktop-roadmap.md` and `docs/portability-audit.md` were corrected accordingly; no code changes.
