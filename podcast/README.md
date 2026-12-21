# Audio course player

A small phone web player for the audio episodes made from the BlueDot Technical AI Safety notes
(units 1 to 5, plus one whole-course episode). The episodes are NotebookLM Audio Overviews generated
from the notes in `courses/bluedot-technical-ai-safety/` and the course's source articles.

## What it does

- Pick a chapter, play and pause, skip back or forward 15 seconds, scrub, change speed.
- Remembers the position in every chapter and reopens where you stopped.
- If the stream drops, it reloads and carries on from the saved position.
- Lock-screen controls on iPhone (play, pause, 15-second skips).
- Voice notes: tap **Voice note**, speak, save. Each note keeps the chapter, the position and the
  transcript of roughly the 75 seconds before it.
- **Export notes for Claude** shares one Markdown file (every note with its context) plus the recordings.

Notes are stored only in the browser on the phone. Export them before clearing Safari's website data.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole player (HTML, CSS, JS in one file) |
| `episodes.json` | The chapter list: id, title, subtitle, audio file |
| `audio/<id>.m4a` | One audio file per chapter |
| `transcripts/<id>.json` | `{ "segments": [{ "start", "end", "text" }] }`, machine transcribed with whisper |
| `serve.py` | Local test server with HTTP Range support (needed for seeking) |

## Run it locally

```bash
python3 podcast/serve.py 3331 podcast
```

Then open http://localhost:3331/.

## Add an episode

Put the audio in `audio/`, add a line to `episodes.json`, and (for note context) add a transcript in
`transcripts/` with the same id.
