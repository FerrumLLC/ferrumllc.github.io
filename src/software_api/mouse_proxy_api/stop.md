# Stop

The `mouse_proxy.stop()` command disables the Mouse Proxy, returning the mouse to normal operation, and re-enabling all
other mouse APIs.

Any input still held in the window when the proxy stops is discarded, so up to one window of the user's input is lost.
The mouse's input then goes straight to the `Output PC` again, without the window's delay.

While optional, developers are recommended to stop the proxy when their software is closing. Closing the serial port
doesn't stop the proxy, so otherwise the mouse stays delayed, and other mouse APIs stay disabled, until the proxy is
stopped, or the Ferrum acting as a mouse is reconnected.

## Examples

### Stopping the Proxy

Input:
```python
mouse_proxy.stop()
```

Output:
```python
mouse_proxy.stop()
>>>
```
