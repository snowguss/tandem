# Tandem — Android foundation

Tandem is an independent visual fork of KDE Connect Android. Preserve upstream copyright, license notices and protocol compatibility.

## Phase 1: baseline
- Build upstream without changing runtime code. Run lint and unit tests.
- Verify pairing, reconnect, file sharing, clipboard, remote input and media controls on a real Android device and upstream desktop.
- Keep master unchanged until the baseline is verified.

## Phase 2: identity and UI
- Audit hardcoded package identifiers, provider authorities, intents and shortcuts before changing applicationId to com.snowguss.tandem; keep Kotlin namespace initially.
- Use existing Material 3 Compose dependency and dynamic colors. Migrate incrementally from XML with ComposeView where appropriate.
- Preserve MainActivity permission, intent, fragment and lifecycle behavior.
- Migrate pairing/device list first, then device actions, then individual plugin screens.
- Preserve accessibility, translations, offline states, and tablet/TV layouts.

## Release gate
Debug APK must install alongside upstream, pass automated checks and real-device regression tests. Do not treat CI success as proof of protocol compatibility.

Upstream: https://invent.kde.org/network/kdeconnect-android/ — retain original COPYING and license notices.
