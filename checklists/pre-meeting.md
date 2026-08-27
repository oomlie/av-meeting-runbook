# Pre-meeting checklist (T-30 minutes)

Walk into the room 30 minutes before start. If you cannot get 30, get 15
and skip the polish steps.

## Room hardware

- [ ] Room controller (Logitech Tap or equivalent) is awake and on the
      home screen. If not, tap the screen; if still dark, check the PoE
      run.
- [ ] Room camera (Rally / Rally Bar) is powered and the preview shows a
      clean shot. Pan and tilt to the default preset if it drifted.
- [ ] Microphones present at each position around the table. Confirm no
      mute LED (or the exact opposite, depending on the platform version;
      test speech).
- [ ] Ceiling / room speakers audibly play the sign-in test tone. If not,
      restart the room console and try again before you swap cables.

## Network and account

- [ ] Room account signed in to the meeting platform.
- [ ] Wi-Fi and wired both online. Prefer wired for the host machine.
- [ ] Producer laptop signed in with the account that scheduled the
      meeting, so you can control it as host.

## Meeting configuration

- [ ] Meeting appears on the room controller. If not, resync the calendar
      from Settings.
- [ ] For Teams: lobby, recording, and captions configured per policy.
- [ ] For Zoom: waiting room, recording, and interpretation configured per
      policy.
- [ ] If streaming to a broader audience, confirm the stream key or event
      link is loaded and the destination is receiving a test frame.

## Camera and audio pass

- [ ] Sit in the presenter position. Confirm the auto-framing camera locks
      onto you within a few seconds. If not, fall back to a fixed preset.
- [ ] Speak at normal volume. Watch the input meter climb into the target
      band, not clipping.
- [ ] Have a colleague join the meeting from another room or their laptop.
      Confirm both directions of audio, no echo, and no self-noise.
- [ ] Check screen share from the presenter laptop. Test both content
      share and camera-in-share modes if the speaker plans to use both.

## Guest speaker prep

- [ ] Guest confirmed arrival time and location.
- [ ] Slides received in the final format. Loaded on the presenter laptop.
- [ ] Guest microphone confirmed (lav or handheld). Batteries fresh; spare
      set on the table.
- [ ] Walkthrough scheduled 10 minutes before start. See
      [guest-speaker-brief.md](guest-speaker-brief.md).

## Nice to have if time allows

- [ ] Chairs squared to the table.
- [ ] Whiteboard cleaned (guest speakers sometimes use it).
- [ ] Room temperature reasonable; recirculating air on.
- [ ] Water for the speaker.
- [ ] Signage on the door if the meeting is a broadcast.

## Escalation

If a critical component is dead 15 minutes before start:

- Room camera dead → fall back to a laptop with a USB webcam; escalate the
  camera fix as a separate ticket.
- Room mic dead → use the presenter laptop's headset for audio.
- Room controller dead → run the meeting from the presenter laptop with an
  HDMI capture to the room screen.

Do not troubleshoot past T-5. Cut over to the fallback and diagnose the
original after the meeting.
