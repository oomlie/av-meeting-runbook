# Live troubleshooting

Decisions while the meeting is running. Optimize for keeping the meeting
usable, not for a clean root cause. Fix causes after the meeting.

## Guiding rule

Every minute spent troubleshooting live is a minute the audience is not
getting content. If a swap fixes it, swap first and diagnose later.

## Audio

**Remote attendees can't hear the room.**

1. Confirm the room mic is not muted at the platform and at the room
   console.
2. Speak into the mic and watch the room console input meter. If flat,
   swap to the presenter laptop's headset and continue.
3. If the room speaks and remote hears intermittent audio, ask a co-host
   to check network. Have the speaker slow slightly.

**Room can't hear remote attendees.**

1. Confirm the room speakers are unmuted and volume is reasonable.
2. Have someone speak on the remote side. If nothing plays, restart the
   room console audio device from Settings.
3. If restart is not viable mid-session, fall back to the presenter
   laptop's speakers connected to the room speakers or a portable
   Bluetooth speaker.

**Echo.**

1. Almost always caused by two devices in the same room joined to the same
   meeting. Find the second device (the presenter's laptop is the usual
   culprit) and mute its microphone and speaker.
2. If echo persists after that, the room's echo cancellation may be
   struggling. Reduce room speaker volume; increase mic-to-speaker
   distance if possible.

## Video

**Camera not framing correctly.**

1. Fall back to a fixed preset instead of auto-framing.
2. If the camera is dark or frozen, restart the room console. If still
   bad, swap to a laptop camera.

**Screen share not visible remotely.**

1. Confirm the correct display or window is being shared, not just the
   sharing menu.
2. If content is legible in the room but pixelated remotely, drop the
   shared window to a smaller resolution.

## Connectivity

**Room drops from the meeting.**

1. Wait 30 seconds; auto-rejoin usually works.
2. If not, rejoin from the room console. Keep the presenter laptop in the
   meeting to hold the room's slot.
3. If both drop, escalate to the network team while running the meeting
   from a mobile hotspot on a laptop.

**Recording indicator disappears.**

1. Restart recording. Note the time; the earlier segment is usually saved.
2. Announce briefly that recording was restarted so anyone speaking during
   the gap knows.

## Guest speaker issues

**Guest freezes on their own device.**

1. Mute their audio at the meeting level.
2. Announce a short pause. Ask them to rejoin from a different device or
   dial in for audio.

**Guest slides won't load.**

1. Load the local backup copy from the presenter laptop.
2. Advance on their cue.

## When to end early

If the meeting cannot be recovered after two rounds of fallbacks, end
early and reschedule. Do not burn 30 minutes of the audience's time
hoping. Note the issue in the ticket queue and start the actual fix as
its own work.
