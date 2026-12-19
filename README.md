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
| kallos-home-v1 | The home surface: a launcher the compositor moves into and out of, with windows it causes above it | Served by kosmos |
| kallos-gamepad-v1 | Gamepads, whole: buttons, sticks, sensors, rumble, lights | Version 1 served by kosmos, version 2 a draft |
| kallos-pointers-v1 | Each mouse of a seat apart, for several people at one screen | Draft |
| kallos-stage-v1 | Outputs taken out of the desktop to show one surface, with touch and prompted input | Draft |

| Status | Means |
| --- | --- |
| Served | A compositor implements it, and changes come only as new versions |
| Draft | No compositor serves it yet, and it may change without a new version |

## Daemon

The daemon protocols are in the `daemon` folder. They use the Wayland wire
format and XML, but the daemon serves them on its own socket, not the
compositor. They are meant to replace the daemon's own message format one
area at a time.

| Protocol | Carries | Status |
| --- | --- | --- |
| kallos-wifi-v1 | The Wi-Fi radio, the networks in range or remembered, and connecting | Draft |
| kallos-screenshot-v1 | Colour picks and screenshots, asked of the compositor for the portal | Draft |

The daemon advertises some globals only on the compositor's connection,
which it hands the compositor at launch. That is how it keeps a role like
answering screenshots away from other clients.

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
