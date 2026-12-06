# Lock

<div style="background-color: rgb(61, 44, 0); border: 1px solid rgb(251, 212, 106); color: rgb(251, 212, 106); padding: 15px; border-radius: 5px; margin-bottom: 15px;">
    This API has been deprecated in favor of the <a href="../../../software_api.md" style="color: #3498db; text-decoration: underline;">Software API</a>.
</div>

The `km.lock_[button_lock_name]` command is used to read and write the state of the lock on any mouse button.

Calling the command with no arguments (by using `()`) returns the state of the lock: `1` if locked, or `0` if not.

Calling the command with one argument sets the lock's state. `0` unlocks the button, and any other number locks it.
There is no response.

When the lock is enabled, physical presses of the button are not sent to the Output PC. The button can still be read
with [Get Button State](./get_btn_state.md) and the [Button State Change Callback](./btn_state_change_callback.md), and
pressed with [Click](./click.md) and [Set Button State](./set_btn_state.md).

<center><b>Button Locks</b></center>

| Button Lock Name | Button Description      |
| ---------------- | ----------------------- |
| ml               | the left button         |
| mr               | the right button        |
| mm               | the scroll wheel button |
| ms1              | the rear side button    |
| ms2              | the front side button   |

## Examples

### Locking the Left Mouse Button

Input:
```python
km.lock_ml(1)  # Physical Left presses are no longer sent to the Output PC.
```

### Reading the Front Side Button Lock

Input:
```python
km.lock_ms2()
```

Output:
```python
km.lock_ms2()
1                  # The front side button is locked.
>>>
```
