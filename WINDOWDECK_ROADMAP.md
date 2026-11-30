# WindowDeck

## Technical roadmap for building a second display between Windows 11 and the Steam Deck

Consolidation status (2026-09-10): the prototype's supported route is driver → CPU/libx264 → Steam Deck, and it is the default option of the host and the panel. Tests and historical routes are run through `windowdeck-host diag`; the native GPU route remains experimental and requires full validation on the Deck. The order of the pending work is in the [consolidation roadmap](windowdeck-roadmap-consolidacion.md), with the current decisions in [ADR 0016](docs/adr/0016-supported-video-routes.md) and [0017](docs/adr/0017-media-packaging.md). The goals of this roadmap are still requirements, not a list of features already delivered.

Update of 11 September: `windowdeck-launcher` implements the panel and process
management in Rust; the package opens `WindowDeck.exe`. Automated validation
covers opening, controls and closing. Full acceptance with the Deck, other DPI
scales and clean installation remain open; see
[ADR 0018](docs/adr/0018-rust-launcher.md).

Update of 12 September: the integrated player now receives video from the CPU
host. The user accepts the latency and the return of windows on stop. Unexpected
closing of the panel, removal of the monitor and reconnection are verified; see
[ADR 0019](docs/adr/0019-cpu-integrated-player.md) and `docs/testing.md`.
Cancelled UAC, other DPI scales, a prolonged session and clean installation are
still pending. The GPU route keeps its experimental status.

Update of 29 October: control and video travel over an authenticated Noise XX
channel; only paired devices, confirmed with a six-digit code on both screens,
get to negotiate video or activate the display. Revocation is available in the
panel and the CLI. Pending testing on Windows and on the Deck; it breaks
compatibility with 0.3.x. See
[ADR 0022](docs/adr/0022-pairing-and-encryption.md).

## 1. Project vision

WindowDeck will make it possible to use a Steam Deck's screen as a real secondary monitor for a Windows 11 PC.

Windows must detect an additional display, allow the desktop to be extended onto it and stream its image to an application running on SteamOS. The Steam Deck application will show the image full screen and, in later phases, will send touchscreen, mouse, keyboard and controller events back to the PC.

The main connection will be over the local network:

- Ethernet, preferably through the dock, for the lowest latency and greatest stability.
- Wi-Fi as a convenient option.
- The dock's HDMI port will not be used as an input because it is a video output.

```mermaid
flowchart LR
    Windows["Windows 11"] --> Display["Virtual monitor"]
    Display --> Host["Capture, encoding and sending"]
    Host --> Deck["Steam Deck: reception and display"]
    Deck --> Input["Touch input and controls"]
    Input --> Windows
```

## 2. Expected result

When opening WindowDeck:

1. The user starts `WindowDeck Host` on Windows.
2. They open `WindowDeck Client` on the Steam Deck.
3. The devices find each other on the local network or connect through a manually entered IP.
4. The user accepts the pairing.
5. Windows creates or activates a 1280 × 800 virtual monitor.
6. The desktop extends onto the Steam Deck.
7. The Deck presents the image full screen with low latency.
8. When the connection is closed, the virtual monitor disappears or is safely disabled.

## 3. Development principles

- Validate video streaming first; develop the virtual driver afterwards.
- Always keep a runnable and verifiable version.
- Separate capture, encoding, transport, decoding, rendering and input.
- Do not accumulate late frames: on a remote display it is better to drop a frame than to increase latency.
- Use hardware acceleration when available, but keep a software compatibility route.
- Avoid making the protocol depend on H.264 or on a specific implementation.
- Have resolution, refresh rate and codec negotiated according to the capabilities of both machines.
- Keep the user interface out of the driver.
- Document important decisions through ADRs in `docs/adr/`.
- Do not implement a custom video codec. System APIs or mature multimedia components will be used.

## 4. Scope of the first version

### Included in version 0.1

- Host compatible with Windows 11.
- Client compatible with SteamOS 3.
- Connection over a local network.
- Extended desktop mode.
- Base resolution of 1280 × 800.
- 60 FPS as the main target.
- H.264 as the first interoperable codec.
- Manual client selection and local pairing.
- Full screen on the Steam Deck.
- Visible and correctly positioned cursor.
- Recovery from a temporary disconnection.
- Local diagnostic log without sensitive data.

### Out of the initial scope

- Use over the Internet.
- Cloud services or user accounts.
- HDR.
- Audio.
- DRM or playback of protected content.
- macOS compatibility.
- General compatibility with Android, iOS or other receivers.
- Several simultaneous clients.
- 90 FPS for the Steam Deck OLED.
- Commercial installer and final driver signing.

These items may be added once the main flow is stable.

## 5. Proposed architecture

### 5.1 Windows components

#### `windowdeck-host`

User-space application or service responsible for:

- discovering and pairing clients;
- managing sessions;
- negotiating resolution, refresh rate, codec and bitrate;
- configuring the encoder;
- sending video;
- receiving client metrics;
- receiving input events;
- showing status, errors and settings.

Recommended language: Rust.

#### `windowdeck-capture`

Capture layer decoupled through a common interface:

```rust
pub trait FrameSource {
    fn capabilities(&self) -> FrameSourceCapabilities;
    fn start(&mut self, config: CaptureConfig) -> Result<(), CaptureError>;
    fn next_frame(&mut self) -> Result<CapturedFrame, CaptureError>;
    fn stop(&mut self) -> Result<(), CaptureError>;
}
```

Planned implementations:

- `WindowsGraphicsCaptureSource`: to validate the system by capturing an existing physical display.
- `DesktopDuplicationSource`: DXGI-based alternative for testing and comparison.
- `IndirectDisplaySource`: final source fed by the virtual monitor.
- `SyntheticFrameSource`: test pattern, colors, clock and frame counter.

Windows frames must stay on the GPU whenever possible to avoid costly GPU → CPU → GPU copies.

#### `windowdeck-encoder`

Responsibilities:

- convert the color format when necessary;
- encode H.264 with low latency;
- request keyframes;
- change the bitrate dynamically;
- expose timestamps and statistics;
- provide a software implementation for diagnostics.

Current implementation: FFmpeg/libx264 in the supported CPU route. The optional `windowdeck-media` library implements the D3D11 route and the AMF/NVENC encoders, pending full validation on the Steam Deck. The initial Media Foundation test is kept in `diag encode`; it is not the encoder of the supported route. See [ADR 0017](docs/adr/0017-media-packaging.md).

The abstraction must not expose Media Foundation-specific types outside the Windows module.

#### `windowdeck-virtual-display`

Indirect display driver based on UMDF and IddCx.

Responsibilities:

- register an indirect display adapter;
- report the connection and disconnection of the virtual monitor;
- announce compatible modes;
- receive the DirectX surfaces generated by Windows;
- deliver frames to the encoding pipeline or to a helper process;
- correctly handle mode changes, suspend and shutdown.

Initial modes:

- 1280 × 800 at 60 Hz.
- 1280 × 720 at 60 Hz for compatibility.
- 1920 × 1080 at 60 Hz as an experimental mode with rescaling.

The driver must start from Microsoft's official Indirect Display Driver sample. C++ is recommended for this small layer because the WDK and the IddCx samples are designed around C/C++. The rest of the project will remain in Rust.

The driver runs outside the interactive session. These options were considered for evaluating the IPC:

1. Encode inside the IDD component and send packets to the service.
2. Share D3D11 resources with the service through shared handles.
3. Copy frames to shared memory as a temporary implementation.

The CPU and D3D11 transfer prototypes are recorded in [ADR 0011](docs/adr/0011-driver-frame-transfer-probe.md) and [0012](docs/adr/0012-shared-d3d11-frame-probe.md). The CPU route works with the real driver; both complete pipelines must still be compared before settling the final IPC. Encoding stays in the host. The third option is a historical alternative, not a requirement to introduce an encoder into the driver now.

#### `windowdeck-input-windows`

Future component to convert remote events into Windows input:

- absolute mouse relative to the virtual monitor;
- left and right click;
- wheel and basic gestures;
- keyboard;
- touchscreen;
- Steam Deck controls.

The first implementation may use `SendInput` for mouse and keyboard. Touch and gamepad emulation will be evaluated separately because it may require additional APIs or drivers.

### 5.2 SteamOS components

#### `windowdeck-client`

Rust application that can be run in desktop mode and, later, from Game Mode.

Responsibilities:

- discover the host;
- perform the pairing;
- negotiate capabilities;
- receive video packets;
- manage a minimal jitter buffer;
- decode in hardware when available;
- present frames full screen;
- measure latency, loss, FPS and dropped frames;
- capture input and send it to the host;
- keep the screen on during a session.

#### Decoding

Recommended initial route:

- H.264.
- GStreamer or FFmpeg/libav to speed up the first prototype.
- VA-API as the hardware decoding route on the Steam Deck's AMD APU.
- Software decoding as a fallback.

The application must detect capabilities at runtime. It must not assume that a specific plugin is installed without checking.

#### Presentation

- Create a borderless window.
- Show full screen without scaling when the signal is 1280 × 800.
- Preserve the aspect ratio for other resolutions.
- Synchronize in a way that does not create a growing queue of frames.
- Offer a diagnostic overlay that can be toggled.

For the prototype, presentation may be delegated to GStreamer. Once streaming is stable, a custom window through `winit` and rendering with `wgpu`, Vulkan or an appropriate direct integration will be evaluated.

### 5.3 Shared code

#### `windowdeck-protocol`

Rust library with no graphical interface or operating system dependencies.

It must contain:

- protocol version;
- discovery and pairing messages;
- capability negotiation;
- session configuration;
- frame and packet headers;
- input events;
- telemetry;
- serializable error codes;
- message compatibility tests.

#### `windowdeck-transport`

Abstraction of the communications channel:

```rust
pub trait SessionTransport {
    fn send_control(&mut self, message: ControlMessage) -> Result<(), TransportError>;
    fn send_video(&mut self, packet: VideoPacket) -> Result<(), TransportError>;
    fn receive_event(&mut self) -> Result<SessionEvent, TransportError>;
}
```

A simple reliable connection is allowed for the first prototype. Once video works, it will migrate to:

- a reliable channel for control, pairing and configuration;
- a low-latency channel for video;
- dropping of obsolete frames;
- sequences, timestamps and loss detection;
- keyframe requests when the client loses the reference;
- authenticated encryption.

QUIC is a suitable candidate because it allows reliable control and datagrams under the same encrypted session, but it must be validated against a simpler RTP/UDP implementation. The choice will be documented with real measurements, not just by preference.

## 6. Initial repository structure

```text
windowdeck/
├── Cargo.toml
├── LICENSE
├── README.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── crates/
│   ├── windowdeck-protocol/
│   ├── windowdeck-transport/
│   ├── windowdeck-host/
│   ├── windowdeck-client/
│   ├── windowdeck-capture/
│   └── windowdeck-diagnostics/
├── driver/
│   └── windows-idd/
├── packaging/
│   ├── windows/
│   └── flatpak/
├── docs/
│   ├── architecture.md
│   ├── protocol.md
│   ├── security.md
│   ├── testing.md
│   └── adr/
├── scripts/
└── tests/
    ├── protocol/
    └── integration/
```

It is not necessary to create all the empty crates on day one. They will be added when there is code that justifies the separation.

## 7. Minimum protocol

All messages must include a protocol version. Integers sent over the network will have a defined endianness, and length limits will be validated before allocating memory.

### Negotiation

The client announces:

- WindowDeck version;
- protocol version;
- accepted resolutions and refresh rates;
- supported codecs and profiles;
- hardware decoding capability;
- touch, mouse, keyboard and gamepad support;
- maximum packet size.

The host responds with a session configuration:

- random session identifier;
- resolution;
- FPS;
- codec, profile and level;
- initial bitrate;
- keyframe interval;
- color mode;
- enabled input capabilities.

### Video data

Each frame or fragment must include at least:

- session ID;
- frame number;
- fragment number and total fragments;
- monotonic capture timestamp;
- keyframe indicator;
- validated payload size.

The client must never wait indefinitely for an incomplete frame. When its deadline expires, it discards it and continues with the most recent decodable frame.

### Telemetry

Required measurements:

- FPS captured, encoded, received, decoded and displayed;
- capture and encoding time;
- estimated network time;
- decoding and presentation time;
- bitrate;
- loss and reordering;
- frames dropped by each stage;
- current and maximum queue length.

## 8. Basic security

Current status (2026-10-29): implemented are the encrypted and authenticated channel (Noise XX), pairing by comparing a six-digit code with commitment, two-minute expiry and three attempts, persistent per-device keys, revocation, and the check before `Hello`, validation and activation of the monitor. Keys and codes are not logged; only public fingerprints are. mDNS still does not prove identity: the key does. Pending: testing on Windows and on the Deck, encryption at rest of the private key, and remote input (nonexistent) disabled by default. See [ADR 0022](docs/adr/0022-pairing-and-encryption.md) and the [README](README.md#seguridad-actual).

Even though the first version only works on the local network, it must not accept anonymous connections without the user's knowledge.

- Automatic discovery only on the local network.
- Visual confirmation of the first pairing.
- Temporary code or comparison of a short code on both screens.
- Persistent per-device keys after accepting the pairing.
- Encrypted and authenticated transport.
- Ability to remove paired devices.
- Strict limits for sizes, resolutions, FPS and messages.
- No unbounded deserialization of data coming from the network.
- Do not log keys, pairing codes or screen content.
- Input injection will be disabled until the user enables it.

## 9. Roadmap by milestones

### Milestone 0 — Foundations and repository

Goal: have a base that compiles, is documented and can be verified.

Current status (2026-09-10): the workspace has CI for Windows and Linux, both with the base configuration and with native multimedia, and Flatpak packaging. The badges are in the README. The last commit published before this consolidation, `ae6fcb6`, passed [CI](https://github.com/ik3rurru/WindowDeck/actions/runs/34506074142) and [Flatpak](https://github.com/ik3rurru/WindowDeck/actions/runs/34506074101). Each new change must pass its own checks; these jobs do not replace tests of the driver and of the physical Deck.

Tasks:

- Initialize the Git repository and Cargo workspace.
- Choose a license: initial recommendation `MIT OR Apache-2.0`.
- Create `README.md`, `ROADMAP.md` and `CONTRIBUTING.md`.
- Configure formatting, lints and tests.
- Add CI for Windows and Linux.
- Define common errors and structured logging.
- Create `windowdeck-protocol`.
- Create a small ADR about the scope of the MVP.

Acceptance criteria:

- `cargo fmt --check`, `cargo clippy` and `cargo test` pass.
- The workspace compiles on Windows and Linux.
- There are no circular dependencies between crates.
- The README clearly explains that the dock's HDMI port is not an input.

### Milestone 1 — Connection and test pattern

Goal: validate communication and presentation without introducing capture or codecs yet.

Tasks:

- Create a command-line host and client.
- Allow manual connection by IP and port.
- Implement a versioned handshake.
- Send a synthetic sequence of frames or an animated pattern.
- Draw the frame number and timestamp inside the pattern.
- Show the pattern in a window on the Steam Deck.
- Add a counter of FPS and lost frames.
- Bound all queues.

Acceptance criteria:

- The client connects, negotiates and disconnects cleanly.
- The pattern runs for 30 minutes without continued memory growth.
- Restarting either end does not leave the other one stuck.
- An incompatible protocol version produces an understandable error.

### Milestone 2 — Real Windows capture

Goal: stream an existing physical display before creating the virtual display.

Tasks:

- Implement `WindowsGraphicsCaptureSource`.
- Select a display from Windows.
- Obtain frames as D3D11 surfaces.
- Handle resolution changes and loss of the graphics device.
- Show the cursor.
- Add timestamps at capture time.
- Briefly compare Windows Graphics Capture and Desktop Duplication.

Acceptance criteria:

- The Deck shows a real Windows display.
- It captures 1280 × 800 or correctly rescales to that resolution.
- Resolution changes do not require restarting both processes.
- No uncompressed screen copy crosses the network in the milestone's final implementation.

### Milestone 3 — Low-latency video

Goal: achieve a usable experience at 1280 × 800 and 60 FPS.

Current status (2026-09-10): the supported route negotiates H.264/MPEG-TS over the same TCP connection as control, with CPU capture from the driver and FFmpeg/libx264. The profile is configured at 1280 × 800, 60 Hz and 16 Mbps; it does not imply 60 new frames per second. The queue keeps at most two chunks and tolerates a stall of up to 10 seconds with the previous FFplay-based client. The fix for the reconnection loop was validated on the Deck with sessions of 207 and 54 seconds and a 2-second client pause that preserved the session.

The CPU/WGC comparison of 2026-09-08 subjectively favored CPU, but it did not use identical content or measure absolute latency. The native route of `windowdeck-media`, with D3D11, conversion and a hardware encoder in the host, is implemented and has synthetic tests and CI; it is not yet validated end to end on the Deck.

Pending to close this milestone: measure absolute latency and prolonged stability, compare Wi-Fi and Ethernet, and validate the native client and pipeline. Measurements and their limits are kept in [docs/testing.md](docs/testing.md); the current commands are in [docs/development.md](docs/development.md).

Tasks:

- Integrate low-latency H.264.
- Enable hardware encoding when available.
- Integrate VA-API decoding on SteamOS.
- Add configurable bitrate.
- Implement keyframes and recovery after loss.
- Avoid B-frames and buffering aimed at conventional playback.
- Introduce pacing control and dropping of old frames.
- Create a performance overlay and logs.
- Measure Wi-Fi and Ethernet separately.

Initial performance targets, not contractual guarantees:

- 1280 × 800 at 60 FPS over Ethernet.
- Visible end-to-end latency below 80 ms on a stable local network.
- No growth of the video queue during a one-hour session.
- Recovery from a brief interruption in less than 3 seconds.
- Use of the hardware encoder and decoder verifiable in diagnostics.

If they are not met, preserve the measurements and profiles before optimizing.

Priority agreed on 5 September 2026: the current quality is kept and work moves on to the virtual monitor. Fine-tuning of latency and configurable quality options are postponed; this milestone's pending criteria are not considered met.

### Milestone 4 — Windows virtual monitor

Goal: turn the mirroring prototype into a real second monitor.

Current status (2026-09-10): the [x64 C++ driver](driver/windows-idd/README.md) 0.1.0.9 creates the virtual monitor during the session and delivers frames to the host through the CPU route. The panel starts the elevated broker and the host with `--driver-h264`; running the host without arguments selects the same route. The WGC variants are kept under `diag`. This consolidation does not change the DLL or require reinstalling the driver.

With the previous Deck client, the following have been verified: activation and removal of the monitor, closing of the client and the host, recovery from disconnections, and documented suspend and lock tests. There are also CPU and D3D11 transfer probes; their figures do not amount to a validation of the complete GPU video path. The history and intermediate incidents are kept in [docs/testing.md](docs/testing.md) and [docs/continuation.md](docs/continuation.md).

The milestone remains open: the IPC is settled on CPU frames in [ADR 0023](docs/adr/0023-cpu-frame-ipc.md); still missing are user switching and multi-GPU tests, consolidation of the broker, and the driver's signing and distributable installation. The encoder stays in the host according to [ADR 0017](docs/adr/0017-media-packaging.md).

Tasks:

- Install the Windows Driver Kit in the Windows development environment.
- Build and run the official IddCx sample in test mode.
- Create the `WindowDeck Display` adapter and monitor.
- Announce 1280 × 800 at 60 Hz.
- Implement controlled connection and disconnection.
- Compare the complete CPU and D3D11 routes, with encoding in the host, and close the IPC decision through an ADR.
- Integrate the frame flow with the encoder.
- Handle suspend, lock, user switching and host restart.
- Document safe installation and uninstallation.

Acceptance criteria:

- The Windows settings panel shows a second monitor.
- The user can choose `Extend these displays`.
- A window can be dragged from the main monitor to the Deck.
- Disconnecting the Deck does not leave windows permanently inaccessible.
- The driver can be removed using the documented procedure.
- Client failures do not freeze or restart the Windows desktop.

Important risk: to distribute the driver outside a development environment, signing, packaging and Microsoft's current requirements will have to be studied. This must not block the prototype in test mode.

### Milestone 5 — Input from the Steam Deck

Goal: make the secondary display interactive as well.

Implementation order:

1. Absolute mouse movement.
2. Primary and secondary click.
3. Wheel and trackpad.
4. Keyboard.
5. Touchscreen.
6. Gamepad and back buttons.

Tasks:

- Create versioned input messages.
- Transform coordinates taking scaling and orientation into account.
- Add a visible switch to enable remote input.
- Stop injection immediately when authentication or the session is lost.
- Limit the event rate.
- Test multi-monitor setups and Windows scaling at 100%, 125% and 150%.

Acceptance criteria:

- The touch or pointer acts on the equivalent point of the virtual monitor.
- No events are generated after the session is closed.
- The user can disable input without closing the video.
- An incorrect resolution cannot send out-of-bounds coordinates.

### Milestone 6 — User experience

Goal: remove technical configuration from everyday use.

Tasks:

- Local discovery through mDNS or an equivalent mechanism.
- Graphical pairing.
- Remember authorized devices.
- Quality selector: saver, balanced and quality.
- Resolution and refresh rate selector.
- Start and stop of the virtual monitor.
- Optional automatic reconnection.
- System tray on Windows.
- Controller-friendly interface on the Steam Deck.
- Clear messages for firewall, unavailable encoder and missing driver.

Acceptance criteria:

- After the initial installation, a session can be started with two actions or fewer.
- Common errors indicate a specific action to resolve them.
- Advanced configuration does not get in the way of the main flow.

### Milestone 7 — Packaging and first release

Goal: publish a reproducible version for external testing.

Current status (2026-09-10): CI generates the Flatpak, and there is a script to create the Windows ZIP with executables, FFmpeg, native libraries, licenses, hashes and sources. The ZIP prepares its own multimedia environment and does not require a globally installed FFmpeg. Still pending are the test on a clean Windows, the driver's installer and distribution, updates, and the first release aimed at external users. [ADR 0017](docs/adr/0017-media-packaging.md) describes the boundary between the existing packaging and that pending work.

Tasks:

- Windows installer for the application and driver.
- Flatpak package for SteamOS.
- Instructions for adding WindowDeck to Steam.
- Verifiable manual updates; postpone an automatic updater.
- Reproducible builds when feasible.
- Checksums and release notes.
- Vulnerability reporting policy.
- Issue templates and a guide for obtaining logs.
- Clean installation and update tests.

Acceptance criteria:

- A new user can install both ends by following the README.
- Uninstalling restores the system and removes the virtual monitor.
- The release includes artifacts, checksums, a changelog and known limitations.

## 10. Backlog after version 0.1

- 90 FPS for the Steam Deck OLED.
- HEVC and AV1 depending on the capabilities of both ends.
- Optional audio.
- Portrait orientation.
- Pen and pressure if the receiving device supports it.
- Per-application profiles.
- Dynamic bitrate and resolution changes.
- Several virtual monitors.
- Other Linux clients.
- USB cable with a direct network, if the USB behavior of both machines reliably allows it.
- Deeper integration with Game Mode.
- Internet channel through an optional relay, only after a specific security design.

## 11. Hardware alternative

WindowDeck may document, but will not initially have to implement, a route through a capture card:

```text
PC HDMI → capture card HDMI input → dock USB → Steam Deck
```

In this mode:

- Windows normally sees the capture card as a physical display.
- SteamOS receives video through UVC/V4L2.
- The client application can show it.
- Resolution and latency depend on the capture card.
- Touch input will still need a return channel.

Do not confuse this route with connecting the PC's HDMI directly to the dock's HDMI; both ports are outputs.

## 12. Testing strategy

### Unit

- protocol serialization and deserialization;
- limit validation;
- capability negotiation;
- fragmentation and reassembly;
- coordinate transformation;
- queue control and frame dropping;
- session state machines.

### Integration

- local host and client with a synthetic source;
- simulated loss, duplication and reordering;
- disconnection during handshake, video and input;
- incompatible protocol versions;
- unavailable encoder or decoder;
- resolution change during a session.

### Real hardware

- Windows 11 with AMD, NVIDIA and Intel GPUs, subject to availability.
- Steam Deck LCD at 60 Hz.
- Steam Deck OLED at 60 Hz and later 90 Hz.
- Ethernet through the dock.
- Wi-Fi 5, 6 and 6E when hardware is available.
- desktop mode and Game Mode.

### Latency measurement

Do not estimate latency solely from the logs of two different clocks. For an end-to-end measurement, a high-speed recording showing both the original monitor and the Steam Deck with a visual counter will be used initially. Clock synchronization and detailed telemetry may be added later.

## 13. Main risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Complexity and signing of the Windows driver | High | Postpone the driver until streaming is validated; use test mode during development. |
| Unnecessary GPU/CPU copies | High | Design frames with explicit ownership and measure every transfer. |
| Latency accumulated by queues | High | Bounded queues, timestamps and a policy of dropping what is old. |
| Differences between GPUs and encoders | High | Encoder abstraction, capability detection and fallback. |
| Multimedia plugins missing on SteamOS | Medium | Check at startup and a Flatpak package with controlled dependencies. |
| Changes to read-only SteamOS | Medium | Do not modify the base system; distribute through Flatpak or a self-contained package. |
| Loss or jitter on Wi-Fi | Medium | Adaptive bitrate, requestable keyframes and preference for Ethernet. |
| Attack surface through network and input | High | Pairing, encryption, strict validation and input that can be disabled. |
| Protected or DRM content shown as black | Medium | Declare it out of scope and do not attempt to circumvent protections. |

## 14. Definition of done for version 0.1

WindowDeck 0.1 will be done when:

- Windows 11 detects `WindowDeck Display` as a second monitor.
- The desktop can be extended at 1280 × 800 and 60 Hz.
- The Steam Deck shows that display for one hour without progressive degradation.
- The connection works over Ethernet and over local Wi-Fi.
- A brief interruption can be recovered from without restarting Windows.
- There are enough logs to identify at which stage performance is lost.
- The user can authorize, revoke and disconnect clients.
- Installation and uninstallation are documented.
- Automated tests and lints pass.
- Known limitations are published.

## 15. First block of work

Development must start exclusively with Milestone 0 and the minimal part of Milestone 1. It must not start on the IddCx driver or real capture yet.

### Deliverables of the first iteration

1. Initialize the Cargo workspace.
2. Create `windowdeck-protocol`, `windowdeck-host` and `windowdeck-client`.
3. Define the messages `Hello`, `Capabilities`, `SessionConfig`, `Start`, `Stop`, `Ping`, `Pong` and `Error`.
4. Implement serialization with explicit size limits.
5. Create a small, testable connection state machine.
6. Allow client and host to connect manually by IP.
7. Send a reduced-resolution test pattern with frame number and timestamp.
8. Show metrics in the console.
9. Add tests for valid, truncated, oversized and incompatible-version messages.
10. Document how to run both processes on two computers on the same network.

### Development constraints

- Present a brief plan before modifying files.
- Inspect the repository before creating structure.
- Implement small, verifiable changes.
- Run formatting, lints and tests at the end of each iteration.
- Do not hide errors with `unwrap()` in network paths or with external data.
- Do not introduce `unsafe` without isolating it, justifying it and adding tests around it.
- Do not add a dependency if the standard library solves the problem with comparable clarity.
- Do not optimize without first saving a reproducible measurement.
- Update the roadmap and the ADRs when an architectural decision changes.
- Do not claim SteamOS compatibility until the binary has been tested on a real Steam Deck.

## 16. Official starting references

- [Microsoft: Indirect Display Driver overview](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/indirect-display-driver-model-overview)
- [Microsoft: Windows Graphics Capture](https://learn.microsoft.com/en-us/windows/apps/develop/media-authoring-processing/screen-capture)
- [Microsoft: Desktop Duplication API](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/desktop-dup-api)
- [Valve: Steam Deck technical specifications](https://www.steamdeck.com/en/tech)
- [Valve: Steam Deck Docking Station](https://www.steamdeck.com/en/dock)

## 17. Summary of the correct sequence

```text
Basic connection
→ test pattern
→ physical display capture
→ low-latency H.264
→ real measurements
→ IddCx virtual monitor
→ touch input and controls
→ user experience
→ installers and release
```

The first goal is not to immediately build a complete replacement for Moonlight. It is to demonstrate a minimal, measurable and stable pipeline that turns a frame produced by Windows into a frame shown by the Steam Deck. The virtual monitor will only be added once that pipeline already works.

Status agreed on 2026-09-08: FPS optimization paused because the user accepts stable normal use. Continuous 60 FPS presentation has still not been certified with instruments. Do not start GPU integration without a new task; see docs/fps-pacing-review.md.
