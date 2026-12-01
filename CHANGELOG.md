# Changelog

[Chinese changelog](doc/zh-CN/CHANGELOG.md)

## 0.2.3

- Migrate the default game UI to `material_ui` to address the Flutter 3.50
  deprecation of `package:flutter/material.dart`.

## 0.2.2

- Provide English README and changelog files for pub.dev's documentation checks.
- Preserve the Chinese documentation in `README.zh-CN.md` and
  `doc/zh-CN/CHANGELOG.md`.
- No runtime behavior changes.

## 0.2.1

- Clarify the HTTP/HTTPS URL policy, when prewarming calls return, and automatic
  prewarming behavior.
- Clarify page loading progress, the built-in JavaScript logging channel,
  process isolation, and page cleanup boundaries.
- Document the built-in Android WebView audio playback setting and the limits
  of game-side audio behavior.
- Update documentation, comments, and the package description only; no runtime
  behavior changes.

## 0.2.0

- Require Android API 28 or later and declare the internet permission in the
  plugin manifest.
- Fix prewarmed engines not being destroyed when the Activity is recreated.
- Prevent asynchronous callbacks from updating the UI after page disposal.
- Track the current main-document URL to identify main-document HTTP errors by
  request URL.
- Use a separate `onLogChanged` callback for log updates to avoid rebuilding the
  default page.
- Allow Android WebView media playback without a user gesture.
- Add `GameWebViewComponent.prewarm()` to precreate a FlutterEngine in the game
  process and initialize the WebView runtime.
- Configure independent WebView initialization settings concurrently.
- Standardize the Android package name and internal channel under
  `dev.game_webview_component`. Integrations that reference native classes
  directly must update their imports.

## 0.1.0 (development only; not published on pub.dev)

- Add a game container running in the dedicated `:game_webview` process.
- Provide a default game page, HTTP/HTTPS URL validation, and cleanup on close.
- Provide the `MessageFromUnityWebGL` message channel.
- Set a separate WebView data directory on Android API 28 and later.
