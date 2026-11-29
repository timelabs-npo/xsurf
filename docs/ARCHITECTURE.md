# Architecture and development

## Current run path

`RoomwaveApp` → `ArcadeRootView` → `ArcadeSession` → `RoomwaveArcade` fixed-step simulation → `ArcadeSceneController` / RealityKit. Session state coordinates input, pause, results, audio, profile and sharing. The simulation owns gameplay outcomes; renderer and effects represent them. Do not move physics or scoring into SwiftUI or derive points from X metrics.

| Location | Responsibility and starting point |
| --- | --- |
| [Sources/RoomwaveArcade](../Sources/RoomwaveArcade) | Current game: authored courses, compilation, fixed-step ride physics, encounters, scoring and gesture guidance. Start at `SurfCatalog.swift`, `SurfCourseCompiler.swift`, `SurfSimulation.swift`. |
| [Sources/RoomwaveCore](../Sources/RoomwaveCore) | Source normalization, photo analysis and older track/race/replay logic. Legacy planar pilot and retained first-run arcade are not the same path. |
| [Sources/RoomwaveCreator](../Sources/RoomwaveCreator) | Bounded photo/mesh- and signal-inspired course variation. A photo suggests terrain; it is not a room measurement. |
| [apps/ios/Roomwave/Arcade](../apps/ios/Roomwave/Arcade) | `ArcadeRootView`: UI; `ArcadeSession`: runtime coordination; `ArcadeSceneController`, Geometry and Effects: visuals and camera; Audio, Profile and Sharing: player-facing integrations. |
| [apps/ios/Roomwave/Social](../apps/ios/Roomwave/Social) | Optional X activity client, UI and Keychain token storage. Does not gate offline play. |
| [Assets](../Assets), [native assets](../apps/ios/Roomwave/Assets), [scripts/assets](../scripts/assets) | Source assets, runtime resources and rebuild tooling. Check provenance and constraints before adding content. |
| [Tests](../Tests), [native tests](../apps/ios/RoomwaveNativeTests), [UI tests](../apps/ios/RoomwaveUITests) | Swift package tests, hosted iOS checks and actual simulator touch flows. |
| [scripts/ci](../scripts/ci), [scripts/release](../scripts/release), [scripts/continuity](../scripts/continuity) | Build validation, evidence capture, signing/upload boundaries and release bookkeeping. |

## Build locally

From the checkout root, on a Mac with Xcode 27.2, XcodeGen and an appropriate iOS simulator (deployment target iOS 27.0):

```sh
swift test
xcodegen generate --spec apps/ios/project.yml --project apps/ios
open apps/ios/Roomwave.xcodeproj
```

Choose the **Roomwave** scheme and an iPhone simulator. The project file is generated; change `apps/ios/project.yml` rather than hand-editing generated settings. The offline run does not need Apple distribution credentials or X sign-in.

## Boundaries worth preserving

- Compile and validate course definitions once, advance simulation independently from rendering, and avoid driving a SwiftUI redraw every tick.
- Keep collisions, risk, scoring and replay tied to gameplay. Readability comes from geometry and silhouette as well as color. Verify touch, interruption recovery, Reduce Motion and legibility on device.
- Raw photo/scan material and X credentials stay on device. Sharing is explicit; opening a composer is not publishing. Treat optional X reads and draft sharing separately from live, authorized end-to-end checks.
- Keep test-only, visual and release changes reviewable separately. Use exact SHA, build, OS and device when recording evidence. Protect signing and require the existing release gates.
