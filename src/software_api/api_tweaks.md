# API Tweaks

The Ferrum App has some settings, known as API Tweaks, that let the user change how Ferrum responds to software
commands. Developers should be aware of them, as they can change the result of commands.

Software can also read and change them, using the [API Tweaks commands](./ferrum_api/api_tweaks.md), unless the user
has enabled "Lock Settings from Software" in the app.

## Move Multiplier

Every software mouse movement, whether sent via the [KM API](./km_api/mouse/axes/move.md), the
[KMBox Net Style API](./kmbox_net_style_api.md), or the [DHZBox Style API](./dhzbox_style_api.md), is multiplied by
the Move Multiplier before being sent to the `Output PC`.

Fractional remainders are not lost. Instead, they are carried over and added to the next movement. For example, with a
multiplier of `0.5`, sending `km.move(1, 0)` twice results in one movement of `0` (not sent), then one movement of `1`.

Any movement that becomes `(0, 0)` after multiplication is not sent. A multiplier of `1` leaves movement unchanged.

## Mouse Output Humanization

When Mouse Output Humanization is enabled, software mouse movement sent via `km.move` or an equivalent command is
rendered using the ABCurves Renderer model, with added pre-processing, so that the output matches the structure of the
user's own input, rather than all being sent in one frame. It is enabled by default.

This means a movement isn't finished the moment it's sent, and it may add 5~10ms of input latency.

## Allow Input Before First Device Report

This is under the app's Non-Recommended Tweaks.

Ferrum normally builds software input frames from the device's own most recent frame. Until the device has sent one (for
example, a mouse that hasn't been moved since connecting), software input for it is discarded, rather than being held
until the device is first used. The app's Detected Input field shows which kinds of input have sent a frame.

When this option is enabled, Ferrum instead picks one of the device's interfaces, and builds a frame with no input held.
For devices with more than one suitable interface, the mouse interface with the widest movement and most buttons, or the
keyboard interface with the most keys, is used. Once the device sends a frame of its own, it is used from then on.

It isn't recommended because data Ferrum doesn't parse is left as zero, while the device itself could put anything there.
Some devices, especially controllers using vendor-specific data (ex: the PlayStation's counters), may not behave correctly
until they have sent a frame of their own.

## No Button Release

Normally, software releases (such as `km.left(0)` or `km.up(4)`) force the button or key to be released for a short
time, before returning it to its physical state. See [Set Button State](./km_api/mouse/buttons/set_btn_state.md) and
[Set Key State](./km_api/keyboard/keys/set_key_state.md).

When No Button Release is enabled, software releases instead only remove any software press, immediately returning the
button or key to its physical state. If the user is physically holding the button, it stays pressed.

This applies to releases sent via any API. See [The Hardware Override](../hardware_override.md) for more on how
software and physical input interact.
