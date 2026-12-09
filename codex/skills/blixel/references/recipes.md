# Recipes

`$MEETING_ID` is `meeting_id` from `blixel room current`, read fresh each time.

## Summarise a call

1. Find it. Use `room current` → `transcription.transcript_id` for the call in
   progress (with none, check `transcription.state`: `off` means the person has
   to capture the Transcript from the Capture control; `starting` or `failed`
   means it isn't being written yet), or `transcript list` to match `room_name`
   and `started_at` for a past call.
2. `blixel transcript export <id> --format md`. This is the whole transcript as
   of now in one read.
3. Summarise: decisions, action items with owners, open questions. Attribute by
   `speaker_name`, and say where `gap` or `paused` stretches left holes.
4. If the person wants it in the call's chat, show the text, get a yes, then
   `chat send` with a fresh `uuidgen` request id. Check that `room current` still
   shows the same `meeting_id` first.

## Summarise a call with screenshots

1. `blixel meeting list --since <ISO time>` and pick the meeting by `room_name`
   and `started_at`. Note any `sources` other than `available`.
2. `blixel meeting show <meeting_id>`: the whole call as one timeline of speech,
   shares, annotations, chat and events. Skip kinds you don't know.
3. For the pictures: `recording frame --annotation <source.annotation>` for each
   mark people drew, and `recording frame --at <at> --meeting <meeting_id>` for
   a moment worth showing (a `share_started`, a decision in `speech`). Look at
   each `path`.
4. Summarise as above, placing each screenshot by its `frame_at`, and say which
   sources were `expired`, `none` or `unavailable`.

## Find what was said about something

`blixel transcript search "every word"` across all transcripts, newest first.
Each hit has `transcript_id` and `offset_ms`. For context around a hit,
`transcript read <transcript_id>` and page to the nearby `offset_ms`. Quote
`speaker_name` and the time (`at`).

## Search the transcript, then ask for the frame

For "what was on screen when she said …":

1. `blixel transcript search "every word"` and pick the hit; keep its `id`.
2. `blixel recording frame --record <id>` writes the screen shown when it was
   said. On `ambiguous_sharer`, show the person the `context.sharers` and retry
   with `--sharer` for the one they mean.
3. Look at the image at `path` and answer from it, quoting the utterance.

`no_recording` means no screen was shared then, or its screens weren't recorded.

## Fix the error someone pasted

1. `blixel chat search "<terms>" --meeting-id <meeting_id>` and pick the message;
   take the error from its `text` exactly, and keep its `received_at`.
2. `blixel recording frame --at <received_at> --meeting <meeting_id>` writes the
   screen shown when it arrived. On `ambiguous_sharer`, ask which share they mean
   and retry with `--sharer`.
3. Look at the image at `path` and fix the error from both.

`no_recording` means no screen was shared then, or its screens weren't recorded:
work from the message alone and say so.

## Look at my screen now

1. `blixel recording frame --latest`: the newest frame of the meeting being
   recorded, up to its last complete second. While recording is paused it is an
   older frame, so check `frame_at`. Look at the image at `path`.
2. With several shares live it fails with `ambiguous_sharer`. For the person's
   own, take the segment with `is_local: true` from
   `blixel recording list --meeting <meeting_id>` and pass `--segment <segment_id>`.

`no_recording` means nothing is being recorded or shared (screens are recorded
only while the meeting is captured with "Shared screens and annotations"
chosen), or the share just began: try again a second later. Before asking, `room
current` shows `recording.state`; `off` or `paused` means the person needs the
Capture control, unless `recording.reason` is `low_disk_space`: the app holds
screens until there is disk space; say so.

## Read a past meeting's chat

`blixel chat read --meeting-id <meeting_id>` with a `meeting_id` from
`meeting list`, app open or closed. A meeting's chat is stored while Chat is in
what it captures, from joining with "Keep chat for every meeting, even when not
capturing" on (Settings › Capture › Chat, the default), and kept 90 days, so a
meeting with `sources.chat` of `none` has none to read.
`blixel chat search "<terms>"` finds stored messages across meetings; narrow it
with `--meeting-id` or `--sender`.

## Follow a live call

For "follow the call" or "keep an eye on the meeting". Run each follow so its
lines reach you as they come (see Following in SKILL.md).

1. `blixel room current` for `meeting_id`. Check `transcription`, `recording`
   and `chat`: the follow carries only what the meeting keeps.
2. `blixel meeting follow <meeting_id> --human`, with `--include` only if the
   person named some kinds. It starts now; the past is `meeting show`.
3. Keep the last `after <n>` line. If the follow stops before the meeting
   ends, start it again with `meeting follow <meeting_id> --human --after <n>`,
   never `--current`.
4. It exits 0 when the meeting ends. `app_unavailable` means it ended with no
   end recorded. On `cursor_expired`, run `meeting show <meeting_id> --since
   <when you stopped>` for what was missed, then follow again without
   `--after`. Stop it with SIGINT when no longer needed.

## Read the transcript and follow it

Only when the person asks for both:
`blixel transcript follow <transcript_id> --from-start` prints the whole
transcript, then each record as it is written, with no gap. Keep the last
record's `id`; to resume, `transcript follow <transcript_id> --after <id>`. It
exits by itself after `ended`. For the whole meeting so far and then live,
`meeting follow <meeting_id> --human --from-start`.

## Catch up on the chat

1. `blixel room current` for `meeting_id`.
2. `blixel chat read --meeting-id "$MEETING_ID"` and summarise `messages` by
   `sender_name`. If `evicted_count` is above 0, say the oldest messages are no
   longer kept.
3. Keep the last `sequence`. Next time, `chat read --after <sequence>` returns only
   what is new; after `cursor_expired`, read again without `--after`.

To keep watching the chat only, `blixel chat follow --meeting-id "$MEETING_ID"`
in the background, starting after the last message read:
`--after <last sequence>` (or `--after -1` if there was none). Without `--after`
it starts now. It stops by itself when the call ends.

## Share a window

1. `blixel window list --meeting-id "$MEETING_ID"`.
2. Match the person's description against `app` and `title`. If several match
   or none do, show the candidates and ask.
3. `blixel window share <handle> --meeting-id "$MEETING_ID"` → `started` or
   `already_sharing`.
4. Confirm with `window status`: `publication: "live"` means others are seeing it.

To stop everything shared, take `shares` from `window status` and run
`window unshare` for each handle.

## Notice when someone joins

1. Get their `participant_identity`: their `speaker_identity` in a transcript is
   the same value, as is the identity on a `participant.joined` seen for them
   before.
2. `blixel event watch --type participant.joined` in the background, and read
   lines as they arrive; the first is `watching`. Keep the last `after`; if
   the watch stops, start it again with `--after <it>`.
3. When `data.participant_identity` matches, tell the person. Stop the watch with
   SIGINT when done.

## Who is in a room

`blixel room list` → find the room by `name` → `blixel room presence <id>`.
Report the names and the `observed_at` time. If no one is listed, say the server
reports no one, not that the room is empty.

## Make a room and hand out its link

1. Check `blixel room list` for a room with that name already. Names aren't
   unique, so ask before making a second one.
2. `blixel room create "<name>"`, with `--policy allowlist` if only admitted
   people should get in. Keep `id` from the result.
3. `blixel room invite <id>` → give the person `url`. Post it somewhere else only
   if they ask: anyone holding it can ask to join.

The CLI can't join the room. The person opens the link, or picks the room in the
app.

## Switch servers

`blixel connection list` shows each connection's `name`, `server` and `active`.
Use `--connection <name>` for one command, or `blixel connection use <name>` to
change the default (a local change, but tell the person).

## Run something when a call's transcript ends

1. Agree on the script with the person, for example `~/bin/blixel-notes.sh`:

   ```sh
   #!/bin/zsh
   mkdir -p ~/Notes/Blixel
   blixel transcript export "$BLIXEL_TRANSCRIPT_ID" --format md > ~/Notes/Blixel/"$BLIXEL_TRANSCRIPT_ID".md
   ```

   Make it executable. For one room only, get its id from `blixel room list`.
2. With their yes:
   `blixel hook add notes --type transcript.ended [--room <room-id>] --command ~/bin/blixel-notes.sh`
3. With Blixel open, `blixel hook test notes --wait` runs it on the newest ended
   transcript. Check `result`; if it isn't `ok`, read the `log` file.

Hooks run only while Blixel is open. The person can also manage them in
Settings › Hooks.

Only a meeting captured with its transcript has a `transcript.ended`; to act
after every meeting, use the next recipe.

## Run something when a call ends

1. Agree on the script with the person, for example `~/bin/blixel-meeting.sh`,
   which saves the whole meeting's timeline:

   ```sh
   #!/bin/zsh
   mkdir -p ~/Notes/Blixel
   blixel meeting show "$BLIXEL_MEETING_ID" > ~/Notes/Blixel/"$BLIXEL_MEETING_ID".jsonl
   ```

   Make it executable.
2. With their yes:
   `blixel hook add meeting --type meeting.left [--room <room-id>] --command ~/bin/blixel-meeting.sh`
3. With Blixel open, `blixel hook test meeting --wait` runs it on the newest
   `meeting.left` event. Check `result`; if it isn't `ok`, read the `log` file.
