# Device Presence

The `km.has_mouse()`, `km.has_keyboard()`, and `km.has_controller()` commands are used to check whether a device is
currently connected and designated as a Mouse, Keyboard, or Controller respectively.

Each command returns `1` if such a device is connected, or `0` if not. Any arguments passed are ignored.

This is useful for checking that the user has set up Ferrum correctly before sending commands, as commands sent to a
device type that isn't connected are silently discarded.

A connected device's type is selected automatically from the input found on it, unless the user has chosen one in the
app. For example, a controller is designated as a Controller. Only types the device has input for can be chosen.

These commands only show how a device is designated. A device must also have sent its input at least once before software
input can be sent to it, which the app's Detected Input field shows, unless the
[Allow Input Before First Device Report](../../api_tweaks.md#allow-input-before-first-device-report) API Tweak is enabled.
Software input sent before then is discarded.

## Examples

### Checking for a Mouse

Input:
```python
km.has_mouse()
```

Output:
```python
km.has_mouse()
1            # A device designated as a Mouse is connected.
>>>
```

### Checking for a Keyboard

Input:
```python
km.has_keyboard()
```

Output:
```python
km.has_keyboard()
0            # No device designated as a Keyboard is connected.
>>>
```
