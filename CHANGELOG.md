# Changelog

Sweetmelon core follows [Semantic Versioning](https://semver.org). An app
pins a core release in `sweetmelon.yaml` (`core: "2.4"`).

- **Patch** releases (`2.4.x`) only fix bugs. They never change behaviour, the
  JS bridge API or `sweetmelon.yaml`, so an app can take them safely.
- **Minor** releases (`2.5.0`) may add features and change generated output.
  An app moves to one on purpose, after reading this file.
- **Major** releases (`3.0.0`) may break the bridge or the config format.

Fixes for an older minor are made on its `release/x.y` branch and tagged there.

## [2.7.0]

A VPN and a shareable SOCKS5 proxy for the w2ray tunnel. One plugin, off unless
an app asks for it; apps that do not use it get no native code at all.

### Added
- **`w2rayTunnel`** (Android) connects the phone to a
  [w2ray](https://github.com/legionir/w2ray) tunnel server (WebSocket tunnel,
  `src/tunnel`):
  - a system-wide **VPN** through
    [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel) (vendored at
    commit 9b2c232, v2.19.1 + 6: 16 KB page-size builds, ICMP echo, mapped DNS),
    with split tunnelling (exclude or include apps), "bypass LAN", IPv6 leak
    protection, kill switch, automatic recovery and a restart on network changes;
  - **sharing**: a SOCKS5 listener on a port of your choice, so devices on your
    Wi-Fi or hotspot use the phone's connection to the server. Optional login,
    connection limit, refusal of loopback and private destinations,
    `mode: 'proxy'` for sharing without a VPN;
  - the client protocol of `tunnel-client.js` in Kotlin: own RFC 6455 client
    (TLS server name and `Host` header independent of the address, certificate
    check by name), tunnels kept ready so a new connection skips TLS, upgrade and
    password check, no retry after a wrong password (the server bans after five),
    backpressure both ways, DNS over TCP for UDP port 53.
  - Methods: `prepare`, `start`, `stop`, `status`, `logs`, `setShare`,
    `addresses`, `apps`, `appIcon`, `test`, `netInfo`, `openVpnSettings`; events
    `w2rayTunnel.state`, `.log`, `.stats`. See `lib/plugins/w2ray_tunnel/README.md`.
- `android/w2ray_tunnel`: the Gradle module behind the plugin. `settings.gradle.kts`
  includes it only when `w2ray_tunnel` is enabled in `sweetmelon.yaml`. The
  engine runs in plain JVM unit tests (`:w2ray_tunnel:testDebugUnitTest`).

### Also in 2.7.0: UDP, Worker exit, Cloudflare fallback (`w2rayTunnel`)
- **UDP flows**: with a w2ray server that supports it, UDP other than DNS (NTP, games, calls) is carried through the tunnel.
  One extra WebSocket is a UDP session (`{t:"udp"}` after `auth`); binary messages are frames with an 8-byte header
  (`TYPE FLAGS FLOWID LEN`, big endian) and the types OPEN / DATA / CLOSE / ERROR / RESET. A flow is
  `(association, app address, destination)`; flow ids never repeat. Everything is bounded (256 flows, write queue,
  datagrams waiting for the session); an older server is detected in 4 s and UDP then stays off for 5 minutes.
  TCP and DNS (UDP 53 as DNS over TCP) are unchanged. New setting `udpRelay` (default `true`).
- **`blockQuic`** (default `true`): QUIC (UDP 443) is answered with a Version Negotiation packet so a browser falls back
  to TCP at once instead of waiting on a silent drop. Turn it off to carry QUIC through the UDP flows.
- **`transport: "worker"`**: talk to a `ws-cf-tunnel` Cloudflare Worker directly (`Authorization: Bearer` + `X-Target`), no
  w2ray server. TCP only.
- **Cloudflare exit with fallback**: `fallback` (your w2ray server) is used for IP literals in Cloudflare's ranges and for
  destinations the Worker answers 502 for (remembered 10 minutes per host:port); `exit: "server"` ignores the Worker;
  `cloudflareFallback: false` turns the fallback off. A refused Worker token never falls back.

### Fixed (`w2rayTunnel`): a dead network path stayed undetected
- The UDP session WebSocket had no keepalive at all: after a half-open connection (carrier NAT timeout, silent IP
  change) the UDP relay stayed black until the VPN was restarted by hand. The engine now pings the UDP session too
  and resets it once the path is dead, so the next datagram builds a fresh session.
- TCP tunnels are measured with client pings from 20 s of silence (they are also the only keepalive of a Worker
  link, which never pings) and a tunnel to a w2ray server is closed after 60 s of silence instead of 90 s.
- Warm tunnels that went silent are no longer handed out to new connections (they used to stall one for a full
  connect timeout before the retry with a fresh tunnel).
- A renewed IPv4 address or a changed interface on the same network now also restarts the connections
  (`onLinkPropertiesChanged`); rotating temporary IPv6 addresses are ignored, they break nothing.

## [2.6.0]

AI on the device. Three plugins, off unless an app asks for them; the user
brings the models from their own files, nothing is downloaded by the core.

### Added
- **`modelManager`** keeps AI models in one folder of the app and imports them
  from the user's files: pick files or an archive (`.zip`, `.tar.gz`,
  `.tar.bz2`, `.tar.xz`), the plugin moves them in (instant, even for a
  multi-gigabyte model) and unpacks archives. `list`, `get`, `rename`,
  `remove`. Plugins that run models only open files inside that folder.
- **`llm`**: chat with a GGUF language model (llama.cpp through
  [llamadart](https://pub.dev/packages/llamadart)), with images when the model
  comes with a projector. The answer streams as `llm.token` events, then
  `llm.done`. Every sampling setting is a parameter: `temperature`, `topP`,
  `topK`, `minP`, `repeatPenalty`, `presencePenalty`, `maxTokens`, `seed`,
  `stop`, thinking budget; and load options: context size, threads, batch
  sizes, GPU layers, flash attention, KV cache type, mmap/mlock, chat template,
  RoPE.
- **`speechOffline`**: speech recognition (Whisper, SenseVoice, Paraformer,
  transducer) and speech synthesis (Piper/VITS, Kokoro) with
  [sherpa-onnx](https://pub.dev/packages/sherpa_onnx), in a worker isolate.
  Hold-to-talk: `startListening` / `stopListening` return the text. `speak`
  queues text, synthesises it while the previous one plays and plays it.
  Settings: language, task, threads, tail paddings, speaker, speed, noise
  scales, length scale, silence scale, volume.
- Contract tests (`test/unit/core`): the model store never leaves its folder
  (`..`, links), and the file-role detection for each model type.

### Changed
- Tests no longer hard-code the core minor (`core: "2.5"`), so a new minor
  does not break them.

## [2.5.3]

### Fixed
- **`simInfo` was always denied.** It requires the `phone` permission, which the
  permission provider did not know. `phone` (`READ_PHONE_STATE`) is mapped now.

### Added
- Contract tests (`test/unit/contract`): a plugin may not gate all of its
  methods behind a permission without being on a reviewed list, every declared
  permission must be one the provider can map, and the version in
  `core_version.dart`, `pubspec.yaml`, `sweetmelon.yaml`, the CHANGELOG and the
  documented `@v` pins must agree.

## [2.5.2]

`v2.5.1` was tagged by hand without a code change; this is the release that
carries the fixes below.

### Fixed
- **The hardware volume keys did nothing in every app.** `MainActivity`
  swallowed `KEYCODE_VOLUME_UP/DOWN` even when no one was listening. It now
  keeps them only while the `volume_buttons` plugin is listening.

## [2.5.0]

### Added
- **`fileSystem.browse`**: read-only listing of the device's shared storage
  (Music, Download, SD card), one folder per call, so an app can show a file
  manager. Needs the `storage` / `audio` permission, writes nothing.
- `audio` permission name for `NativeSDK.permission.*` (`READ_MEDIA_AUDIO`).

### Changed
- The WebView no longer allows pinch zoom (`enableZoom(false)`), so an app
  cannot open zoomed in or be zoomed by accident.

### Fixed
- **`audio.play` failed until the microphone was granted.** The plugin
  declared `microphone` as required for every call, so playback was rejected
  with "Permission microphone denied". Only `startRecording` needs it now.

## [2.4.2]

### Fixed
- **Audio plugin build.** `record` is now `^6.2.1` (was `^5.1.2`). With 5.x, pub
  paired `record_linux 0.7.2` with `record_platform_interface 1.6.0` and the
  Flutter compile failed (`RecordLinux` missing `startStream`).

## [2.4.0]

First versioned release.

### Added
- **Versioning.** `core:` key in `sweetmelon.yaml`; `validate`, `doctor` and
  `prepare` refuse a project built for another minor. `sweetmelon --version`
  prints the core version (`lib/core_version.dart`). The release workflow
  checks the tag against it and publishes this file's section as notes.
- **GitHub Action** (`uses: legionir/sweetmelon@v2.4.0`): builds an APK, AAB or
  unsigned iOS app from a `www` folder and a `sweetmelon.yaml`, with signing from
  repository secrets.
- `sweetmelon prepare`: injects `www`, selects plugins, sets package name, Dart
  package, app name and icon, then syncs. Idempotent.
- `sweetmelon detect` and `plugin_selection` (`mode: auto|manual`, `include`,
  `exclude`).
- `sweetmelon init` (new app folder) and `sweetmelon upgrade` (move to another
  core release).
- `project.dart_package` and `project.icon` in `sweetmelon.yaml`.
- Build workflow inputs: app name, and checkboxes for APK, AAB and iOS.

### Fixed
- `sync` after `rename --dart-package` no longer writes `package:sweetmelon/`
  imports into the service locator, and plugin imports are found under the
  renamed package.
