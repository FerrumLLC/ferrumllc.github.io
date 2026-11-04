# Scale

The `km.scale_[axis_scale_name]` command is used to read and write the scale of the physical input on any axis.

By replacing `axis_scale_name` with one of the axis scale names defined below, it can be made to work with any axis.

Calling the command with no arguments (by using `()`) will return the scale of both directions of the axis, in the form
`(positive, negative)`.

Calling the command with one argument will set the scale. The scale can be any number from `0` to `16`. `1` is the
default, sending physical input unchanged. For example, `0.5` sends half of the physical input to the Output PC, slowing
down the axis.

The scale only applies to physical input. The Input PC's movement from the [Move](./move.md) and
[Scroll](./scroll.md) commands is not scaled. The [Axis State Change Callback](./axis_state_change_callback.md) also
still reports the physical input before it is scaled.

Each axis can also have just one of its directions scaled. See [Directional Scales](#directional-scales).

<center><b>Axis Scales</b></center>

| Axis Scale Name | Axis Direction |
| --------------- | -------------- |
| mx              | left and right |
| my              | up and down    |
| mw              | scroll wheel   |

## Directional Scales

The `km.scale_[axis_scale_name]+` and `km.scale_[axis_scale_name]-` commands work the same way as
`km.scale_[axis_scale_name]`, but only read or set the scale of one direction of the axis. `+` refers to the positive
direction, and `-` to the negative direction, as defined below.

<center><b>Axis Directions</b></center>

| Axis Scale Name | Positive (`+`) | Negative (`-`) |
| --------------- | -------------- | -------------- |
| mx              | right          | left           |
| my              | down           | up             |
| mw              | scroll up      | scroll down    |

Calling a directional command with no arguments returns just the scale of that direction.

## Scale Behavior

Sub pixel movement is accumulated.

Scales above `1` are limited by the largest movement a single frame can hold for the device, as defined by the device.
Any movement beyond that is lost.

A [Lock](./lock.md) takes priority over a scale, as a locked direction sends no physical input to scale.

Any argument that is not a number from `0` to `16` is ignored, leaving the scale unchanged.

## Examples

### Slowing Down the X Axis

Input:
```python
km.scale_mx(0.5)  # The Output PC now receives half of the physical left and right movement.
```

Output:
```python
km.scale_mx(0.5)
>>>
```

### Scaling Only Upward Movement

Input:
```python
km.scale_my-(0.25)  # Upward movement is reduced to a quarter, while downward movement is unchanged.
km.scale_my-()
km.scale_my+()
km.scale_my()
```

Output:
```python
km.scale_my-(0.25)
>>> km.scale_my-()
0.25               # The negative direction's scale.
>>> km.scale_my+()
1.0                # The positive direction's scale.
>>> km.scale_my()
(1.0, 0.25)        # The (positive, negative) scales.
>>>
```

### Removing a Scale

Input:
```python
km.scale_mw(1)  # Both directions of the scroll wheel are now unchanged again.
```

Output:
```python
km.scale_mw(1)
>>>
```
