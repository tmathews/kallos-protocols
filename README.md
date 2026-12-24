# Kallos Protocols

The protocols Kallos defines, kept in one place so that the compositor, the
Kallos toolkit and outside projects (such as Stage) all build from the same
copy. Each consumer generates its own code from these files.

Only protocols Kallos authors live here. Copies of upstream protocols stay with
the project that needs them.

## Wayland

The Wayland protocols are in the `wayland` folder.

| Protocol | Carries | Status |
| --- | --- | --- |
| kallos-appearance-v1 | The suite's UI scale, accent colour and colour scheme, per surface | Served by kosmos |
| kallos-home-v1 | The home surface: a launcher the compositor moves into and out of, with windows it causes above it; since version 2 it lists the windows and jumps to a window or a cell | Served by kosmos, version 2 |
| kallos-gamepad-v1 | Gamepads, whole: buttons, sticks, sensors, rumble, lights | Version 1 served by kosmos, version 2 a draft |
| kallos-pointers-v1 | Each mouse of a seat apart, for several people at one screen | Draft |
| kallos-stage-v1 | Outputs taken out of the desktop to show one surface, with touch and prompted input | Draft |

| Status | Means |
| --- | --- |
| Served | Its server (the compositor, or the daemon) implements it, and changes come only as new versions |
| Draft | Nothing serves it yet, and it may change without a new version |

## Daemon

The daemon protocols are in the `daemon` folder. They use the Wayland wire
format and XML, but the daemon serves them on its own socket, not the
compositor. They are meant to replace the daemon's own message format one
area at a time.

| Protocol | Carries | Status |
| --- | --- | --- |
| kallos-apps-v1 | The launcher's applications, hiding them, and running commands | Served |
| kallos-appearance-settings-v1 | Setting the theme, accent, look, glass and the windows' frame; the compositor's reading of the desktop is compositor-only | Served, version 3 |
| kallos-audio-v1 | Sound devices, app streams and disabled card sides, with their volumes | Served |
| kallos-battery-v1 | The battery's charge, power, energy and charger, on machines that have one | Served |
| kallos-bluetooth-v1 | The Bluetooth radio, its devices, pairing and passkey prompts | Served |
| kallos-config-v1 | Re-reading the settings files after a hand edit; the daemon does not watch them | Served, version 2 |
| kallos-displays-v1 | Outputs, named modes, GPUs and trials; the compositor's half is compositor-only | Served |
| kallos-ethernet-v1 | Wired adapters: switching them, their link and addresses | Served |
| kallos-file-picker-v1 | The installed file pickers, and which one the user chose | Served |
| kallos-home-control-v1 | Summoning and dismissing home, and the view a summon or toggle names; the compositor's half is compositor-only | Served, version 4 |
| kallos-input-settings-v1 | Touchpad, mouse, tablet and virtual gamepad settings | Served |
| kallos-log-v1 | Live log thresholds that every program follows | Served |
| kallos-media-v1 | The playing media player, its cover art and controls | Served |
| kallos-notifications-v1 | Notifications, the unseen count, and clearing them | Served |
| kallos-open-v1 | Opening a file, folder or link in the app the user chose, and asking what would open it | Served |
| kallos-pads-v1 | Gamepads by player, injected actions; the compositor's half is compositor-only | Served |
| kallos-power-v1 | Power off, reboot, sleep, lock and log out | Served |
| kallos-screenshot-v1 | Taking a screenshot into the user's folder; colour picks and screenshots asked of the compositor, which is compositor-only | Served |
| kallos-session-v1 | The compositor's session: displays, lock state, idle, the home socket | Served |
| kallos-sleep-v1 | Suspend and resume, with a wake count to spot a missed cycle | Served |
| kallos-storage-v1 | Drives and volumes, mounting and unmounting | Served |
| kallos-system-info-v1 | A one-time report of the machine: OS, CPU, GPUs, memory | Served |
| kallos-wifi-v1 | The Wi-Fi radio, the networks in range or remembered, and connecting | Served |

The daemon advertises some globals only on the compositor's connection,
which it hands the compositor at launch. That is how it keeps a role like
answering screenshots away from other clients.

| Old message | Becomes |
| --- | --- |
| Hello and its acknowledgement | Binding a global, each at its own version |
| Subscribing to a topic | Binding the global; the first batch of events is the current state |
| A command and its reply | A request on an object, with a job object when it takes time or can fail |
| A list query | Live objects that report changes as they happen |
| An error message | A protocol error, which ends the connection, for misuse only |

## XMP

The `xmp` folder holds the profiles for metadata Kallos tools keep inside
files, as XMP. A profile lists where each format keeps the packet, which
properties hold what, and how a tool writes them. It is XML in the same
style as the protocols, so a tool can build its property table from it.

| Profile | Carries | Status |
| --- | --- | --- |
| kallos-xmp-v1 | A saved picture's artist, source, caption, alt text, tags, rating and provenance, in JPEG, PNG, WebP and MP4 | Draft, written by yggdrasil, art-saver and art-import |

The statuses mean what they do for the protocols: a draft profile may
change without a new version, and its tools change with it.

## Adding or Changing a Protocol

Change the protocol here first, then update its consumers. A consumer that
keeps its own copy (one that vendors this repo) takes the change by updating
that copy, never by editing it in place.

A suite-wide setting that a surface reads belongs in a Wayland protocol. A
command or a piece of system state belongs on the daemon's socket instead.
Never extend an upstream interface privately, because a later upstream version
would collide with it. Add a sibling protocol instead.

## License

MIT, so that projects outside Kallos can implement these protocols.
