# Episode scripts

Put one script per episode here as `scripts/YYYY-MM-DD-<feed>.json`. The
publisher on the home cluster (jmteal/LocalAICluster, `jimsnews/`) voices
every script whose `episodes/<guid>.mp3` doesn't exist yet, then commits the
MP3, `transcripts/<guid>.txt`, the feed item and an `index.html` entry in
one commit. Files in subfolders (like `examples/`) are ignored.

## Format (schema 1)

| Field | Meaning |
|---|---|
| `schema` | Always `1`. |
| `date` | `YYYY-MM-DD`, the episode's date. |
| `feed` | `daily`, `ai` or `weekly`; `feeds.json` maps it to the RSS file. |
| `guid` | Unique id, lowercase letters, digits and `-`, e.g. `ai-2026-12-10`. Also the MP3 and transcript name. |
| `title`, `description` | Shown in the podcast app. Source names are added to the description. |
| `voices` | `{"A": {"name", "voice"}, "B": {...}}`, Kokoro voice ids. |
| `speed` | Kokoro speed, 0.5 to 2.0 (usually `1.0`). |
| `pause_ms` | `turn`: silence between lines (default 350). `segment`: between segments (default 900). |
| `segments` | `[{"id": "open", "lines": [{"speaker": "A", "text": "..."}]}]`, in order. |
| `sources` | `[{"name", "url"}]`. Only names reach the feed. |

Text is plain speech: numbers spelled as spoken, each line under about 400
characters. See `examples/2026-12-10-ai.json`.

The page is public, so a script should hold nothing that isn't meant for it.
