# Desktop Roadmap (Ubuntu/Linux)

Evaluation performed during Phase 0. No desktop code has been written yet — this document records the technology comparison and the staged plan.

## UI framework comparison

| Criterion | JavaFX | Compose Multiplatform (Compose Desktop) |
|---|---|---|
| Kotlin/Java compatibility | Excellent — plain JVM; existing Java 17 sources usable directly | Excellent — Kotlin-first, but existing Java is callable |
| Linux support | Mature (OpenJFX builds for Linux; used by many desktop apps) | Mature (Skia renderer, officially supported on Linux) |
| Styling/customisation | CSS; looks less "native" | Material Design by default; not native-looking either |
| Maintenance risk | Oracle-led OpenJFX; slower-moving, stable API | JetBrains-led, fast-moving, tight Kotlin/tooling coupling |
| Packaging | jlink/jpackage; Linux packages straightforward | jpackage; larger runtime footprint |
| Development complexity | Low — simple scene-graph, FXML optional, small learning curve | Moderate — requires Compose mental model, coroutine-heavy |
| Long-term maintainability for this project | Very good: pairs naturally with plain JVM modules extracted from AntennaPod | Good, but commits the project to the Kotlin/Compose ecosystem and a heavier desktop runtime |

**Recommendation: JavaFX.** The code base to reuse (`model`, `parser:*`, the sync protocol types and merge semantics) is Java-first, so the lowest-friction desktop stack is a plain JVM application with JavaFX for the UI. Compose Desktop remains a viable alternative if the shared core is migrated to Kotlin Multiplatform later; that decision can be revisited in Phase 3 without invalidating earlier work.

## Audio playback comparison

| Criterion | VLCJ (libVLC) | GStreamer | MPV via JSON IPC |
|---|---|---|---|
| Java integration | Mature Java bindings (JNA-based), in-process | Bindings exist (java-gstreamer/gst1-java) but smaller community | Out-of-process IPC; no real bindings |
| Audio format coverage | Excellent (everything libVLC plays, incl. OPUS/OGG/MP3/M4A) | Excellent (Ubuntu-native stack) | Excellent |
| Chapter/position/speed control | Full API for position, speed, chapters (via libvlc) | Full control but more plumbing | Via IPC commands/properties |
| Ubuntu availability | `libvlc` ships with Ubuntu (or via snap/flatpak runtime) | Installed by default on Ubuntu | `mpv` installable |
| Maintenance | VLCJ is actively maintained; LGPL — compatible with GPL-3 app | More C-FFI surface to own; API churn moderate | Simple protocol, but process lifecycle management |
| Development complexity | Low | Medium | Low-medium |

**Recommendation: VLCJ (libVLC)** as the primary desktop player, implemented behind a ported version of the `playback:base` player abstraction. GStreamer is the fallback if libVLC packaging (Snap/Flatkit) proves problematic. MPV IPC is the low-effort escape hatch but forfeits in-process control.

## Recommended desktop architecture

- New top-level Gradle project (or a `desktop/` included build), **not** an Android module: it reuses JVM sources from `model`, `event`, `parser:*`, and the sync protocol, and adds:
  - JavaFX UI (subscriptions, episodes, queue, playback controls)
  - SQLite persistence via JDBC (reuse of the AntennaPod schema where practical)
  - VLCJ player behind a `Player`-style interface mirroring `playback:base`
  - A desktop sync engine and scheduler: its own pending-changes queue persistence, its own apply logic against the desktop database, reusing the shared protocol types (`net:sync:service-interface`) and the `EpisodeActionFilter` merge semantics — the Android WorkManager engine is not shared (see `docs/portability-audit.md`)
- Packaging: `jlink`/`jpackage` with `libvlc` dependency, distributed as deb first, Flatpak/Snap later. MPRIS (media keys) via D-Bus in a later phase.

## Implementation stages

1. **Stage D1 — Skeleton** (Phase 3): JVM project, reuse `model`/`parser:*`, SQLite persistence, JavaFX shell listing subscriptions and episodes; manual feed refresh.
2. **Stage D2 — Sync**: implement the desktop sync engine (own queue + scheduler) against SnowSync (subscriptions + episode actions), reusing the shared protocol types and merge semantics.
3. **Stage D3 — Playback**: VLCJ player, queue, position persistence, chapters, variable speed.
4. **Stage D4 — Desktop polish**: MPRIS/media keys, notifications, system tray, packaging.
5. **Stage D5 — Parity**: full listening-history sync, offline downloads (local only), UI parity audit.

## Desktop CI (proposed, not implemented in Phase 0)

- A separate workflow triggered on desktop-project paths: JDK 21 build (`./gradlew :desktop:build`), unit tests, and later a headless JavaFX smoke test with Monocle.
- Must not affect the existing Android checks; no changes to `.github/workflows/checks.yml` are required by Phase 0.
