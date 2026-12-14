# tauri-plugin-system-theme

A Tauri plugin that applies your app's colour scheme at the system level, so every
native surface follows it — on Android and iOS including the window the system
paints *before* the webview exists.

That last part is the reason this plugin exists. A webview-side theme switch can
only take effect once the page has rendered, which leaves a flash of the wrong
background on every cold launch for anyone whose in-app choice differs from their
system theme.

## Platform Support

| Platform | Colour scheme | Bar icons |
|----------|---------------|-----------|
| Android (minSdk 26) | `UiModeManager.setApplicationNightMode` (API 31+), `AppCompatDelegate` below | Supported |
| iOS (13+) | `UIWindow.overrideUserInterfaceStyle` | Status bar supported; no navigation bar, and the home indicator picks its own contrast |
| Desktop  | `AppHandle::set_theme` | n/a |

The stored scheme is applied on its own — there is nothing to call at startup,
and no Kotlin or Swift wiring to add — but how early depends on the platform:

- **Android 12+ (API 31+)** persists the scheme *in the system*, which is what
  lets it theme the starting window before the process runs.
- **Android below API 31** cannot do that. A content provider this library
  declares in its own manifest re-applies the scheme before
  `Application.onCreate`, so every activity is themed and only the starting
  window itself is not.
- **iOS** applies a copy mirrored in `UserDefaults` when the plugin is
  initialised, before Tauri creates any window, and again when the webview
  loads.
- **Desktop** applies it once the webview is ready, so the window's first frames
  may still show the system theme.

The stored preference itself lives in `system-theme.json` under the app's local
data directory, which is what `colorSchemePreference()` reads.

Two known limits:

- **Linux** treats `set_theme(None)` as "light" rather than "drop the override"
  (tao's `WindowRequest::SetTheme`), so `system` falls back to the theme the app
  launched with and cannot track later changes to the system theme.
- **iOS** resolves its launch storyboard before the app runs, and unlike Android
  there is no per-app persisted override that reaches it.

## Installation

### Rust

```toml
[dependencies]
tauri-plugin-system-theme = { git = "https://github.com/dash-chat/tauri-plugin-system-theme", rev = "<commit>" }
```

```rust
builder = builder.plugin(tauri_plugin_system_theme::init());
```

On mobile, `SystemThemeExt` (`app.system_theme()`) exposes the native calls to
Rust. They bypass the stored preference and emit no event, so prefer the
commands below.

### JavaScript

The package is not published to npm; install it from git, pinned to a commit:

```
pnpm add github:dash-chat/tauri-plugin-system-theme#<commit>
```

Its `dist/` is built by a `prepare` script on install, so pnpm 10+ must be
allowed to run it, in `pnpm-workspace.yaml`:

```yaml
allowBuilds:
  tauri-plugin-system-theme@https://codeload.github.com/dash-chat/tauri-plugin-system-theme/tar.gz/<commit>: true
```

`signalium` is a **peer** dependency: the reactive exports below must share the
consumer's instance, or reads will not track.

### Capabilities

Add the permission to a capabilities file that covers every platform:

```json
{ "permissions": ["system-theme:default"] }
```

`default` allows all three commands. Each also has its own
`system-theme:allow-…`/`deny-…` permission (`get-color-scheme-preference`,
`set-color-scheme-preference`, `override-system-bars-color-scheme`).

## Host contract

The plugin controls the *native* surfaces. Four things it cannot do for you —
miss any one and you still get a flash:

**1. Make the webview transparent on Android**, so the native window shows
through until the page paints. In `tauri.android.conf.json`:

```json
{ "app": { "windows": [{ "transparent": true }] } }
```

iOS needs nothing here: the webview stays opaque and paints its own base in the
applied scheme, over a window whose background is set to
`systemGroupedBackground`.

**2. Declare the colour scheme before your stylesheets**, or the webview paints a
white canvas before any CSS has parsed:

```html
<meta name="color-scheme" content="light dark" />
```

**3. Use a `DayNight` app theme** whose `windowBackground` is defined in both
`values/` and `values-night/` — that resource is what the system draws for the
starting window:

```xml
<style name="Theme.YourApp" parent="Theme.MaterialComponents.DayNight.NoActionBar">
    <item name="android:windowBackground">@color/app_background</item>
</style>
```

**4. List `uiMode` in your activity's `configChanges`**, otherwise Android
recreates the activity on a theme change and reloads the webview:

```xml
<activity android:configChanges="...|uiMode" />
```

The plugin follows a recreated activity — it sets up its bars and, on old
WebViews, its insets again — but the reload drops any active bars override.

On Android the plugin owns the system bars' look: it keeps the navigation bar
transparent with no contrast scrim (`navigationBarColor` and
`isNavigationBarContrastEnforced`), and sets the status and navigation bar icon
colour from the scheme. What shows behind the bars is your page's business.

Android WebViews older than M136 report the system bars as 0 in
`env(safe-area-inset-*)`. The plugin treats a WebView package whose major
version is below 136, or cannot be parsed, as old. There it pads the activity's
content view in from the system bars and display cutout instead of leaving it
edge-to-edge, and passes the webview zeroed insets, so `env(safe-area-inset-*)`
reads 0 whatever the WebView. `overrideSystemBarsColorScheme` then only clears
any override, since the bars sit over the themed window background.

## Usage

```typescript
import {
  type ColorScheme, // 'light' | 'dark'
  type ColorSchemePreference, // ColorScheme | 'system'
  colorScheme,
  colorSchemePreference,
  setColorSchemePreference,
  overrideSystemBarsColorScheme,
} from 'tauri-plugin-system-theme';

// The theme in effect: 'light' | 'dark', synchronous, correct on the first
// frame. Render from this.
const dark = colorScheme() === 'dark';

// The stored preference: 'light' | 'dark' | 'system'. A ReactivePromise, since
// it has to be fetched. For a UI that offers the choice.
const preference = await colorSchemePreference();

// Persisted, and applied to every native surface. Also clears any bars
// override on Android and iOS.
await setColorSchemePreference('dark');

// Transient: force the bar icons for an overlay whose background ignores the
// app theme (a lightbox, say). Never persisted; a no-op on desktop.
await overrideSystemBarsColorScheme('light');
await overrideSystemBarsColorScheme(null); // back to tracking the app theme
```

`'system'` clears the override rather than pinning a value, so the app follows
the device again — which is why `colorScheme()` can simply read the webview's
`prefers-color-scheme`: the native layer has already resolved the preference into
it. Tauri's own `theme()`/`onThemeChanged()` cannot serve that role, being async
and unsupported on mobile.

`setColorSchemePreference` emits `system-theme://changed` with the new
preference (`'light' | 'dark' | 'system'`) as payload, which keeps
`colorSchemePreference()` in step across windows. Changes to the OS theme emit
nothing; `colorScheme()` picks those up from the webview.

## License

MIT
