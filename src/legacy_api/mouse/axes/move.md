# Move

<div style="background-color: rgb(61, 44, 0); border: 1px solid rgb(251, 212, 106); color: rgb(251, 212, 106); padding: 15px; border-radius: 5px; margin-bottom: 15px;">
    This API has been deprecated in favor of the <a href="../../../software_api.md" style="color: #3498db; text-decoration: underline;">Software API</a>.
</div>

The `km.move([x_amount], [y_amount])` command is used to move the mouse cursor around the screen.

The integer `x_amount` is the number of units (typically pixels) to move right (positive) or left (negative). Similarly,
`y_amount` moves down (positive) or up (negative).

Both arguments must always be included. If you don't want to move in an axis, send `0` in its place. Spaces around the
arguments, and a leading `+` sign, are allowed. There is no response.

Units are generic, instead of being pixels, as the operating system can process the movement. For example, with Windows'
mouse acceleration on, or a changed cursor sensitivity, an input of 10 may move more or less than 10 pixels.

Movement is smoothed to look like the user's own mouse movement (Mouse Output Humanization), which may add 5~10ms of
latency. As the Legacy API is used without the Ferrum App, this can't be turned off.

Movement sent before the user has moved their mouse since it was connected is discarded.

## Examples

### Moving Down and Right

Input:
```python
km.move(10, 10)    # 10 units Right, 10 units Down
```

### Moving Up

Input:
```python
km.move(0, -8)    # 8 units Up
```
