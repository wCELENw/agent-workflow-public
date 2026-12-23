---
name: local-meeting-transcription
description: "Use when transcribing or diarizing meeting audio locally."
---

**Workflow boundary.** Apply the approved task, project rules and current scoped workflow. Recipes are not permission for access, installation, service changes, game or saves, deployment, publication, credentials, commits or nested agents. A leaf expert requests other disciplines through the coordinator; preserve independent acceptance when required. Stop at an unapproved action. Recordings, rosters and transcripts are private: use only explicitly authorized inputs, destinations and recipients; local processing is not permission to access, record or transmit them. No voice enrollment without a new request.

# Local meeting transcription and diarization

For recorded calls (mono WAV, 16 kHz typical) that must stay on the machine: CPU faster-whisper + sherpa-onnx diarization, no cloud.

## Procedure
0. Audio the owner sends in Telegram lands in `$HERMES_HOME/cache/audio/audio_*.ogg` (opus 48 kHz); convert: `ffmpeg -i in.ogg -ac 1 -ar 16000 in.wav`. A test run on such a file must not create a meeting record.
1. Inspect input first: channels, rate, duration, and any roster/metadata next to the WAV. One mixed channel means diarization is needed; per-participant tracks mean it is not.
2. Use the existing authorized environment; no new venv, dependency install or copy of recording without authorization. Never write production recordings or data during a test.
3. Diarize: `sherpa-onnx` `OfflineSpeakerDiarization` with segmentation `sherpa-onnx-pyannote-segmentation-3-0` and embedding `wespeaker_en_voxceleb_resnet34_LM.onnx` (k2-fsa GitHub releases). Run both threshold clustering (auto speaker count) and forced `num_clusters`; compare.
4. Transcribe with faster-whisper (`word_timestamps=True`, same model as the project) and cache the words to JSON, so threshold/cluster reruns skip the 30+ min STT. Make the output dir a parameter: a script with hard-coded `out/` paths silently writes a second recording's results over the first one's folder. Assign each word to a speaker by time overlap, merge into `[mm:ss] Спикер N: ...` turns.
5. Report: turns verbatim, timings as share of audio length, RAM, install size, honest quality call. A short recording with little speech proves nothing — say so and ask for a 10+ min, 3+ speaker recording before integrating.

## Facts measured on CPU (8 threads)
- Diarization ~5% of audio length, ~200 MB RAM; models ~60 MB; no PyTorch, no HF token.
- whisper large-v3-turbo int8 ~35% of audio length incl. load, ~1.9 GB RAM; on a 69-min call ~48% of length.
- 69-min mixed-channel conference call: diarization ~10% of length, peak RSS ~2.5 GB.

## Quality on long calls
- Default threshold clustering over-splits a long multi-person conference call badly (≈46 clusters for ~8–10 real people): turn boundaries are right, but one person gets several speaker ids. Before judging the stack, rerun from cached words with a higher threshold (e.g. 0.8) and with forced `num_clusters` ≈ roster size.
- Threshold 0.8 fixes over-splitting (≈7 clusters) but then merges similar voices (two women into one id), because conferencing codecs flatten timbre. When threshold and forced count give the same split, that is the model's ceiling on this audio, not a tuning problem. Recommend active-speaker events (below) over pyannote for names.

## Names from the conferencing app (preferred for multi-person calls)
The app already knows who speaks; acoustic diarization cannot give names. Recipe (implemented in the Assistant Dion recorder):
1. Recorder tick (1 s): read tiles carrying the active-speaker marker (Dion: `data-testid="green-frame"` on/inside `div[username][userid]`; check both `matches` and `querySelector`), drop the bot's own name.
2. On change of the speaking set, append `{"t": sec since recording start, "names": [...]}` to `speakers.jsonl` beside the WAV. Guard the read so a failure never stops audio recording.
3. Transcribe with `word_timestamps=True`; give each word to the speaker active at its midpoint + `SPEAKER_LAG_SEC` (calibration knob, start 0); several active → first; none → previous speaker. Merge into `[mm:ss] Имя: текст`.
4. Fall back to plain text when `speakers.jsonl` is missing or the audio split into several segments (times are relative to segment 0).
5. If a separate live meeting test is authorized, verify: `speakers.jsonl` non-empty, names match turns; tune the lag if labels slip by 1–2 s. A selector known only from an old spike is unverified until a live room confirms it.

Live-room limits of frame-only labels:
- The frame switches with ~1–2 s lag and not on pauses, so frame-only labels cut phrases mid-sentence. Cut turns on diarization segments (pauses) instead and use the frame only for the name.
- A shared in-person room tile is one participant for the app: everyone in the room gets the room's name. Only acoustic clustering can split it, and only into anonymous voices.

## Hybrid: diarization turns + frame names (fixes both limits; owner-accepted, in Assistant `meetings/voices.py`)
Inputs: whisper words (`vad_filter=True`) + sherpa segments (threshold 0.8) + `speakers.jsonl`. Cache both words and segments to JSON in the spike so naming reruns take seconds.
1. For each diarization segment, sample the active frame every 0.25 s at `t + LAG` (LAG 1.5 s: the frame lights after speech starts).
2. Room tile = tile with the most samples over all segments (`ponytail:` heuristic; take from config if wrong).
3. Segment name = top tile if it is a remote participant AND covers >= SHARE (0.7) of the segment; else room. Room segments become `<room> · голос N`, N = voice cluster ranked by room speech time.
4. Words go to the segment with max overlap; no overlap = drop (silence hallucination). Merge consecutive same-label words into `[mm:ss] label: text`.
5. Keep LAG, SHARE, threshold as named module constants (calibration knobs); fall back to frame-only labels if models are missing or diarization raises, so a transcript is never lost.
6. Send the owner the file; ask who voices 1–N are and where names are wrong. Voice numbers are not stable across meetings.

Owner preference: no voice enrollment/samples. Room people stay anonymous `голос N`; identity is inferred later at the data/analytics level. Do not propose enrollment again unless asked.

Pitfalls:
- Do not name a whole voice cluster by majority frame over all its speech: the room tile dominates the vote, and remote participants whose voices cluster with room voices vanish into `голос N`. Name per segment.
- SHARE 0.7 can drop genuine short remote replies into room voices; if a remote participant's line count falls sharply vs the plain per-segment majority, lower SHARE.
- When re-running, use a separately authorized output path and distinguish old from new output by provenance; never delete files without a named approved cleanup.

## Pitfalls
- Inside a server process run diarization in a child process, never `asyncio.to_thread`: sherpa-onnx `process()` keeps the GIL (probe: 180 s audio, one 4.9 s gap) and freezes the whole event loop for minutes on a long call. faster-whisper releases the GIL (probe gap 0.1 s), so a thread is enough for it.
- Skip the `3dspeaker campplus` embedding: it splits one speaker into several mid-sentence.
- Diarization gives anonymous speakers. Mapping to a roster is reliable only with 2 people; for names, log the conferencing app's active-speaker events during recording and match by time.
- Whisper invents text on silence (fake subtitle credits at the end). Use `vad_filter=True` or drop words outside detected speech; if the same STT function serves other inputs (voice messages), changing it is the owner's decision.
- Newer PyAV in a fresh venv can break faster-whisper file decoding: load audio with `soundfile` and pass a numpy array.
- pyannote community-1 (PyTorch ~2 GB + HF token) only as a comparison when the sherpa stack fails on a long meeting.
- Keep CPU threads within the machine limit (whisper `cpu_threads`, sherpa `num_threads`). In the Assistant: meeting child 8 (whisper then sherpa, sequential) + in-server voice-message whisper 4 = 12.
- Never run sherpa diarization inside the server process, not even in `asyncio.to_thread`: `OfflineSpeakerDiarization.process` holds the GIL and freezes the event loop for ~1/40 of the audio length (minutes on a long call). Run the whole transcript step as a child process (`python -m <module> <id>`), lowered priority, kill the process tree on cancel. faster-whisper (CTranslate2) releases the GIL, so a short voice message may stay in a thread.
