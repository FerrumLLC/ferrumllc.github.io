# Button State Change Callback

<div style="background-color: rgb(61, 44, 0); border: 1px solid rgb(251, 212, 106); color: rgb(251, 212, 106); padding: 15px; border-radius: 5px; margin-bottom: 15px;">
    This API has been deprecated in favor of the <a href="../../../software_api.md" style="color: #3498db; text-decoration: underline;">Software API</a>.
</div>

The `km.buttons` command is used to enable and disable the Button State Change Callback. It is disabled whenever Ferrum
powers on.

Sending the command with no arguments returns whether the Callback is enabled (`1`) or disabled (`0`).

Sending the command with one argument enables the Callback if the number is above `0`, or disables it otherwise. There
is no response.

When the Callback is enabled, and the user physically presses or releases a button, the Callback sends
`km.[button_states]\r\n>>> `, where `button_states` is a single byte holding the bitmap of all physical button states.
Bit 0 is Left, and bit 4 is the Front Side button. This is the same format as the
[Software API's Callback](../../../software_api/km_api/mouse/buttons/btn_state_change_callback.md), which explains it in
detail.

## Examples

### Enabling the Callback

Input:
```python
km.buttons(1)  # The Callback is now enabled.
```

### User Input with the Callback Enabled

The backslash sequences are single bytes, and the text in square brackets is explaining context, rather than being
sent.

Output:
```python
[User Presses Left]
km.\1\r\n>>>      # Binary 0b00001, Left is Pressed
[User Releases Left]
km.\0\r\n>>>      # Binary 0b00000, Nothing is Pressed
```
