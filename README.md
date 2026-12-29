# DuoTube Phase 1 Starter

This is a buildable native Android foundation for two APKs:
- Host: Android 6.0+ (minSdk 23), target API 33
- Controller: Android 4.2.2+ (minSdk 17), target API 28

No WebView or browser is included.

The Host button starts a foreground service and displays a persistent notification.
The Controller is a minimal native UI placeholder.

Important: This starter does not yet implement YouTube playback control, screen capture,
video encoding/streaming, TCP/UDP discovery, or remote touch injection. Those are later
phases and require explicit user consent and supported Android APIs.

GitHub Actions builds debug APKs and uploads them as workflow artifacts.
