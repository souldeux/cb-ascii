# cb-ascii

Watch a Chaturbate live stream as animated ASCII art in your terminal.

```
cbascii <room_name>                  # stream a room
cbascii <room_name> --color          # 256-color ASCII
cbascii --demo                       # animated test pattern, no network
cbascii --url <m3u8-or-file>         # render any HLS URL or local video
```

https://github.com/user-attachments/assets/c7f69db3-aad1-4d49-9e03-31e845b6f3c8


## Requirements

- `ffmpeg` / `ffprobe` (`brew install ffmpeg`)
- Python 3.9+ (stdlib only, no pip installs)

## Age verification

Chaturbate's API requires age verification for anonymous clients, so real
rooms need cookies from a verified browser session. Grab the `sessionid`
cookie from devtools (Application → Cookies → chaturbate.com) and either:

```
cbascii <room> --cookie 'sessionid=...'
export CBASCII_COOKIE='sessionid=...'
```

Cookies are only sent to chaturbate.com to resolve the stream URL — never to
the video CDN.

## Stream handling

The HLS master playlist URL from the API is single-use (a second fetch 403s),
so it's fetched exactly once to read the variant list. The lowest-resolution
variant that still covers your terminal width is selected — typically 240p,
which looks identical in ASCII and saves a lot of bandwidth.

Live HLS delivers frames in bursts, so playback is paced client-side: a
reader thread buffers `--buffer` seconds of frames and the renderer draws
them on a fixed clock. If the buffer runs dry it refills before resuming;
if it overfills (terminal slower than the stream), old frames are dropped
to stay near-live.

## Options

| Flag | Default | |
|---|---|---|
| `--color` | off | 256-color ASCII instead of grayscale |
| `--fps N` | 30 | target frame rate (lower it if your terminal lags) |
| `--buffer SEC` | 2.0 | seconds of frames buffered for smooth playback |
| `--width N` | terminal width | cap the render width |
| `--frames N` | ∞ | exit after N frames (testing/screenshots) |

Resizing the terminal mid-stream reconnects at the new size. `Ctrl-C` quits.

## Install

```
ln -s "$PWD/cbascii" /opt/homebrew/bin/cbascii
```
