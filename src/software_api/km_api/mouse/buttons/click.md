# Click

The `km.click([button])` command is used to make the mouse press and release a button over some time.

By replacing `button` with the number representing a button as shown below, this command can be used for all buttons.

The button is pressed for a uniformly random time between 75ms and 125ms, and then returns to its physical state. For
fine control over the press duration, or to force a release afterwards, use the commands defined in
[Set Button State](./set_btn_state.md).

Clicks can be overridden by the user via the [Hardware Override](../../../../hardware_override.md).

If the user is physically holding the button when the click ends, it stays pressed, as it returns to its physical
state.

<center><b>Buttons</b></center>

| Button Number | Button Description      |
| ------------- | ----------------------- |
| 0             | the left button         |
| 1             | the right button        |
| 2             | the scroll wheel button |
| 3             | the rear side button    |
| 4             | the front side button   |

## Examples

### Clicking the Left Button

Input:
```python
km.click(0)  # 0 for Left
```

Output:
```python
km.click(0)
>>>
```

### Clicking the Front Side Button

Input:
```python
km.click(4)  # 4 for Front Side
```

Output:
```python
km.click(4)
>>>
```
