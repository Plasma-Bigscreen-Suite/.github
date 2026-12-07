# Living Room Suite

**An independent, modular ecosystem for a Linux-powered living room.**

Inspired by the cohesive experience of Apple TV, built around [KDE Plasma Bigscreen](https://invent.kde.org/plasma/plasma-bigscreen), and designed to bring media, smart-home controls, voice assistance, remote navigation and ambient experiences together on a television.

[![Status: Work in progress](https://img.shields.io/badge/status-work%20in%20progress-orange)](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite) [![Platform: Linux](https://img.shields.io/badge/platform-Linux-555555)](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite) [![Desktop: Plasma 6](https://img.shields.io/badge/desktop-Plasma%206-1d99f3)](https://invent.kde.org/plasma/plasma-bigscreen) [![Home Assistant integration](https://img.shields.io/badge/integration-Home%20Assistant-41bdf5)](https://github.com/Plasma-Bigscreen-Suite/ha-bigscreen-bridge)

[Get started](#getting-started) · [Projects](#the-projects) · [Architecture](#how-it-fits-together) · [Testing](#testing-and-quality) · [Roadmap](#roadmap) · [Contributing](#community-and-contributing)

> **Early-stage, independent community project (not affiliated with or endorsed by KDE).** This is an independent effort, not an official KDE project or a replacement for Plasma Bigscreen. It is still under active development. The idea is to make useful components available to the community, with no expectation that KDE or its contributors adopt, support or maintain them.


**Naming transition:** Living Room Suite is the independent project name. The service names in the repository tables describe the intended public branding; existing GitHub URLs, package and command names, settings labels and installed services still use their original identifiers until a coordinated migration is completed. KDE Plasma Bigscreen remains the upstream platform, not the name of this project.

## Why this exists

I wanted a Linux television that feels like a television rather than a desktop computer connected to a large screen. Plasma Bigscreen provides the foundation for that experience. This suite explores the surrounding applications and services needed to make the living room feel more integrated: a remote that works across applications, media that can be controlled from Home Assistant, a voice assistant, unobtrusive notifications, camera feeds, and an ambient screen when nobody is watching.

The inspiration is Apple TV's consistency and simplicity, not an attempt to reproduce its proprietary software. The goal is a flexible, configurable, open ecosystem that can be used in pieces or together, while respecting the existing work in KDE and other upstream projects.

### What the suite aims to deliver

- **Remote-first interaction:** navigate from the couch using arrows, OK, Back and programmable buttons rather than a mouse and keyboard.
- **Media applications:** television-friendly interfaces for movies, series, music, YouTube and live TV.
- **Smart-home integration:** expose the television, available media controls, lights and other capabilities to Home Assistant.
- **System-wide experiences:** camera pop-ups, interactive overlays, fullscreen panels, voice feedback and ambient photography.
- **Interoperability:** shared interfaces so components can communicate without every application inventing its own protocol.
- **Maintainability:** versioned releases, compatibility testing, diagnostics, isolated tests and update mechanisms designed to recover from failed updates.
- **Choice:** install only what is useful to you; the entire suite is not a requirement.

## The projects

### Foundation and system services

| Repository | What it does | Why it is useful |
| --- | --- | --- |
| [**Living Room Suite**](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite) | Umbrella repository containing the installer, tested release matrix, interface contracts, diagnostics and shared test kit. | Gives users one entry point and developers a common interoperability standard. |
| [**Living Room Bridge**](https://github.com/Plasma-Bigscreen-Suite/bigscreen-bridge) | TV-side gateway for application launching, window tracking, typed deep links, playback control, media interruptions, discovery and authenticated Home Assistant communication. | Makes separate applications behave more like parts of one television system. |
| [**Living Room Remote**](https://github.com/Plasma-Bigscreen-Suite/bigscreen-remote) | Input daemon for USB air remotes, programmable buttons, application-aware mappings and HDMI-CEC control with compatible hardware. | Lets a single physical remote control apps, television volume, input switching and wake behavior. |
| [**Living Room Glance**](https://github.com/Plasma-Bigscreen-Suite/plasma-glance) | Overlay and fullscreen experience service for notifications, camera feeds, images, video and controls. | Makes information available without always leaving the app currently on screen. |
| [**Living Room Ambient**](https://github.com/Plasma-Bigscreen-Suite/plasma-ambient) | Idle-aware screensaver and photo frame with scenic photography, Immich integration, moving clock and music information. | Turns an idle TV into a useful display and reduces the need for static screen elements. |
| [**Living Room Assist**](https://github.com/Plasma-Bigscreen-Suite/plasma-assist) | Home Assistant Assist-powered voice assistant with button or wake-word activation, captions, spoken replies and visual feedback. | Enables hands-free or remote-triggered smart-home interaction from the television. |
| [**Living Room Bridge for Home Assistant**](https://github.com/Plasma-Bigscreen-Suite/ha-bigscreen-bridge) | HACS-distributed Home Assistant integration for the TV-side bridge. | Adds native entities, media browsing, supported controls, status and smart-home automation opportunities. |

### Media applications

| Repository | What it does | Why it is useful |
| --- | --- | --- |
| [**Stremio TV**](https://github.com/Plasma-Bigscreen-Suite/stremio-tv) | TV-first Stremio-compatible client using Qt WebEngine, a JavaScript interface and libmpv playback; supports add-ons, profiles, trailers, search and resume. | Brings a remote-friendly movie and series interface to Linux televisions. |
| [**Couchside**](https://github.com/Plasma-Bigscreen-Suite/couchside) | PySide6/QML Music Assistant client with a bundled Sendspin speaker, queue, synced lyrics, guest and party modes. | Makes the TV a music player and a Music Assistant speaker, even when the main UI is closed. |
| [**VacuumTube**](https://github.com/Plasma-Bigscreen-Suite/VacuumTube) | Fork of the upstream Electron-based YouTube Leanback wrapper with suite-specific control hooks and update tooling. | Brings YouTube's TV interface and bridge interoperability to the living room. |
| [**Flimmer integration / filmmer**](https://github.com/Plasma-Bigscreen-Suite/filmmer) | Fork/mirror of the upstream Qt/Kirigami live TV application, with bridge integration work. Supports M3U, XMLTV and TVHeadend through upstream Flimmer. | Provides a remote-friendly live television and electronic programme guide experience. |

**Upstream matters:** VacuumTube is based on [shy1132/VacuumTube](https://github.com/shy1132/VacuumTube), and Flimmer is maintained upstream at [jclsn/flimmer](https://github.com/jclsn/flimmer). The suite's role is to add or coordinate integration, not to claim ownership of their existing work. The umbrella installer targets upstream Flimmer rather than the `filmmer` fork, subject to upstream release availability.

## How it fits together

```mermaid
flowchart TD
    User[TV remote / user] --> Remote[Bigscreen Remote]
    Remote --> Apps[Media applications]
    Remote --> Assist[Plasma Assist]
    Remote --> Bridge[Bigscreen Bridge]
    HA[Home Assistant] <-->|Authenticated WebSocket| Bridge
    Bridge <-->|D-Bus / app control hooks| Apps
    Bridge <-->|D-Bus| Glance[Plasma Glance]
    Bridge <-->|D-Bus| Ambient[Plasma Ambient]
    Bridge <-->|D-Bus| Assist
    HA -->|Signed camera URLs| Glance
    Assist <-->|Voice pipeline| HA
    Immich[Immich / scenic sources] --> Ambient
    MA[Music Assistant] <-->|Music / Sendspin| Apps
    Suite[Suite installer and contract tests] -.-> Bridge
    Suite -.-> Remote
    Suite -.-> Glance
    Suite -.-> Ambient
    Suite -.-> Assist
    Suite -.-> Apps
```

*Conceptual architecture; arrows show representative relationships, not every implementation detail.*

### Separation of responsibilities

Bigscreen Bridge coordinates applications, system state and Home Assistant requests. KWin provides window and focus information; D-Bus provides local communication; MPRIS and application-specific hooks provide playback state and supported controls. VacuumTube uses a dedicated socket hook, with MPRIS signals assisting state tracking. Applications remain responsible for their own playback and user interfaces.

The bridge transports commands, state and events rather than acting as a central media server. Camera media can travel directly from Home Assistant to Glance using short-lived signed URLs. Assist communicates directly with Home Assistant's voice pipeline, while Ambient retrieves images from its configured sources and Couchside uses Music Assistant for music playback.

Glance is the shared overlay engine. Passive overlays are designed not to take keyboard focus; interactive fullscreen experiences can take focus. Playback interruptions are coordinated through the bridge, with ownership and receipts intended to help prevent an unrelated action from resuming or disrupting media incorrectly.

Shared contracts define how components expose capabilities, state, commands and refusals, including the local application hook (`Execute(s) -> s` and `StateChanged`). Developers can build compatible implementations without needing every other application installed.

Read the [architecture](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/architecture.md) and [interface contracts](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/contracts.md) for technical details.

## Example living-room experiences

| Scenario | Components involved |
| --- | --- |
| Use a physical remote to navigate a film, change TV volume, or wake the TV | Bigscreen Remote, media application, compatible HDMI-CEC hardware |
| Check a doorbell camera while watching television | Home Assistant, HA Bigscreen Bridge, Bigscreen Bridge, Plasma Glance |
| Ask the TV to turn off a smart light | Plasma Assist, Home Assistant Assist and a configured voice pipeline |
| Show family photos while music continues playing | Plasma Ambient, Immich, Couchside/Music Assistant |
| Start supported content or switch apps using a Home Assistant automation | HA Bigscreen Bridge, Bigscreen Bridge, supported application control hooks |
| Diagnose a missing service or a release mismatch | Suite CLI and component status/diagnostic interfaces |

These scenarios depend on the installed components, configuration, supported application capabilities and hardware. They are not claims that every device or automation has been tested end to end.

## Getting started

### Requirements

The primary target is a Linux TV PC running Plasma 6 / Plasma Bigscreen, particularly KWin on Wayland. The project's documented reference environment is KDE neon 24.04 with Plasma/KWin, Qt 6, LayerShellQt and PipeWire. Other distributions and architectures may work, but support varies by component and release.

- Suite bootstrap: `curl`, `sha256sum`, Python 3.12 or newer.
- System services: systemd user services, a working D-Bus session and the dependencies documented in each component.
- Native overlays: compatible Qt and LayerShellQt; building from source may require CMake, a compiler and development packages.
- Optional applications: Flatpak and the relevant runtimes/remotes.
- HDMI-CEC: compatible adapter, `cec-client`, input permissions and `/dev/uinput` access for the remote daemon.
- Optional integrations: Home Assistant (and HACS for its integration), Music Assistant, Immich, or live TV sources, depending on what you want to use.

### Install the core suite

Run on the television as the desktop user, **not as root**. Review the [installation instructions](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/install.md) and installer before running downloaded code.

```sh
curl -fsSL https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/releases/latest/download/get.sh | sh
```

This requests Bigscreen Bridge, Bigscreen Remote, Plasma Glance, Plasma Ambient, Plasma Assist and the `bigscreen-suite` management command. Any system-level prerequisites are reported separately rather than silently elevated.

### Include media applications

```sh
curl -fsSL https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/releases/latest/download/get.sh | sh -s -- --all
```

This requests the core plus the available supported media apps. Some apps need additional prerequisites or an upstream release; Home Assistant's integration is installed separately in Home Assistant.

### Select exactly what you want

```sh
# Core suite plus Stremio TV and Couchside
curl -fsSL https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/releases/latest/download/get.sh | sh -s -- --apps stremio-tv,couchside

# Only Glance and Assist
curl -fsSL https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/releases/latest/download/get.sh | sh -s -- --only glance,assist

# Disable automatic updates
curl -fsSL https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/releases/latest/download/get.sh | sh -s -- --no-auto-update
```

### After installation

```sh
bigscreen-suite status    # installed versions, service and update status
bigscreen-suite doctor    # known issues and suggested fixes
bigscreen-suite update    # request updates from installed components
```

Open the individual settings applications to configure Remote, Glance, Ambient and Assist. If you use Home Assistant, install [Living Room Bridge for Home Assistant](https://github.com/Plasma-Bigscreen-Suite/ha-bigscreen-bridge) through HACS and follow its discovery/pairing instructions. Set up Assist with `plasma-assist setup` and a compatible Home Assistant voice pipeline. Couchside and Immich also have their own configuration requirements.

**Remote warning:** Bigscreen Remote's documented installation disables Bigscreen's existing input handler to free the CEC adapter; this means built-in gamepad support is lost until the daemon is uninstalled. Review its [README](https://github.com/Plasma-Bigscreen-Suite/bigscreen-remote) before installing if you use a controller. Couchside currently documents x86_64 release support. VacuumTube requires a compatible system-wide Flathub installation for its bridge build.

## Dependencies, compatibility and recovery

The aim is not to make every component depend on every other component. Each project owns its own runtime and packaging, while the umbrella repository coordinates a tested combination.

| Mechanism | How it works |
| --- | --- |
| **Tested release matrix** | [`versions.toml`](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/versions.toml) records the release set used as the starting point for fresh installations. A daily workflow proposes newer sets after cross-repository checks pass. |
| **Component-owned installation** | The suite downloads the appropriate release installer or app package and delegates installation to the component's own tooling. |
| **Dependency handling** | Compatible prebuilt binaries, source builds where supported, per-user Python environments and Flatpak runtimes reduce conflicts. Missing system prerequisites are reported; not every dependency can be installed automatically. |
| **Artifact verification** | The documented installation flow uses HTTPS, release SHA-256 checksums, pinned artifact hashes and signed Flatpak repositories as applicable. Checksums are not a substitute for reviewing and trusting the bootstrap and source. |
| **Partial failures** | One component's installation failure does not prevent the suite from attempting the other selected components. The summary reports failures. |
| **Repair and diagnostics** | Re-running the installer can complete missing or failed installations and avoids replacing newer versions with older ones. `bigscreen-suite doctor` reports known issues with suggested remedies. |
| **Independent updates** | Core services have their own updaters and user timers. Applications follow their respective update paths; the suite manages selected release bundles such as Stremio TV. Automatic updating can be disabled. |
| **Health checks and rollback** | Core release updaters are designed to stage new versions, avoid switching while relevant services are busy, check the new version and restore the previous one when the check fails. Failed releases are remembered to avoid repeated attempts. |
| **Graceful degradation** | Where implemented, unavailable optional peers or hardware should disable only the associated functionality. For example, Remote is designed to leave the remote usable as a regular keyboard when its daemon or integration is unavailable. |

The compatibility matrix is **not** a permanent lock on all installed versions: independently updated services can advance beyond the fresh-install baseline. Status reporting exposes that difference. Automatic repair and rollback cover documented cases, not every possible operating-system, network or hardware failure.

See [installation](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/install.md) and [update behavior](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/updates.md).

## Testing and quality

Testing is an important part of this project, especially because independent services must continue working when another component changes. The suite uses several layers of verification rather than treating successful compilation as proof that a television experience works.

| Test level | Purpose |
| --- | --- |
| **Unit** | Exercise isolated functions and state transitions, including parsers, configuration, protocol handling and decision logic. |
| **Component** | Exercise a service, QML view, installer, application flow or adapter with controlled dependencies and realistic fixtures. |
| **Integration** | Exercise interactions between processes, services, native and web layers, Flatpak environments, or D-Bus endpoints as appropriate to the repository. |
| **Contract** | Verify that a running component implements the shared interface, including supported requests, responses, state and refusal behavior. |
| **Cross-repository** | Exercise shared scenarios involving multiple parts of the suite and check that proposed release combinations remain compatible. |
| **Real-device validation** | Verify hardware, compositor, remote and media behavior that isolated tests cannot fully reproduce. This remains an important area for community feedback. |

### Test areas by repository

The following summarizes existing test directories and named test areas, not a claim of exhaustive coverage or a passing result for every test.

| Project | Representative component and integration test areas |
| --- | --- |
| [Suite](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/tree/main/tests) | CLI, installer, fetch verification, diagnostics, self-updater, private buses, fake peers, contract checks; cross-repository scenarios for Ambient, Assist, Glance, Remote, cameras and interruptions. |
| [Living Room Bridge](https://github.com/Plasma-Bigscreen-Suite/bigscreen-bridge/tree/main/tests) | Application hooks, deep links, window/focus behavior, D-Bus edges, interruptions, diagnostics, installer, lighting and refusal paths. |
| [Living Room Remote](https://github.com/Plasma-Bigscreen-Suite/bigscreen-remote/tree/main/tests) | Input devices, CEC client, routing, KWin, sleep/wake, daemon, installer, D-Bus and real-bus tests. |
| [Living Room Glance](https://github.com/Plasma-Bigscreen-Suite/plasma-glance/tree/main/tests) | Camera, picture and video providers, HTTP fetch, overlays, rendering, controls, D-Bus, settings and updates. |
| [Living Room Ambient](https://github.com/Plasma-Bigscreen-Suite/plasma-ambient/tree/main/tests) | Idle and lock watchers, playback inhibition, Immich, HTTP, image cache, slideshow, D-Bus, settings and update paths. |
| [Living Room Assist](https://github.com/Plasma-Bigscreen-Suite/plasma-assist/tree/main/tests) | Recognition, PipeWire, Home Assistant, MPRIS, D-Bus, systemd, installation and updates; separate native [overlay tests](https://github.com/Plasma-Bigscreen-Suite/plasma-assist/tree/main/overlay/tests) cover views, clients and process/service integration. |
| [Living Room Bridge for Home Assistant](https://github.com/Plasma-Bigscreen-Suite/ha-bigscreen-bridge/tree/main/tests) | Pairing/config flows, bridge communication, coordinator, camera selection, media players, lighting, status and update entities. |
| [Stremio TV](https://github.com/Plasma-Bigscreen-Suite/stremio-tv/tree/main/test) | Web application shell, first start, screens, add-ons, streams, settings, playback and native integration; [native tests](https://github.com/Plasma-Bigscreen-Suite/stremio-tv/tree/main/native/tests) include libmpv, bridge control and Home Assistant-related paths. |
| [Couchside](https://github.com/Plasma-Bigscreen-Suite/couchside/tree/main/tests) | QML views, lyrics, guest/admin servers, bridge UI, playback controls, application flows, session bus, Flatpak and shell integration. |
| [VacuumTube](https://github.com/Plasma-Bigscreen-Suite/VacuumTube/tree/main/test) | Electron/socket bridge, runtime, navigation, release packaging, installation and updater; bridge round-trip and release/update integration. |
| [Flimmer / filmmer](https://github.com/Plasma-Bigscreen-Suite/filmmer/tree/main/tests) | Upstream Qt tests for M3U, XMLTV, EPG, channels, source configuration, TVHeadend, buffering, proxy and recorder. |

### Shared contract-test kit

The umbrella repository provides `bigscreen-contract`, an executable version of the shared D-Bus contracts. Its isolated test harness starts a private bus without installed service activation, creates reference fakes, launches the target component in a clean environment and reports the checks as pytest cases. This makes integration work possible without needing a configured television, live Home Assistant installation or the real desktop session for every test.

```sh
# In a development virtual environment; requires Python 3.12+, Linux and dbus-daemon
pip install "plasma-bigscreen-suite[kit] @ git+https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite@main"

# List contract checks
bigscreen-contract list

# Example: test a built Glance service in isolation
bigscreen-contract check glance --launch "build/bin/plasma-glance-service" --junitxml contract.xml

# Run a reference fake for local development
bigscreen-contract fake bridge
```

Use a release tag instead of `main` for reproducible development when appropriate. The shared kit complements the projects' own test runners; it does not replace their native or hardware tests.

- [Testing documentation](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/testing.md)
- [Cross-repository tests](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/tree/main/tests/cross)
- [Continuous integration and release workflows](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/actions)

## Security and privacy

The suite is intended for a trusted living-room and home-network environment. Bigscreen Bridge uses authenticated communication and pairing; local app control uses defined interfaces and supported capabilities rather than arbitrary remote app launches. Credentials and signed media URLs should be handled according to the individual projects' security models.

Most system components are installed for the desktop user rather than running their installer as root. Some features still require elevated setup, notably input-device access and certain system-wide packages. Input access is sensitive and should only be granted after reviewing the implications. Do not expose local services directly to the public internet without understanding their security requirements.

Assist sends voice input to its configured Home Assistant pipeline; the processing location and retention depend on that configuration. Ambient and media applications contact their selected servers and content sources. Local integration does not necessarily mean offline operation, and there is no claim of a completed security audit.

See the [Assist privacy documentation](https://github.com/Plasma-Bigscreen-Suite/plasma-assist/blob/main/docs/privacy.md), [bridge protocol](https://github.com/Plasma-Bigscreen-Suite/bigscreen-bridge/blob/main/docs/protocol.md) and each repository's documentation before enabling sensitive features.

## Roadmap

### Planned: configurable casting and screen sharing

The next major idea is a casting receiver and content router for Plasma Bigscreen. Instead of always opening a generic browser or mirroring a phone, it would recognize supported content and send it to the most appropriate installed TV application.

| Incoming content | Proposed handling |
| --- | --- |
| YouTube video link | Open the corresponding content in VacuumTube. |
| IMDb or other recognizable movie/series identifiers | Resolve a matching title or episode through Stremio TV where supported. |
| Other supported video links | Route to a configured handler or dedicated video playback screen. |
| Screen sharing | Offer a separate screen-mirroring experience, subject to protocol and device support. |
| Unknown or unavailable destination | A proposed configurable fallback or a clear unsupported-content response. |

Users should be able to configure routing rules, preferred applications and fallback behavior. This is **planned**, not a released feature of the suite. Sender compatibility, discovery, authentication, permissions, media protocols and protected-content limitations still need design and validation. No AirPlay, Chromecast, Miracast or DRM compatibility is promised at this stage.

### Other areas to improve

- Broader Linux distribution, architecture and hardware validation.
- More end-to-end testing on real Plasma Bigscreen sessions and televisions.
- Continued dependency, packaging, release and update reliability improvements.
- Better onboarding, configuration, diagnostics and documentation.
- Accessibility and consistency of remote-only navigation.
- Upstream collaboration where integration changes are useful and welcome.

These are directions for continued development rather than commitments to a delivery schedule.

## Development transparency and AI use

The vision, initial ideas, product direction and desired experience are mine. I have used AI extensively to accelerate implementation, including generating a substantial portion of the code. I want to be transparent about that, especially when sharing this with the KDE and open-source communities.

AI-generated implementation does not guarantee correctness, maintainability or security. Automated tests, source review, real-device testing and feedback are necessary, and there may still be bugs, unsuitable design decisions or code that needs rewriting. The project should be evaluated on its actual code, behavior and compatibility with upstream expectations.

This is a personal experimental project. There is no expectation that the Plasma Bigscreen team accept AI-generated contributions, adopt the suite, or take on its maintenance. If a component is useful, that is great. If it is not a good fit, that is completely fine too.

## Community and contributing

Feedback, bug reports, constructive technical criticism and independent experimentation are welcome. You do not need to adopt the entire suite to contribute or benefit from it.

- Report component-specific issues in the relevant repository, including versions, distribution, hardware, logs and steps to reproduce when possible. Remove credentials and sensitive data from reports.
- Use the umbrella repository for compatibility, installer, contract and cross-project issues.
- For changes to upstream projects, respect their contribution policies, maintainers and licensing. An upstream fix may belong upstream rather than in this organization.
- Consult the shared contracts and test documentation when building new integrations. Prefer focused changes that can be reviewed and tested.

Start with the [umbrella repository](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite), or browse the [organization's repositories](https://github.com/orgs/Plasma-Bigscreen-Suite/repositories).

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/architecture.md) | Design decisions, responsibilities, reuse and known limitations |
| [Repository inventory](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/inventory.md) | Repository audit and integration details |
| [Interface contracts](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/contracts.md) | Shared protocols, state and commands |
| [Testing](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/testing.md) | Contract-test kit, reference fakes and development workflow |
| [Installation](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/install.md) | Installer, options, dependencies and setup |
| [Updates](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/docs/updates.md) | Release updates, staging and rollback |
| [Tested versions](https://github.com/Plasma-Bigscreen-Suite/plasma-bigscreen-suite/blob/main/versions.toml) | Compatible release baseline |

## Acknowledgments and licensing

This project builds on the work of the KDE and Plasma Bigscreen communities, Home Assistant, Music Assistant, Sendspin, Immich, Stremio's ecosystem, VacuumTube, Flimmer, Qt, mpv, PipeWire and many other open-source projects and contributors. Thank you to everyone making a Linux living-room experience possible.

The umbrella repository is MIT-licensed. Individual applications, forks and integrations have their own licenses and upstream obligations; consult the corresponding repository before reusing or redistributing code. Project names are used for identification and interoperability, not to imply endorsement or affiliation.

---

**A more connected, remote-friendly Linux television — built as an experiment, shared with the community.**
