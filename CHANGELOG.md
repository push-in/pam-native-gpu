# Changelog

## 0.1.3 - 2026-12-31

### Fixed

- The plugin declares PAM Native 1.0.0 as its minimum (`pushinbr/pam-native` `^1.0`, manifest
  `pamNative.minimum` `1.0.0`). The manifest requires the `runtime.modules.v1` and
  `wire.binary.v1` capabilities, and the `capabilities` field only exists in the plugin schema
  from PAM Native 1.0.0: with a 0.x core, Composer installed the plugin and the manifest was then
  rejected as invalid.
- A `GpuView` whose program has no uniforms, the default, works on Android. `uniformsJson()`
  sent an empty PHP array as `[]`, which Android's `JSONObject` refuses, so configuring the view
  threw on the GL thread. It now always sends a JSON object (`{}` when empty). Android also reads
  `[]` as no uniforms, and uniforms it cannot read become the `Error` event, as a shader that does
  not compile does, while the current program keeps drawing.

## 0.1.2 - 2026-12-10

- The Android view passes the lint of the module the PAM CLI generates for applications, which
  turns warnings into errors: `PamGpuView` suppresses `ViewConstructor`, since only
  `GpuViewFactory` creates it and it is never inflated from XML.
- CI lints the Android view with `warningsAsErrors`, like the generated module and
  `pam-native plugin:harness`.

## 0.1.1 - 2026-12-09

- Installs with PAM Native 1.x: `pushinbr/pam-native` accepts `^0.8 || ^0.9 || ^0.10 || ^1.0`,
  and the plugin manifest accepts cores below 2.0.0.
- The render loops no longer configure anything per frame: Android parses the uniforms and
  looks up their locations once per update, and iOS creates its command queue once and orders
  the uniforms once per update (at most 64). On iOS the view asks for the screen's maximum frame
  rate (120 Hz on ProMotion displays).
- `GpuProgram` keeps its uniforms sorted by name, so `uniformsJson()` is deterministic, and a
  uniform name with a trailing newline is rejected.
- Event messages from the native views are cut at 4,096 characters.
- CI compiles and lints the Android view against the `pushinbr/pam-native` release Composer resolves
  (1.55.0 today), with a standalone Gradle harness that PAM applications ignore.

## 0.1.0 - 2026-08-23

- Initial release for PAM Native 0.8 on PHP 8.5.

