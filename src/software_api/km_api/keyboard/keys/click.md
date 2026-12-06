# Click

The `km.press([key])` command is used to make the keyboard press and release a key over some time. Rather unintuitively,
for compatibility's sake, the command is called `km.press`, despite being responsible for a full click of a key.

By replacing `key` with the number or key string of any key, as defined in the [Keys](../keys.md) section, this
command can be used for all keys.

The key is pressed for a uniformly random time between 75ms and 125ms, and then returns to its physical state. For fine
control over the press duration, or to force a release afterwards, use the commands defined in
[Set Key State](set_key_state.md).

Clicks can be overridden by the user via the [Hardware Override](../../../../hardware_override.md).

If the user is physically holding the key when the click ends, it stays pressed, as it returns to its physical state.

## Examples

### Clicking the Z Key

Input:
```python
km.press(29)  # 29 for Z
```

Output:
```python
km.press(29)
>>>
```

### Clicking the Right Control Key

Input:
```python
km.press(228)  # 228 for Right Control
```

Output:
```python
km.press(228)
>>>
```
