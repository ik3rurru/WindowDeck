# WindowDeck

[![CI](https://github.com/ik3rurru/WindowDeck/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ik3rurru/WindowDeck/actions/workflows/ci.yml)
[![Flatpak](https://github.com/ik3rurru/WindowDeck/actions/workflows/flatpak.yml/badge.svg?branch=main)](https://github.com/ik3rurru/WindowDeck/actions/workflows/flatpak.yml)

WindowDeck turns a Steam Deck into a second display for Windows 11 over the
local network. It can extend the desktop onto a 1280 × 800 virtual monitor at
60 Hz, created by its own user-mode Indirect Display Driver (IDD, based on
Microsoft's IndirectDisplay sample), or **mirror the main Windows screen without
a virtual driver**. In extend mode, the display is removed when the session ends.
The dock's HDMI port is an output, not an input.

The PC encodes H.264 and the Deck decodes it with VAAPI. Devices pair by
confirming a six-digit code on both screens, and the stream is encrypted
(Noise XX). There is no telemetry and no cloud: see the
[code signing and privacy policy](CODE_SIGNING.md).

**Recommended route: CPU frames from the driver → H.264/libx264 → Deck client.**
It is the route proven on the Deck and the one the control panel uses by default.
GPU encoding from the driver remains experimental until its full path has been
validated on that device. The configured 60 Hz does not guarantee 60 new images
per second.

> The app's interface and the documents under `docs/`, `driver/` and
> `packaging/` are still in Spanish. Interface labels are quoted here as they
> appear on screen, followed by their translation.

<a id="empezar"></a>

## Getting started

Download the Windows and Steam Deck packages from
[GitHub Releases](https://github.com/ik3rurru/WindowDeck/releases).

You need Windows 11, the full Windows package and the Flatpak client on the Deck,
both on a trusted LAN. The package includes FFmpeg and its DLLs; you do not need
to install them separately or change the PATH. To extend, you also need the
[WindowDeck test driver installed](driver/windows-idd/README.md).
The driver still uses a development signature; the application package does not
install it. Mirroring does not require it. Release signing:
[Code signing policy](CODE_SIGNING.md).

Free code signing provided by [SignPath.io](https://about.signpath.io/),
certificate by [SignPath Foundation](https://signpath.org/). Application
pending: until it is approved, releases are not signed.

1. Unzip the Windows package and open **`WindowDeck.exe`** without running it as
   administrator. Choose **Extender escritorio** (extend the desktop) or
   **Duplicar pantalla principal** (mirror the main screen), press **Iniciar**
   (start) and accept the permission prompt. When mirroring, it is only used to
   set up the network rules.
2. Open **WindowDeck** in the Steam Deck's desktop mode. Automatic discovery
   finds the PC; if it finds several, it lets you choose. The first time, the
   Deck and the Windows panel show the same six-digit code: check that it matches
   and confirm it on both. After that they connect without asking.
3. When extending, move a window to the Deck's desktop. When mirroring, you will
   see the PC's main screen with its aspect ratio preserved. The updated client
   chooses automatically based on its display, up to 2560 × 1440; on the built-in
   Deck screen a 16:9 source reaches 1280 × 720. Both ends need the local update
   to stream above that size.
   Close the client or press **Detener** (stop) on Windows to finish.
   Only extend mode removes the monitor and brings the windows back.

The panel shows the connection status and lets you open the logs. The host runs
without elevation. Details in [the launcher guide](docs/launcher.md).

The host negotiates video with the integrated player; `--ffplay` remains
available as a fallback player over MPEG-TS. On the Deck, extract the
`WindowDeck-0.4.1-steamdeck-x86_64.tar.gz` package and run in its folder:

```bash
bash install-steamdeck.sh
```

It installs the Flatpak and automatically creates the desktop shortcut and
`~/.local/bin/windowdeck`. In Steam, use **Add a Non-Steam Game** and select
**WindowDeck**, or browse to that executable; do not force Proton.
It will appear under **Non-Steam** in Game Mode. See the
[Steam Deck guide and format comparison](docs/steamdeck-distribution.md).
Video acceptance in Game Mode is still pending.

You can also open just `WindowDeck.flatpak` with Discover or install it
directly; this creates the menu entry. To add the desktop shortcut afterwards,
run `bash install-steamdeck.sh --shortcuts-only`.

```bash
flatpak install --user ./WindowDeck.flatpak
flatpak run io.github.ik3rurru.WindowDeck --fullscreen
```

If mDNS is not available, it accepts a manual address:
`flatpak run io.github.ik3rurru.WindowDeck PC_IP:48150 --fullscreen`.
The first connection to a PC shows the pairing code.
Closing the window with the X cancels reconnection; F11 toggles full screen and
Escape returns to windowed mode. The Windows panel and its process management are
written in Rust. The Windows shortcut is created with
`scripts/install-shortcut.ps1`.

For a TV, connect it before opening the client and allow Steam to use its native
resolution. The `--quality deck`, `--quality 1080p` and `--quality 1440p`
profiles let you limit mirroring manually; the default is `--quality auto`. The
host downscales with a bicubic filter and adapts the bitrate. Details and limits
in [image quality](docs/upscaling-quality.md).

<a id="seguridad-actual"></a>

## Current security

Since release 0.4.0 the connection is encrypted and requires pairing. Versions
0.3.x stream **without encryption or authentication** and cannot connect to
0.4.0: update the PC and the Deck at the same time.

Control and video travel **encrypted and authenticated** (Noise XX with X25519
and ChaCha20-Poly1305). Each PC and each Deck has its own key. The PC only serves
paired devices and checks this before negotiating video, testing the network or
activating the display. The Deck only requests video from paired PCs.

To pair, both screens show a six-digit code derived from the encrypted
connection, and the people at both ends must confirm it. An attacker on the
network trying to get in the middle guesses the code with a probability of 1 in a
million per attempt, and each attempt needs confirmation on both screens.
The request expires after two minutes; after three failed attempts the PC stops
accepting requests until you press Detener (stop) and Iniciar (start).

The panel lists the paired devices and lets you revoke them while the session is
stopped; so does `windowdeck-host devices`. On the Deck, use `--paired-hosts` and
`--forget-host`. Keys are stored in the user's data folder
(`%LOCALAPPDATA%\WindowDeck\security` and, on the Deck, the Flatpak's).

Limits: on Windows the private key is stored encrypted with DPAPI for your user;
on the Deck it is protected only by file permissions. A program running under
your account can use it in both cases. mDNS still announces the PC, and traffic
patterns reveal activity. 0.3.x clients and hosts cannot connect to this version:
update both ends. There are versioned messages, a 64 KiB limit per message,
validation of fragments and of every field, time and queue limits, and firewall
rules restricted to private networks and the local subnet. Remote mouse, keyboard
and touch input is not implemented yet. Design and guarantees in
[ADR 0022](docs/adr/0022-pairing-and-encryption.md).

## Development and checks

The [development guide](docs/development.md) explains how to build the package,
start the CPU route manually and run `windowdeck-host diag --help`.
Diagnostics and historical routes are kept there, with links to their
measurements. The old WGC routes for the virtual monitor and the RGB332
prototypes are frozen as references. Normal use relies on
`windowdeck-host --driver-h264` to extend or `windowdeck-host --mirror` to
mirror. The new mirroring uses WGC with GPU scaling; whether it improves load and
latency compared with extending has yet to be measured on the Deck.

```bash
cargo fmt --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
```

CI runs these checks on Windows and Linux, and a second matrix builds and tests
the native integration. The badges link to the public results.
Tests with a real driver and GPU are documented separately; CI does not replace
sessions with the Deck.

- [Tests and measurements, including the disconnection fix](docs/testing.md).
- [Multimedia integration and limits of version 0.2.0](docs/mejoras-implementadas.md).
- [Original roadmap](WINDOWDECK_ROADMAP.md) and [consolidation](windowdeck-roadmap-consolidacion.md).
- [Decision on supported routes](docs/adr/0016-supported-video-routes.md).
- [Decision on FFmpeg integration and distribution](docs/adr/0017-media-packaging.md).
- [Pairing and encrypted connection](docs/adr/0022-pairing-and-encryption.md).
- [Status for continuing development](docs/continuation.md).

## Licenses

WindowDeck's Rust code is distributed under MIT or Apache 2.0, at the user's
choice. The adaptation of the Microsoft sample in
[driver/windows-idd](driver/windows-idd/README.md) uses [MS-PL](driver/windows-idd/LICENSE).
The package keeps the licenses of its dependencies, including FFmpeg/libx264
GPLv3 and SDL. See the [distribution ADR](docs/adr/0017-media-packaging.md).
