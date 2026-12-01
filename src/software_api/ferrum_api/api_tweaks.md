# API Tweaks

These commands read and change the [API Tweaks](../api_tweaks.md), the settings shown in the app's API Tweaks tab.

| Command                                  | Value      | API Tweak                                                                                           |
| ---------------------------------------- | ---------- | --------------------------------------------------------------------------------------------------- |
| `ferrum.move_multiplier([value])`        | `0` to `1` | [Move Multiplier](../api_tweaks.md#move-multiplier)                                                 |
| `ferrum.mouse_rendering([value])`        | `0` or `1` | [Mouse Output Humanization](../api_tweaks.md#mouse-output-humanization)                             |
| `ferrum.no_baseline_frame([value])`      | `0` or `1` | [Allow Input Before First Device Report](../api_tweaks.md#allow-input-before-first-device-report)   |
| `ferrum.no_button_release([value])`      | `0` or `1` | [No Button Release](../api_tweaks.md#no-button-release)                                             |

Calling a command with no arguments returns the API Tweak's current value. For the on/off tweaks, `1` means enabled, and
`0` means disabled.

Calling a command with one argument sets the API Tweak to that value. There is no response. Values outside the valid
range are ignored.

Changes are saved, exactly as if they were made in the app, so they last until they are changed again, even after the
PC restarts. The app shows them straight away.

## Locked Settings

The user can block software from changing settings, with the app's "Lock Settings from Software" option. While it's
enabled, setting a value is ignored, with no response, but reading values still works.

`ferrum.settings_locked()` returns `1` if the user has locked settings, or `0` if software can change them. It can only
be read, as only the user can change it.

## Examples

### Reading the Move Multiplier

Input:
```python
ferrum.move_multiplier()
```

Output:
```python
ferrum.move_multiplier()
0.5
>>>
```

### Enabling Mouse Output Humanization

Input:
```python
ferrum.mouse_rendering(1)
```

Output:
```python
ferrum.mouse_rendering(1)
>>>
```

### Checking Whether Settings are Locked

Input:
```python
ferrum.settings_locked()
```

Output:
```python
ferrum.settings_locked()
0    # Software can change settings.
>>>
```
