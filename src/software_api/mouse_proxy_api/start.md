# Start

The `mouse_proxy.start([window_size])` command enables the Mouse Proxy.

The integer `window_size` is the number of frames Ferrum will buffer, in units of USB microframes. A USB microframe is
125 microseconds, meaning there are 8 of them every millisecond (8KHz). So a `window_size` of `80` means Ferrum holds 80
microframes, which is `80 * 125 / 1000 = 10ms` of input.

`window_size` must be between `3` and `240` (0.375~30ms inclusive). If it is missing or outside this range, the command
is ignored.

Calling `start` while the proxy is already running restarts it with the new `window_size`, discarding any buffered
input (up to one window of the user's input is lost).

The window is the delay added to all of the user's mouse input, and the time available to modify it. Any input that is
not fetched and modified in time will be sent to the `Output PC` unmodified. A larger window gives your software more
time to respond, at the cost of more delay between the user moving their mouse, and the `Output PC` seeing it. Part of
the window is used by the input travelling to your software and back, so see
[Choosing a Window Size](../mouse_proxy_api.md#choosing-a-window-size).

Right after starting, the window is empty, so the `Output PC` receives nothing from the mouse for one window, while it
fills. That input isn't lost, only delayed.

The proxy can only start once the mouse has sent input since it was connected (unless
[Allow Input Before First Device Report](../api_tweaks.md#allow-input-before-first-device-report) is enabled). Otherwise
`start` is ignored, and [Fetch](./fetch.md) only returns empty lists. Move the mouse, then call `start` again.

Once the proxy is started, all other mouse APIs are disabled until it is [stopped](./stop.md), or the Ferrum acting as
a mouse is reconnected. See [What Changes While the Proxy is Running](../mouse_proxy_api.md#what-changes-while-the-proxy-is-running).

## Examples

### Starting the Proxy with a 10ms Window

Input:
```python
mouse_proxy.start(80)    # 80 microframes = 10ms
```

Output:
```python
mouse_proxy.start(80)
>>>
```

### Starting the Proxy with a 2ms Window

Input:
```python
mouse_proxy.start(16)    # 16 microframes = 2ms
```

Output:
```python
mouse_proxy.start(16)
>>>
```
