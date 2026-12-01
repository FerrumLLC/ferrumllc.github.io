# Mouse Proxy API

The Mouse Proxy API allows software to intercept every frame of input from the user's mouse (showing the full 8KHz),
and modify that input (or leave it as is) before it is sent to the `Output PC`. In other words, software sits in the
middle of the mouse and the `Output PC`, acting as a proxy.

The Mouse Proxy API is currently only available over the virtual serial port.

**When the Mouse Proxy API is enabled, all other mouse APIs are disabled/overwritten.**

## How It Works

The Mouse Proxy works by delaying the user's input. Ferrum holds every piece of the user's mouse input for a fixed amount
of time, called the **window**. While the input is held, your software is given a copy of it, changes it however it
likes, and sends it back, replacing the held input. Once a piece of input has been held for the whole window, Ferrum
sends whatever it holds at that point to the `Output PC`.

The delay is what gives your software time to act. The input is never paused for your software, it only ever moves
toward the `Output PC` at a steady pace, so the window has to be long enough for your software to fetch the input,
change it, and get it back to Ferrum before that input is sent.

<div class="mouse-proxy-diagram">
<svg viewBox="0 0 760 330" width="100%" style="max-width: 760px; color: inherit; font-family: inherit;" role="img"
    aria-label="Mouse input enters Ferrum as slots, which move along the window toward the Output PC. Software fetches
    a copy of the slots, and its modifications are written back into the same slots, further along the window.">
    <defs>
        <marker id="proxy-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7"
            orient="auto-start-reverse">
            <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor" />
        </marker>
    </defs>
    <g fill="none" stroke="currentColor" stroke-width="1.5">
        <!-- Mouse, Ferrum, Output PC, and software boxes -->
        <rect x="10" y="65" width="90" height="50" rx="6" />
        <rect x="130" y="25" width="500" height="135" rx="8" />
        <rect x="660" y="65" width="90" height="50" rx="6" />
        <rect x="230" y="235" width="300" height="60" rx="6" />
        <!-- Input flow -->
        <line x1="100" y1="90" x2="154" y2="90" marker-end="url(#proxy-arrow)" />
        <line x1="602" y1="90" x2="656" y2="90" marker-end="url(#proxy-arrow)" />
        <!-- The window -->
        <path d="M 160 120 v 6 h 436 v -6" />
        <!-- Fetch and modify -->
        <line x1="290" y1="162" x2="290" y2="231" marker-end="url(#proxy-arrow)" />
        <line x1="466" y1="233" x2="466" y2="164" marker-end="url(#proxy-arrow)" />
    </g>
    <!-- Slots, newest on the left -->
    <g stroke="currentColor" stroke-width="1.5">
        <rect x="160" y="70" width="40" height="40" fill="none" />
        <rect x="204" y="70" width="40" height="40" fill="none" />
        <rect x="248" y="70" width="40" height="40" style="fill: var(--links); fill-opacity: 0.25;" />
        <rect x="292" y="70" width="40" height="40" style="fill: var(--links); fill-opacity: 0.25;" />
        <rect x="336" y="70" width="40" height="40" fill="none" />
        <rect x="380" y="70" width="40" height="40" fill="none" />
        <rect x="424" y="70" width="40" height="40" style="fill: var(--links); fill-opacity: 0.6;" />
        <rect x="468" y="70" width="40" height="40" style="fill: var(--links); fill-opacity: 0.6;" />
        <rect x="512" y="70" width="40" height="40" fill="none" />
        <rect x="556" y="70" width="40" height="40" fill="none" />
    </g>
    <g fill="currentColor" font-size="14" text-anchor="middle">
        <text x="55" y="95">Mouse</text>
        <text x="705" y="95">Output PC</text>
        <text x="380" y="260">Your software</text>
        <text x="380" y="282" font-size="12">fetch → change the frames → modify</text>
        <text x="380" y="145" font-size="12">the window (ex: 80 slots = 10ms)</text>
    </g>
    <g fill="currentColor" font-size="12">
        <text x="142" y="45" font-size="14" font-weight="bold">Ferrum</text>
        <text x="160" y="64">newest slot (one per 125µs)</text>
        <text x="596" y="64" text-anchor="end">due → sent</text>
        <text x="282" y="205" text-anchor="end">fetch (a copy)</text>
        <text x="474" y="205">modify (same slots,</text>
        <text x="474" y="220">which moved along)</text>
        <text x="380" y="320" text-anchor="middle">Slots move right at a steady pace, whether or not your software has
            modified them yet.</text>
    </g>
</svg>
</div>

Step by step:

1. Every 125 microseconds (one USB microframe), Ferrum puts the input it received from the mouse during that time into a
   new **slot**: the movement, scroll, and buttons. If the mouse sent nothing during that time, the slot has no movement,
   and the buttons that were already held.
2. Each slot moves along the window. After `window_size` slots have been added behind it, it's **due**, and its contents
   are sent to the `Output PC`.
3. Meanwhile, [`fetch`](./mouse_proxy_api/fetch.md) gives your software a copy of every slot that hasn't been modified
   yet.
4. Your software changes those frames, and sends them back with [`modify`](./mouse_proxy_api/modify.md). Ferrum writes
   them into the same slots they came from, which have moved further along the window by then.
5. A slot that was never modified is sent exactly as the user made it. A modification that arrives after its slot was
   already sent is lost.

## Overview

There are four commands in the Mouse Proxy API:

| Command                                                          | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| [`mouse_proxy.start([window_size])`](./mouse_proxy_api/start.md) | Enables the proxy, buffering `window_size` microframes of input. |
| [`mouse_proxy.fetch()`](./mouse_proxy_api/fetch.md)              | Returns the buffered input that hasn't been modified yet.        |
| [`mouse_proxy.modify([frames])`](./mouse_proxy_api/modify.md)    | Sends the given frames in place of the fetched input.            |
| [`mouse_proxy.stop()`](./mouse_proxy_api/stop.md)                | Disables the proxy, re-enabling all other mouse APIs.            |

The general flow is to `start` the proxy with a window size, then in a loop, `fetch` the latest input and `modify` it,
and finally `stop` the proxy when you are done.

The window size is set in USB microframes (slots), where 8 microframes is 1ms, and must be between `3` and `240`. Any
input that is not modified in time is sent to the `Output PC` unmodified. See [Choosing a Window Size](#choosing-a-window-size)
for how long "in time" really is.

## Choosing a Window Size

The window is the delay added to all of the user's mouse input, so a smaller window feels more responsive. But for
every slot, the window has to cover:

- **Ferrum's own overhead:** about 1.5ms in total, for the input to reach the serial port, and for a `modify` to get
  back to the slots.
- **Waiting for your software's next `fetch`:** up to your loop's interval.
- **Your software:** its processing, and the time it takes to write and read the serial port.

As a rule of thumb, the window should be at least:

`your loop's interval + your processing time + 1.5ms`

and ideally twice your loop's interval, so that a single slow loop doesn't let input through unmodified. For example,
fetching and modifying every 5ms works well with a window of `80` (10ms).

Keep in mind that sleeping is often less precise than requested. On Windows, a short sleep can last noticeably longer
than asked for, depending on the system's timer resolution.

Ferrum doesn't report modifications that arrive too late. They are simply lost, and the input is sent as the user made
it. If your software sees its changes only partly applied, the window is too small for it.

### Added Latency

The user's input reaches the `Output PC` one window later than it would otherwise, plus up to one of the mouse's polling
intervals (ex: up to 1ms for a 1KHz mouse), as output is lined up with the mouse's own polling schedule (see
[Polling Rates](#polling-rates)).

### Starting and Stopping

- When the proxy starts, the window is empty, so the `Output PC` receives nothing from the mouse for one window, while
  it fills. The input isn't lost, it's only delayed.
- When the proxy stops, or is restarted with [`start`](./mouse_proxy_api/start.md), the input still held in the window
  is discarded. Up to one window of the user's input is lost.

## Polling Rates

Ferrum adds one slot every 125µs, whatever the mouse's polling rate, so every slot lines up with real time. However, the
mouse's output is still sent at the mouse's own polling rate.

### Mice Slower than 8KHz

For a mouse that polls slower than 8KHz, most slots have no input from the mouse. For example, a 1KHz mouse fills 1 of
every 8 slots, and the other 7 have no movement, and the buttons that were already held:

```python
[ (3, -1, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0), (0, 0, 0, 0) ]
```

You can add movement to any slot, including empty ones.

### How Output is Sent

Slots are only sent to the `Output PC` when the mouse itself would send a report, following the mouse's polling rate,
and the `Output PC`'s timing. Every slot that became due since the last report is combined into one report:

- Movement and scroll are added together, then limited to `-32768` to `32767` (x and y), and `-128` to `127` (scroll).
- A button that's pressed in any of the combined slots is pressed in the report. So a click shorter than one polling
  interval is still sent (pressed for one report), but a release shorter than one polling interval, while the button is
  otherwise held, is not.
- A report identical to the last one sent (no movement, and the same buttons) isn't sent, just as a real mouse sends
  nothing when it has nothing new to report.

So for a 1KHz mouse, all 8 slots of each millisecond arrive at the `Output PC` together. Where movement is placed within
those 8 slots doesn't change what the `Output PC` sees, only which report it's part of. An 8KHz mouse can have each slot
sent as its own report.

If the `Output PC` stops reading input (ex: while it's asleep), the oldest slots that are due are combined together,
keeping their movement, until it reads input again.

## What Changes While the Proxy is Running

While the Mouse Proxy is running, the mouse's input is entirely in your software's control:

- Software mouse input, such as [`km.move`](./km_api/mouse/axes/move.md) and
  [`km.click`](./km_api/mouse/buttons/click.md), and their KMBox Net and DHZBox equivalents, is ignored.
- [Locks](./km_api/mouse/axes/lock.md), [button locks](./km_api/mouse/buttons/lock.md), and
  [scales](./km_api/mouse/axes/scale.md) don't apply. The input you fetch is exactly what the mouse sent, and the
  `Output PC` receives exactly what you modify it to.
- [Mouse Output Humanization](./api_tweaks.md#mouse-output-humanization) is not used.
- The [Axis State Change Callback](./km_api/mouse/axes/axis_state_change_callback.md) and
  [Button State Change Callback](./km_api/mouse/buttons/btn_state_change_callback.md) stop reporting, as `fetch` already
  provides the same input. The [Hardware Output](./ferrum_api/output.md) still reports what the `Output PC` receives.
- Keyboard and controller APIs are unaffected.

## Troubleshooting

- **`fetch` always returns an empty list:** the proxy can't start until the mouse has sent input since it was connected,
  as Ferrum needs to know the format of the mouse's reports. Move the mouse, then call `start` again. Alternatively,
  enable [Allow Input Before First Device Report](./api_tweaks.md#allow-input-before-first-device-report).
- **The proxy keeps running after my software closes:** closing the serial port doesn't stop the proxy. Call
  [`stop`](./mouse_proxy_api/stop.md) before exiting, or the mouse stays delayed, and other mouse APIs stay disabled,
  until the proxy is stopped, or the mouse is reconnected.
- **Some modifications don't take effect:** they arrived after their slots were sent. See
  [Choosing a Window Size](#choosing-a-window-size).

## Examples

### Pseudocode

```python
# Request a 10ms = 80 microframe window, so Ferrum will hold 10ms of input that can be modified.
mouse_proxy.start(80)

loop:
    # Request the most recent input. Ferrum will send up to 10ms of raw input over the serial port.
    # This is the input the user made on their mouse, one frame per 125us.
    # ex: (1, 2, 0, 0) represents 1 unit right, 2 units down, no scroll, no buttons pressed.
    frames = mouse_proxy.fetch()

    # Re-send the input received, but modified. This is what the Output PC will see.
    # ex: In this case, mouse movement was inverted.
    mouse_proxy.modify([(-x, -y, scroll, buttons) for (x, y, scroll, buttons) in frames])

    # Fetch and modify must be called at least every 10ms (window size), minus the time it takes them to get to and
    # from Ferrum. Any slower, and some input will be sent unmodified.
    # So sleeps are for 5ms, giving ample headroom.
    sleep(5ms)

# Now that the program is closing, we stop the proxy (optional, but recommended).
mouse_proxy.stop()
```

### Python

This example inverts all of the user's mouse movement for 5 seconds. Remember to change `COM17` to the serial port
Ferrum is using.

```python
import serial
import time
import ast

with serial.Serial("COM17", 9600, timeout=1) as ser:
    # Disable command echoing, making responses easier to parse.
    ser.write("km.echo(0)\n".encode("utf-8"))

    ser.write("mouse_proxy.start(80)\n".encode("utf-8"))
    ser.read_all()  # Flush

    start = time.time()

    while time.time() - start < 5.00:
        ser.write("mouse_proxy.fetch()\n".encode("utf-8"))
        window = ser.read_all().decode("utf-8").rstrip("\r\n")
        inputs = ast.literal_eval(window)
        if len(inputs) == 0:
            continue

        response_frames = []
        for entry in inputs:
            x = entry[0]
            y = entry[1]
            scroll = entry[2]
            buttons = entry[3]
            response_frames.append(f"({-x},{-y},{scroll},{buttons})")

        response = "[" + ",".join(response_frames) + "]"

        ser.write(f"mouse_proxy.modify({response})\n".encode("utf-8"))

    ser.write("mouse_proxy.stop()\n".encode("utf-8"))
```

## Footnotes

Exposing this API over the serial port isn't the best developer experience, as it requires string parsing on both ends.
It is planned for access to be added through an SDK that directly interfaces the driver. Feel free to reach out via
[Credits and Contact](../credits_and_contact.md) if you have any suggestions or requests.
