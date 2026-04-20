# PulseAppIconCrashSample

Minimal reproducer for [kean/Pulse#364](https://github.com/kean/Pulse/issues/364) /
[AvdLee/RocketSimApp#855](https://github.com/AvdLee/RocketSimApp/issues/855).

`Pulse.getAppIcon()` calls `UIImage(named:)` with the last entry from
`CFBundleIcons → CFBundlePrimaryIcon → CFBundleIconFiles`. On iOS 26 Simulator,
`UIImage(named:)` raises an ObjC `NSInternalInconsistencyException: 'Need an imageRef'`
instead of returning `nil` when the asset cannot be rasterized for the current trait.
The Swift `guard let` cannot catch it, and the app terminates on launch.

## Preconditions (all reproduced by this sample)

- iOS 26+ Simulator
- `DEBUG` build config → `ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon.Debug`
- `AppIcon.Debug.appiconset` contains a single-size image (1024×1024)
- A sibling `AppIcon.icon` (Icon Composer) bundle exists, but **no** matching
  `AppIcon.Debug.icon`
- Pulse's `LoggerStore.Info.AppInfo.current` is evaluated at launch — here via
  RocketSim (`RocketSimConnectLinker.nocache.framework`), which embeds Pulse 5.1.4

## Build & Run

```bash
brew install xcodegen    # if not installed
xcodegen generate
open PulseAppIconCrashSample.xcodeproj
```

Requires [RocketSim](https://www.rocketsim.app) installed at
`/Applications/RocketSim.app`. Select an **iOS 26 Simulator**, run with the
**Debug** configuration, and the app crashes on launch with:

```
*** Terminating app due to uncaught exception 'NSInternalInconsistencyException',
    reason: 'Need an imageRef'
```

## Workaround

Add `App/AppIcon.Debug.icon/` (Icon Composer) alongside `AppIcon.icon` and the
crash goes away.
