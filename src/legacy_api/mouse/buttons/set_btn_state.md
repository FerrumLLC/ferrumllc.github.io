# Set Button State

<div style="background-color: rgb(61, 44, 0); border: 1px solid rgb(251, 212, 106); color: rgb(251, 212, 106); padding: 15px; border-radius: 5px; margin-bottom: 15px;">
    This API has been deprecated in favor of the <a href="../../../software_api.md" style="color: #3498db; text-decoration: underline;">Software API</a>.
</div>

The `km.[button_name]([state])` command is used to press or release any of the mouse buttons.

By replacing `button_name` with the name of any button, as defined in the [Buttons](../buttons.md) section, this command
can be used for all buttons.

Sending `0` as the `state` releases the button, and any other number presses it. There is no response.

Presses are indefinite, meaning the button stays pressed until a release or click command is sent, or the user engages
the [Hardware Override](../../../hardware_override.md).

Releases force the button to be released for a random time between 40ms and 75ms, after which the button returns to
its physical state.

## Examples

### Pressing and Releasing the Front Side Button

Input:
```python
km.side2(1)    # Any number other than 0 presses the button.
# A slight delay is recommended here, so the click appears realistic.
km.side2(0)    # 0 releases the button.
```
