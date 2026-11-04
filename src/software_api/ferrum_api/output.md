# Hardware Output

**NOTE:** This is a beta feature. The API is subject to change, and is only intended for debugging (ergo it being so
unpolished).

The `ferrum.output` command reports the exact mouse frames that the Output PC received from the board. These frames
include both physical input and software input, after all locks, scales, and Mouse Proxy API changes have been applied.

This differs from the [Axis State Change Callback](../km_api/mouse/axes/axis_state_change_callback.md), `km.axes`, which
only reports the physical input received from the mouse.

A frame is only reported once the Output PC has successfully received it. Frames that were discarded before being sent
are not reported.

Calling the command with no arguments will return whether the output is enabled (`1`) or disabled (`0`).

Calling the command with one argument will either enable (`1`) the output, or disable (`0`) it. Any other argument is
ignored.

## Output Format

Up to once per millisecond, while frames are being received by the Output PC, the following text is sent:

`MouseOutput(sequence, [(frame, x, y, scroll, buttons), ...])`

On the serial port, this is followed by the usual `\r\n>>> `.

<center><b>Output Values</b></center>

| Value    | Meaning                                                                                                |
| -------- | ------------------------------------------------------------------------------------------------------ |
| sequence | Counts from `0` to `255`, then wraps back to `0`, increasing by 1 for each line sent by the board.     |
| frame    | The USB frame the Output PC received the frame in. Every frame is listed, even when it has no movement. |
| x        | The horizontal movement in the frame.                                                                  |
| y        | The vertical movement in the frame.                                                                    |
| scroll   | The scroll wheel movement in the frame.                                                                |
| buttons  | The buttons held during the frame, with each button's number being its bit number.                     |

If the sequence skips a number, then a line of frames was lost, either due to the board's connection being overloaded,
or the socket's data being lost.

The `frame` number counts upward from an arbitrary point, by one for each USB frame. High-Speed mice have a USB frame
every 125 microseconds, while Full-Speed and Low-Speed mice have one every millisecond. A gap in the numbers means that
no frame was sent during that time. A number can be off by one if the board was busy when the frame was received.

As lines are sent at most once per millisecond, they arrive up to about a millisecond after the frames were received.

Movement beyond `-32768` to `32767` on the x or y axes, or beyond `-128` to `127` on the scroll wheel, is reported as the
nearest value in that range.

## Using the Serial Port

The serial port's output is disabled when the port is closed, so it must be enabled again after reopening the port.

## Using a Net Socket

The same commands can be sent as plain text in a UDP datagram to the IP and Port shown in the app's Net API settings.
Each datagram holds one command, and each line of output is sent as its own datagram. Unlike the serial port, there is no
line ending or `>>> ` prompt.

Sending `ferrum.output(1)` sets the socket that sent it as the one receiving the output. Only one socket can receive the
output at a time, so this replaces any socket that was previously receiving it. This is separate from the serial port,
which can receive the output at the same time. There is no response to this command, other than the output starting.

`ferrum.output()` responds with whether the socket that sent it is the one receiving the output (`1`) or not (`0`).

`ferrum.output(0)` stops the output for whichever socket was receiving it. There is no response to this command.

Since a socket has no way of notifying the board when it closes, software should always send `ferrum.output(0)` before
exiting. Otherwise the board keeps sending output until a new socket subscribes, or the app's Net API settings change.

## Examples

### Enabling the Output on the Serial Port

Input:
```python
ferrum.output(1)
```

Output:
```python
ferrum.output(1)
>>> MouseOutput(0, [(8016, 1, -2, 0, 0), (8017, 2, -1, 0, 0), (8018, 0, 0, 0, 1)])
>>> MouseOutput(1, [(8024, 0, 0, 0, 0)])
>>>
```

### Enabling the Output on a Net Socket

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
address = ("127.0.0.1", 50000)  # The IP and Port shown in the app.

sock.sendto(b"ferrum.output(1)", address)
print(sock.recv(4096))  # b'MouseOutput(0, [(8016, 1, -2, 0, 0)])'

sock.sendto(b"ferrum.output(0)", address)
```
