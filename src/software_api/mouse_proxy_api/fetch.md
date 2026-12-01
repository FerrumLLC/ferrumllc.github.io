# Fetch

The `mouse_proxy.fetch()` command returns every slot of input that has not yet been modified, up to the size of the
window set by [Start](./start.md). See [How It Works](../mouse_proxy_api.md#how-it-works) for what slots are.

There is one slot for every 125 microseconds (USB microframe), whether or not the mouse sent anything during it. So
`fetch` returns about 8 frames for every millisecond since the last [Modify](./modify.md), even when the user isn't
using their mouse. For example, with a `window_size` of `80`, if `fetch` is called it may return 80 frames (10ms). If it
is then followed by a [Modify](./modify.md), and `fetch` is called again 1ms later, it will return about 8 frames (1ms).

Only [Modify](./modify.md) removes frames from the buffer. Calling `fetch` twice without a `modify` in between returns
the same frames again (along with any new ones), and only the most recent `fetch` can then be modified.

The frames are returned as a list, oldest first, where each frame is in the format `(x, y, scroll, buttons)`:

- `x` - The number of units moved right (positive) or left (negative), as in [Move](../km_api/mouse/axes/move.md).
- `y` - The number of units moved down (positive) or up (negative), as in [Move](../km_api/mouse/axes/move.md).
- `scroll` - The amount scrolled, as in [Scroll](../km_api/mouse/axes/scroll.md).
- `buttons` - The bitmap of all button states, as described in
  [Button State Change Callback](../km_api/mouse/buttons/btn_state_change_callback.md).

A slot where the mouse sent nothing has no movement or scroll, and the buttons that were already held (ex:
`(0, 0, 0, 0)`, or `(0, 0, 0, 1)` while holding Left). For a mouse slower than 8KHz, most slots are like this. See
[Polling Rates](../mouse_proxy_api.md#polling-rates).

The frames are input from the mouse itself. Locks, scales, and other software input don't affect them. See
[What Changes While the Proxy is Running](../mouse_proxy_api.md#what-changes-while-the-proxy-is-running).

The list is formatted with a space after the opening bracket and before the closing bracket, such as
`[ (1, 2, 0, 0) ]`. An empty list (`[  ]`) is returned if no new slots have arrived since the last `modify`, or the
proxy isn't running. If it's always empty, see [Troubleshooting](../mouse_proxy_api.md#troubleshooting).

Each call to `fetch` that returns frames should be followed by a call to [Modify](./modify.md).

## Examples

### Fetching Mouse Movement

Input:
```python
mouse_proxy.fetch()
```

Output:
```python
mouse_proxy.fetch()
[ (1, 2, 0, 0), (0, 1, 0, 0), (0, 0, 0, 0), (2, 1, 0, 0) ]    # 4 slots (0.5ms). The user moved right and down.
>>>
```

### Fetching a Left Click

Input:
```python
mouse_proxy.fetch()
```

Output:
```python
mouse_proxy.fetch()
[ (0, 0, 0, 1), (0, 0, 0, 1), (0, 0, 0, 0), (0, 0, 0, 0) ]    # Left was pressed (bitmap 0b00001), then released.
>>>
```

### Fetching while the Mouse is Still

Input:
```python
mouse_proxy.fetch()
```

Output:
```python
mouse_proxy.fetch()
[ (0, 0, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0) ]    # The user isn't using their mouse, but time still passed.
>>>
```

### Fetching with No New Slots

Input:
```python
mouse_proxy.fetch()
```

Output:
```python
mouse_proxy.fetch()
[  ]               # No new slots arrived since the last modify (or the proxy isn't running).
>>>
```
