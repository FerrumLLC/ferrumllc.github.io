# Device Serials

These commands read and change the serial numbers that devices connected to Ferrum report to the `Output PC`, as the
app's Spoofed Serial field does.

| Command                              | Device                                                 |
| ------------------------------------ | ------------------------------------------------------ |
| `ferrum.serial_mouse([serial])`      | The device set to Mouse (or Mouse & Keyboard Combo)    |
| `ferrum.serial_keyboard([serial])`   | The device set to Keyboard (or Mouse & Keyboard Combo) |
| `ferrum.serial_controller([serial])` | The device set to Controller                           |

Each also has a `_reset` form, such as `ferrum.serial_mouse_reset()`.

## Reading a Serial

Calling a command with no arguments returns the device's current serial in quotes: its spoofed serial if it has one,
otherwise its original serial. If the device has no serial, `""` is returned. If no device is set to that type, there is
no response.

## Setting a Serial

Calling a command with a serial in double quotes, such as `ferrum.serial_mouse("AB 12/3")`, spoofs the device's serial.
The device is then reconnected, so the `Output PC` sees the new serial. There is no response.

The serial is everything between the first and last quote, so it can contain any character, including spaces and quotes.
It must be on its own line, rather than combined with other commands using `;`.

The command is ignored, with no response, if:

- The serial is empty, or longer than 126 characters.
- The serial is already the device's serial.
- The device has no serial of its own to replace.
- No device is set to that type.
- The user has locked settings (see [Locked Settings](./api_tweaks.md#locked-settings)).

A serial that isn't in quotes is ignored.

## Resetting a Serial

The `_reset` form (ex: `ferrum.serial_mouse_reset()`) removes the device's spoofed serial, returning it to its original
serial, then reconnects the device. There is no response. It's ignored if the device's serial isn't spoofed, no device is
set to that type, or the user has locked settings.

## Examples

### Reading the Mouse's Serial

Input:
```python
ferrum.serial_mouse()
```

Output:
```python
ferrum.serial_mouse()
"3A1F09C2"
>>>
```

### Spoofing the Keyboard's Serial

Input:
```python
ferrum.serial_keyboard("KB 0042")
```

Output:
```python
ferrum.serial_keyboard("KB 0042")
>>>
```

### Restoring the Keyboard's Original Serial

Input:
```python
ferrum.serial_keyboard_reset()
```

Output:
```python
ferrum.serial_keyboard_reset()
>>>
```
