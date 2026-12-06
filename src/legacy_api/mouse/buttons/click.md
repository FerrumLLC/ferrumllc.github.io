# Click

<div style="background-color: rgb(61, 44, 0); border: 1px solid rgb(251, 212, 106); color: rgb(251, 212, 106); padding: 15px; border-radius: 5px; margin-bottom: 15px;">
    This API has been deprecated in favor of the <a href="../../../software_api.md" style="color: #3498db; text-decoration: underline;">Software API</a>.
</div>

The `km.click([button])` command is used to press a button, then release it after a short time.

By replacing `button` with the number representing a button as shown below, this command can be used for all buttons.
Any other number is ignored. There is no response.

The button is pressed for a random time between 75ms and 125ms, then returns to its physical state. If the user is
physically holding the button, it stays pressed.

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

### Clicking the Front Side Button

Input:
```python
km.click(4)  # 4 for Front Side
```
