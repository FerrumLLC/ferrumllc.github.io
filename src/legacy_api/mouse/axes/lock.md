# Lock

<div style="background-color: rgb(61, 44, 0); border: 1px solid rgb(251, 212, 106); color: rgb(251, 212, 106); padding: 15px; border-radius: 5px; margin-bottom: 15px;">
    This API has been deprecated in favor of the <a href="../../../software_api.md" style="color: #3498db; text-decoration: underline;">Software API</a>.
</div>

The `km.lock_[axis_lock_name]` command is used to read and write the state of the lock on the x or y axis.

Calling the command with no arguments (by using `()`) returns the state of the lock: `1` if locked, or `0` if not.

Calling the command with one argument sets the lock's state. `0` unlocks the axis, and any other number locks it. There
is no response.

When the lock is enabled, physical movement on the axis is not sent to the Output PC. Movement can still be sent using
the [Move](./move.md) command.

<center><b>Axis Locks</b></center>

| Axis Lock Name | Axis Direction |
| -------------- | -------------- |
| mx             | left and right |
| my             | up and down    |

## Examples

### Locking the X Axis

Input:
```python
km.lock_mx(1)  # Physical left and right movement is no longer sent to the Output PC.
```

### Reading the Y Axis Lock

Input:
```python
km.lock_my()
```

Output:
```python
km.lock_my()
0                  # The y axis isn't locked.
>>>
```
