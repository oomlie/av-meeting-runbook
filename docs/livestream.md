# Livestream

Notes on running a meeting that is also broadcast to a broader internal or
external audience.

## Why livestream at all

Meetings scale poorly past a few dozen active participants. Livestream
lets hundreds or thousands passively watch, chat, and ask questions
without adding load to the room platform.

Signs a meeting should be a livestream:

- Attendance likely to exceed the platform's interactive-participant
  limit.
- Q&A can be handled asynchronously (chat, Slido).
- Presentation is one-to-many rather than many-to-many.

## Building blocks

- **Source.** The meeting room or the meeting platform, whichever produces
  the best audio/video for the audience.
- **Encoder.** A dedicated capture and encode step, often a small
  appliance or software (OBS on a producer laptop, a hardware encoder if
  this is frequent).
- **Destination.** Company Teams live event, Zoom webinar, or an internal
  RTMP endpoint that feeds a portal.
- **Audience view.** Where viewers actually watch. Almost always different
  from where the presenters are.

## Pre-flight

- [ ] Encoder is signed in and stream key is loaded.
- [ ] Destination shows a test frame from the encoder before the audience
      is invited to watch.
- [ ] Audio levels checked at the destination, not just at the source.
      Cloud pipelines can crush or clip audio in transit.
- [ ] Captions configured if required by policy.

## Latency expectations

- Set the audience's expectations. Livestreams are typically 15 to 60
  seconds behind the room.
- Do not read chat questions verbatim in the same second they arrive;
  attendees can't tell whether you saw theirs unless you name-check.

## Q&A patterns that work

- Curated. A colleague scans chat and reads the best questions aloud after
  batching. Best for large audiences.
- Slido or a similar tool. Attendees upvote; the top questions rise. Works
  when the audience is engaged and the topic is broad.
- No live Q&A. Collect questions in a form and answer in a follow-up doc.

## Failure modes

- **Encoder loses connection to destination.** Restart the encoder; keep
  the meeting running so the room and attendees don't notice. Announce
  when the stream is back if the outage was long.
- **Audio drift.** Reboot the encoder input between sessions if drift is
  chronic; long-running captures accumulate desync.
- **Wrong scene live.** Always default to a safe scene (title card,
  holding music) so a mis-click doesn't reveal a private slide.

## After the stream

- [ ] Save the recording separately from the meeting recording. They serve
      different audiences.
- [ ] Post the archive link in the same place attendees found the live
      link.
- [ ] Note attendance and any technical issues in a running log so the
      next producer benefits from what went wrong today.
