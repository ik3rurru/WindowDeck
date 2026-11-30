# WindowDeck — Technical consolidation roadmap

## Goal

This document complements `WINDOWDECK_ROADMAP.md`. It adds no new functionality:
its goal is to reduce the current maintenance surface (duplicated experimental
routes, languages outside the workspace, pending architecture decisions) before
moving on to Milestones 5–7 of the original roadmap. It will be carried out in
small deliveries, coordinating the CLI, launcher and packaging changes that share
interfaces.

## Principles

- Do not delete code without first preserving its measurements and the
  corresponding ADR.
- Each consolidation reduces the active options; it does not multiply them.
- No task in this document should require touching the IddCx driver except
  block 3, which deals with it explicitly.
- Update `WINDOWDECK_ROADMAP.md` and the ADRs when a decision made here changes
  an earlier recommendation.

## Consolidation status — 12 September 2026 (block 4: 29 October)

| Block | Status |
| --- | --- |
| 1 | Implemented: CPU recommended, diagnostics under `diag`, historical references frozen and development guide. ADR 0016. |
| 2 | Implemented in Rust and packaged (ADR 0018). Integrated CPU video, latency and window return accepted on the Deck; unexpected close and reconnection verified (ADR 0019). Pending: cancelled UAC, other DPI scales and clean installation. |
| 3 | Decided on 3 November (ADR 0023): IPC through CPU frames; the D3D11 route is frozen as an experiment. Without the full A/B comparison on the Deck, a risk accepted in the ADR. |
| 4 | Implemented on 29 October (ADR 0022): Noise XX channel, code pairing, revocation and rejection tests. Pending acceptance on Windows and on the Deck. |
| 5 | Existing distribution alongside the executable and FFI integration documented in ADR 0017; clean installation pending. |
| 6 | Badges added and Windows/Linux matrix verified on the last published commit. |

The public reference before this consolidation is `ae6fcb6`: [CI](https://github.com/ik3rurru/WindowDeck/actions/runs/34506074142)
and [Flatpak](https://github.com/ik3rurru/WindowDeck/actions/runs/34506074101) completed
successfully. The results of each later change are checked on its own commit; an
earlier run does not validate new code.

---

## Block 1 — Prune experimental video routes

**Original reason:** capture, video and test flags coexisted at the root of the
CLI. The consolidation keeps `--driver-h264` as the supported route and
`--driver-native-h264` as an explicit experiment. Tests and historical references
move to `diag`; the migration table is in `docs/development.md`.

Tasks:

- [x] Confirm `--driver-h264` as the prototype's supported route and the panel's
  default, based on the CPU/WGC tests of 8 September and the stability tests of
  the 10th. The comparison does not yet decide between CPU and GPU as the final IPC.
- [x] Move one-off tests and historical references to `windowdeck-host diag`.
- [x] State in the README which route is recommended for a new user and which
  ones are for development only.
- [x] Freeze WGC, ddagrab and RGB332 as references, preserving code,
  measurements and ADRs. Update the test scripts with the new commands.

Acceptance criterion: a user reading the README for the first time arrives at a
single recommended command.

---

## Block 2 — Migrate `WindowDeck.vbs` to a Rust launcher

**Reason:** Microsoft plans to disable VBScript by default around 2027; its
[timeline](https://techcommunity.microsoft.com/blog/windows-itpro-blog/vbscript-deprecation-timelines-and-next-steps/4148301)
does not set a general early removal for 24H2/25H2. The logic was in
`scripts/WindowDeck.ps1`; the `.vbs` only opened it. Both were removed on 13
September while preparing the release; they are preserved in the Git history.

Tasks:

- [x] Create the `crates/windowdeck-launcher` crate (binary, not library).
- [x] Choose a GUI through a prototype covering startup, memory, DPI and closing.
  Evaluate `native-windows-gui` and `egui`/`eframe`; the current client uses SDL,
  so choosing egui is not assumed to unify the interface. NWG was chosen; local
  measurement at 96 DPI and scope of the evaluation in ADR 0018.
- [x] Replicate Iniciar (start), Detener (stop), Ver registros (view logs) and the
  states of the PowerShell panel, including elevation, errors, cancellation and
  cleanup of its own processes.
- [x] Build it as an `.exe` with its own icon.
- [x] Add the crate to `Cargo.toml` (`members`) and inherit
  `workspace.lints`.
- [x] Replace references to the `.vbs` in the README, `packaging/windows/README.md`,
  `scripts/package-windows.ps1` and shortcuts with the new binary.
- [x] Confirm start/UAC/connect/stop, unexpected close and reconnection with CPU
  video on the Deck. Latency and window return accepted on 12 September.
- [ ] Actually cancel UAC and test 150/200% scales.
- [x] Remove the PowerShell/VBS panel from the current sources and the
  distribution, as part of the cleanup requested on 13 September after accepting
  the cycle on the Deck.
- [ ] Validate the Rust package on a clean installation; the removal above does
  not prove this test.

Acceptance criterion: double-clicking the `.exe` reproduces the current PowerShell
panel exactly, and `cargo clippy --workspace` also covers the launcher.

---

## Block 3 — Decide the driver's final IPC

**Status:** closed by [ADR 0023](docs/adr/0023-cpu-frame-ipc.md). The CPU route is
kept and the shared D3D11 branch is closed without the A/B comparison on the Deck;
the ADR states when to reopen it.

**Reason:** it is the project's largest open risk according to the original
roadmap's own risk table, and it blocks any serious attempt to reduce latency
below what has already been measured.

Tasks:

- Close the A/B comparison between `--driver-h264` (CPU) and `--driver-native-h264`
  on the Deck. The ADR 0012 trial compared CPU sample reads, not the current full
  GPU route; record what changes in the encoder and player.
- Document the decision in an ADR with the next free number that replaces the
  "provisional" status of ADRs 0011/0012.
- If the CPU route is kept, explicitly close the shared D3D11 research branch in
  the roadmap instead of leaving it open.
- Keep the encoder outside the IDD. Moving it into the driver would be a separate
  decision, conditional on evidence and justification; it is not a requirement for
  choosing the IPC.

Acceptance criterion: there is an IPC decision backed by measurements and recovery
on real hardware. Signing, service, user switching and any other Milestone 4
acceptance not yet verified remain explicitly open.

---

## Block 4 — Real security, not just documented

**Reason:** Section 8 of the original roadmap describes pairing and encryption as
a v0.1 requirement, but the current flow documented in the README already
describes the manual or discovered TCP connection and the current absence of
authentication and encryption. Accurate documentation does not replace
implementing them.

Tasks:

- [x] Design pairing with a short code cryptographically bound to the session,
  expiry, attempt limits and identity confirmation.
  Six-digit code derived from the Noise hash with a client commitment, 120 seconds,
  three attempts per start and confirmation on both screens.
- [x] Add authenticated encryption to the entire TCP connection, which today
  carries control and video. Document TLS/Noise and the transition of old clients
  without silent downgrade. Authenticate before activating the monitor.
  Noise XX; 0.3.x ends are rejected with a message, with no cleartext mode.
- [x] Complete the limits and field validation in every message that already
  arrives from the network, with a test for each truncated or oversized message
  case (this was already planned in the original Milestones 0/1; the point here is
  to confirm that real test coverage exists, not just the intention). It covers
  every message type, the encrypted records and the negotiation.
- [ ] Accept the pair/reconnect/revoke cycle on Windows and on the Deck.
- [x] State explicitly in the README which parts of Section 8 are already
  implemented and which are still pending, so as not to give a false sense of
  security to anyone trying it outside a trusted network.

Acceptance criterion: control and video travel over an authenticated and encrypted
connection; an unpaired device cannot activate the monitor. There are tests for the
rejection of invalid messages and for the pairing and revocation cycle. The README
describes the implemented guarantees and any remaining limits.

---

## Block 5 — Reduce the hard dependency on external FFmpeg

**Status:** the Windows package already contains FFmpeg/FFplay and DLLs, and the
panel prepares the private PATH of its child processes. The Steam Deck uses the
Flatpak runtime. `windowdeck-media` already implements the optional FFI
integration.

Tasks:

- [x] Document the existing FFI integration in ADR 0017 and keep it as the only
  native boundary, without adding duplicate bindings.
- [x] Distribute FFmpeg alongside the binary, with versions, hashes and licenses.
- [ ] Validate the package on a Windows system without FFmpeg or Rust previously
  installed, with a real connection and shutdown, and complete the Milestone 7
  installer.
- Do not block the rest of the roadmap on this block; it is a packaging
  optimization, not an architectural one.

Acceptance criterion: a new user does not need to know what FFmpeg is or touch
environment variables to run the host.

---

## Block 6 — CI visibility

**Status:** CI already runs formatting, Clippy and tests on Windows/Linux, plus a
native matrix and the Flatpak workflow. The public runs linked at the beginning
were verified; what was missing was making them visible from the README.

Tasks:

- [x] Add the CI and Flatpak badges to the README.
- [x] Confirm they run on Windows and Linux, as Milestone 0 requires.
- If the `windowdeck-launcher` from Block 2 is added, include it in the CI matrix
  like the rest of the crates.

Acceptance criterion: Milestone 0's acceptance criterion
("`cargo fmt --check`, `cargo clippy` and `cargo test` pass") can be verified by
any visitor to the repo without cloning anything.

---

## Recommended order

```
Block 6 + actual state of 5 (existing documentation and distribution)
→ Block 1 (CLI and supported CPU route)
→ Block 2 (Rust launcher on top of the consolidated CLI)
→ Block 4 (security, before inviting anyone from outside your network)
→ Block 3 (final driver IPC, the most expensive)
→ Rest of Block 5 (clean installation and Milestone 7 installer)
```

Consolidating the CLI first avoids migrating its flags twice when implementing the
launcher. Blocks 3 and 4 require validation on real hardware; they will be tested
separately to clearly identify the source of any regression.
