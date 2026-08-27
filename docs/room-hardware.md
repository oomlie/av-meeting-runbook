# Room hardware

Operational notes on Logitech room hardware as used for hybrid corporate
meetings. Written from experience with Rally, Rally Bar, and Tap, but most
of it generalizes to other conference-room bars.

## The pieces

- **Room compute.** Either a Logitech room appliance (Rally Bar has
  built-in compute) or a small NUC-class device running the Teams Rooms /
  Zoom Rooms application. This is where the meeting client actually runs.
- **Camera.** The bar's built-in camera or a separate Rally camera.
  Handles framing, PTZ, and speaker tracking.
- **Microphones.** Bar-integrated array, ceiling arrays, or table mic
  pods. Which one is dominant depends on the room and the day.
- **Speakers.** Bar-integrated speakers or ceiling speakers connected to
  the room compute.
- **Room controller.** Logitech Tap or equivalent touch controller. This
  is the interface everyone in the room touches.
- **Room display.** One or two large screens showing content and remote
  participants.

## What goes wrong first

- **Cables.** HDMI and USB cables that get flexed daily fail long before
  the hardware does. Cable failure looks like intermittent audio, no
  video, or the camera not detected. Always keep spares near the room.
- **Firmware drift.** Room devices update on a schedule; if that schedule
  is broken, features that used to work will silently regress. Check the
  admin portal for pending updates once a week.
- **Sign-in expiry.** The room account's credentials expire on the same
  cycle as any other Entra account. Set a reminder before the expiry hits;
  reauthenticating a room account from the on-screen keyboard is painful.

## Framing behavior

Modern bars do "auto-framing" that follows whoever is speaking. It works
well for a table of quiet people; it can pan wildly if two people speak in
turn, or if there's noise off-camera.

For a session with a single presenter at a podium, lock the camera to a
preset. Auto-framing is a footgun in that scenario.

## Speaker isolation

Ceiling mic arrays are excellent for a static room but often
over-attenuate someone who paces. If the speaker moves, hand them a lav or
a handheld and mute the ceiling array to avoid comb filtering.

## Common bad states and quick recovery

| Bad state | Quick recovery |
|---|---|
| Room controller shows *No calendar events* | Sign out and back in on the room account, or resync the calendar. Meanwhile, dial into the meeting manually from the console. |
| Camera preview is black | Restart the room console; if still black, swap to a laptop with a USB webcam. |
| Remote audio choppy | Move the meeting to the wired network or a stronger AP. If it started fine and degraded mid-session, suspect a Wi-Fi congestion issue. |
| Screen sharing works locally but not remotely | Reshare, ensuring the correct display or window is targeted. |
| Presenter's laptop dropped | Reconnect and rejoin from the room console rather than the laptop; the room account is more reliable. |

## Cleaning and physical care

- Wipe the controller screen and the mic pods between all-hands sessions.
- Do not spray cleaner directly onto anything; use a damp microfiber
  cloth.
- Rotate table mic pod batteries even if they still work; they degrade
  quietly and fail live.
