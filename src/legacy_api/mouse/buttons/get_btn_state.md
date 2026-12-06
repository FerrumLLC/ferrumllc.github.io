# Get Button State

<div style="background-color: rgb(61, 44, 0); border: 1px solid rgb(251, 212, 106); color: rgb(251, 212, 106); padding: 15px; border-radius: 5px; margin-bottom: 15px;">
    This API has been deprecated in favor of the <a href="../../../software_api.md" style="color: #3498db; text-decoration: underline;">Software API</a>.
</div>

The `km.[button_name]()` command is used to read the state of any of the mouse buttons.

By replacing `button_name` with the name of any button, as defined in the [Buttons](../buttons.md) section, this command
can be used for all buttons.

Unlike the [Software API](../../../software_api/km_api/mouse/buttons/get_btn_state.md), the response says whether the
button is pressed physically, by software, or both:

| Response | Meaning                                           |
| -------- | ------------------------------------------------- |
| `0`      | The button isn't pressed.                         |
| `1`      | The button is pressed physically only.            |
| `2`      | The button is pressed by software only.           |
| `3`      | The button is pressed physically and by software. |

## Examples

### Reading the Left Button's State

Input:
```python
km.left()
```

Output:
```python
km.left()
1            # The user is physically pressing Left.
>>>
```
