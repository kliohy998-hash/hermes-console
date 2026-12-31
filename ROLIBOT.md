# RoliBot (from Hermes Console)

This repository is a fork of https://github.com/xP3ta/hermes-console
(upstream commit 4fb32bca7a792bc6d7ec5e6192bca7d9b291ea78, version 1.5.0),
renamed visibly to RoliBot at the request of the person who will use it
on their own phone. It is a personal-use build, kept separate from the
upstream app.

## What changed (visible only)
- App label (launcher, notifications, shortcuts context): "Console" -> "RoliBot"
  (main flavor) and "Console QA" -> "RoliBot QA" (qa flavor).
- Every user-visible "Hermes Console" string in lib/ and android/ -> "RoliBot",
  and standalone app-name "Console" literals -> "RoliBot".
- Sentence-form app name "Console" in localization, notification, OAuth-callback
  and launcher-widget strings -> "RoliBot". The server protocol/feature names
  "Console Agents" and "Console Code" (and the X-Console-Agents-Ticket header)
  were deliberately kept, as they name the gateway-side plugin protocol.
- Android res strings that named the app (voice notification titles, rich
  notification brand, widget setup/ask labels, shortcut long label): "Hermes" -> "RoliBot".
- applicationId: dev.xpetalab.hermesconsole -> com.rolibot.hermesconsole
  (qa flavor keeps its .qa suffix on the new id), so RoliBot installs beside
  the original. The new_session_target_package strings match the new id.
- pubspec description now starts with "RoliBot —".
- Companion pet.json author metadata: "Hermes Console team" -> "RoliBot team".

## What deliberately did NOT change (internal identifiers)
- Kotlin namespace/package com.hermesagent.hermes_android and class names.
- Intent action strings dev.xpetalab.hermesconsole.* (used consistently by
  the manifest, Kotlin services and Dart; changing them would break the app).
- Deep-link scheme hermes://pair (and plugin/skill hosts): protocol identifier
  used by the Hermes Gateway/Desktop pairing links.
- pubspec package name hermes_android (Dart imports).
- The Play Store link in install_source.dart still points at the upstream listing.
- Launcher icon artwork (upstream icon kept).

## Runtime requirement (unchanged from upstream)
RoliBot is a client for a self-hosted Hermes Gateway API Server (voice, bots
and rooms run there). On the phone alone it opens and asks for the gateway
connection/pairing; no AI answers without an adult configuring the gateway
URL/token on the device. No key, token or account is embedded in this build.

## License
GPL-3.0-only, exactly as upstream (see LICENSE and NOTICE, preserved
unchanged). Third-party notices in THIRD_PARTY_NOTICES.md are preserved.
This rename grants no trademark rights in the original names or artwork.

## Build
.github/workflows/build-rolibot-apk.yml builds a debug-signed, arm64-only APK
(flutter build apk --debug --flavor full --target-platform android-arm64)
with Flutter 3.47.1 stable, matching upstream's pinned toolchain.
