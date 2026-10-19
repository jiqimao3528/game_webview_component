# game_webview_component

A Flutter plugin for Android web games with a dedicated process, isolated WebView storage, and engine prewarming.

[Chinese documentation](README.zh-CN.md)

Built on [webview_flutter](https://pub.dev/packages/webview_flutter), this plugin
runs game pages in a dedicated `:game_webview` process with a separate WebView
data directory. This separates game cookies, LocalStorage, and HTTP cache from
WebViews in the host application's main process.

## Requirements

- Flutter 3.47.0 or later and Dart 3.13.4 or later.
- Android 9 (API 28) or later. The host application's `minSdk` must be at least 28.
- Only Android is supported.

## Getting started

Add the dependency to your `pubspec.yaml`:

```yaml
dependencies:
  game_webview_component: ^0.2.2
```

The plugin manifest automatically adds the `INTERNET` permission. Set the host
application's Android `minSdk` to 28 or higher, and enable
`uses-material-design: true` under `flutter` in its `pubspec.yaml` to display the
Material icons used by the default game page.

Select the entry point in the host's `main()` based on the initial route.
`MyApp` below represents your existing application widget:

```dart
import 'package:flutter/material.dart';
import 'package:game_webview_component/game_webview_component.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  final route = WidgetsBinding.instance.platformDispatcher.defaultRouteName;
  runApp(route == gameRouteName ? const GameApp() : const MyApp());
}
```

Open a game:

```dart
await GameWebViewComponent.open('https://example.com/game/index.html');
```

`open()` returns when the native launch request completes; it does not wait for
the game to load or close. The default page's back button and system back action
perform page cleanup before closing the game Activity. Calling
`GameWebViewComponent.close()` directly only requests that the native Activity
finish; it does not clean up the WebView.

## Prewarming

While the host application is in the foreground, you can request prewarming to
create a FlutterEngine in advance and attempt to initialize the WebView runtime
in the game process:

```dart
await GameWebViewComponent.prewarm();
```

`prewarm()` returns when the host-side native call returns, which does not mean
the game process has finished prewarming. Prewarming uses additional memory.
Startup time depends on the device, system WebView, and game resources.
If no cached prewarmed engine is available when opening a page, the Activity
creates a new engine.

Calling `prewarm()` manually is optional. The current implementation also
attempts to prewarm again automatically when the game Activity finishes
normally. There is currently no configuration to disable this automatic
prewarming.

## Integrating multiple processes

The plugin manifest merges its Activity, Service, and initialization Provider
into the host application. The host's `Application.onCreate()` also runs in the
game process. Check whether third-party SDKs support multiple processes, and
adjust their initialization logic for each process as needed. The WebView data
directory must be set before the game process first uses WebView.

Storage isolation applies between the host's main process and the game process.
Game pages in the game process still share the same data directory. Closing a
page does not clear cookies, LocalStorage, or HTTP cache.

The component accepts HTTP and HTTPS URLs. It does not enforce HTTPS or rewrite
URLs. Loading HTTP content depends on the host's Android network security
configuration. The example application allows cleartext traffic for local
debugging.

## Page behavior and interaction

- The default page displays the initial URL's host, a back button, WebView page
  loading progress, and errors. A finished page load does not mean Unity or
  other game resources are ready; the component does not detect game readiness.
- The default entry point validates game URLs and accepts only HTTP/HTTPS URLs
  with a host. Navigation callbacks block other schemes, except the internal
  navigation to `about:blank` during cleanup.
- When the default page closes, it attempts to call `window.unloadUnity()` if
  the page provides it, waits for a bounded period, then attempts to navigate to
  `about:blank` before requesting that the Activity finish. Cleanup errors or
  timeouts do not prevent closing.
- Messages received through `MessageFromUnityWebGL` and console messages are
  stored in memory, with up to 30 entries of at most 500 characters each. The
  built-in channel only records logs; it does not parse game commands or forward
  messages to the host's main process. Logs redact some token parameters and
  JWT-formatted text and are not written to log files by this component. These
  rules do not cover all sensitive data; do not send credentials or other
  sensitive information to the logs.

## WebGL audio

Before loading the game URL, `GameWebViewCore.initialize()` already configures
Android WebView with:

```dart
await androidController.setMediaPlaybackRequiresUserGesture(false);
```

This snippet shows a setting applied internally; you do not need to copy it.
When using the default `GameApp` / `GameWebViewPage`, or using `GameWebViewCore`
and calling `initialize()`, you do not need to configure this autoplay option
again in the host.

This setting removes Android WebView's user gesture requirement for media
playback. The component does not call the game's `AudioContext.resume()` or
change its volume, mute state, or audio startup logic. Whether audio plays
still depends on the game's implementation and the device's system WebView;
automatic audio playback is not guaranteed for every WebGL game. If you create
your own WebViewController and bypass `GameWebViewCore`, configure media
playback yourself.

## Custom pages and JavaScript

Custom Flutter pages can use `GameWebViewCore` for loading, logging, and cleanup,
with `GameWebViewPage` as a UI reference. State changes are reported through
`onChanged`; log updates are reported through `onLogChanged`.

The dedicated process is provided by the native Activity launched by `open()`.
Using `GameWebViewPage` or `GameWebViewCore` directly in a host page does not
automatically create a separate process. To replace the native launch page,
subclass `GameWebViewActivity`, override `getInitialRoute()`, declare that
Activity with the game process in the host manifest, and launch it from host
native code. The default `open()` always launches the Activity provided by this
component.

For JavaScript/Dart interaction, use `WebViewController.addJavaScriptChannel`,
`runJavaScript`, and `runJavaScriptReturningResult`.

## Example

```powershell
cd example
flutter pub get
flutter run
```

Enter a game URL and tap the open-game button. See
[example/lib/main.dart](example/lib/main.dart) for the complete entry point.

## Development checks

```powershell
flutter analyze
flutter test
```

Game compatibility depends on the device's system WebView version and the
game's requirements for WebGL, WebAssembly, and other capabilities. Before
release, verify cold startup, prewarming, page closing, and loading failures on
target devices.

## License

[MIT](LICENSE). Copyright 2026 Tengfanmiao.
