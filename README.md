# AutoVidoGen Web Template Pipeline

This prototype replaces heavy Unity rendering with lightweight HTML/CSS/JS "scenes" that can be rendered deterministically inside a headless browser.  The pipeline is designed so each component can evolve independently while still plugging into the overall orchestrator.

## Components

1. **Template Engine (`web_pipeline/templates/`)**
   - Each template ships with `template.html`, `style.css`, `animation.js`, and `config.json`.
   - JavaScript files expose a global `TemplateEngine` object implementing `init`, `renderFrame`, `handleBeat`, and `finish`.
   - Templates operate at a fixed size of 1080×1920 and rely on injected beat/context JSON so they never depend on wall-clock timers.

2. **Template Manager (`web_pipeline/template_manager.py`)**
   - Discovers template folders, loads metadata, and instantiates randomized parameter sets (colors, particle counts, camera drift, etc.).
   - Supports direct selection by ID or weighted random choice via the `popularity` value in each config.

3. **Audio Analyzer (`web_pipeline/audio_analyzer.py`)**
   - Uses `librosa` to detect tempo, beat timestamps, and a crude "drop" index based on onset energy.
   - Writes analysis results to JSON so templates can stay in sync with the soundtrack.

4. **Headless Video Renderer (`web_pipeline/renderer/render_template.js`)**
   - Launches Puppeteer, loads the chosen HTML template, injects parameter + beat JSON, and runs deterministic frame stepping.
   - Streams PNG frames directly into FFmpeg (`image2pipe`) while simultaneously muxing the target audio file.

5. **Trend Finder (`web_pipeline/trend_finder.py`)**
   - Mirrors full-length tracks by combining Deezer's public chart metadata with a yt-dlp YouTube search so every pick has the complete waveform available.
   - Falls back to curated entries defined in `config/curated_tracks.json`, then any other local MP3/WAV, before synthesizing a placeholder tone as a last resort.

6. **Orchestrator (`web_pipeline/orchestrator.py`)**
   - The brains that ties everything together: pick a trend, analyze audio, instantiate template parameters, and invoke the renderer.
   - Produces uniquely named job folders under `output/` so experiments never overwrite each other.

## Quickstart

### Python dependencies

Use the existing project environment and ensure `librosa` (plus its transitive dependencies) is installed:

```bash
pip install -r requirements.txt  # or use poetry/pipenv per your setup
```

### Environment secrets (.env)

Copy the sample env file and fill in any uploader credentials or feature toggles:

```bash
cp config/.env.example .env
```

Notable keys:

- `AUTOVIDOGEN_CHART_TRACKS=1` keeps the chart ingestion loop active (enabled by default).
- `YOUTUBE_*`, `IG_*`, `TIKTOK_*` supply uploader OAuth secrets so finished clips can publish automatically.

### Policy links for TikTok review

TikTok's Content Posting API requires public Terms of Service and Privacy Policy URLs. This repo now ships ready-to-host copies under `docs/`. To publish them quickly:

1. Commit the `docs/` folder and push the repo to GitHub.
2. Enable GitHub Pages for the repository and set the source to the `main` branch `/docs` directory.
3. Use the resulting URLs (e.g., `https://<org>.github.io/<repo>/` for the landing page, with `#tos` and `#privacy` anchors) inside the TikTok developer console.

If you host elsewhere, simply upload `docs/index.html`, `docs/terms-of-service.md`, and `docs/privacy-policy.md` to any HTTPS-capable static site service.

### Node dependencies

Install Puppeteer + yargs for the renderer:

```bash
cd web_pipeline
npm install
cd ..
```

### FFmpeg

The renderer streams PNG frames into FFmpeg, so you need a local FFmpeg build on your `PATH`. On Windows you can grab the latest static build from [gyaanipedia.ffmpeg.org](https://www.ffmpeg.org/download.html) and add the `bin/` folder to the `PATH`. Alternatively pass an explicit binary when running the orchestrator:

```bash
python -m web_pipeline.orchestrator \
   --audio "licensed_music/curated/Vance Joy - Riptide.mp3" \
   --template neon_pulse \
   --output output \
   --ffmpeg "C:/ffmpeg/bin/ffmpeg.exe"
```

### Generate a video

```bash
python -m web_pipeline.orchestrator --audio "licensed_music/curated/Vance Joy - Riptide.mp3" --template neon_pulse --output output
```

By default the renderer honors each template's suggested duration (Neon Pulse ships with a 10-second loop) so you can preview results quickly. When you're ready to cover the full song, either pass `--full-track` or set an explicit clip length via `--duration 30`.

Helpful flags:

- Audio fades & gain: `--fade-in 1.2 --fade-out 1.2 --audio-gain 0.9`
- Duration helpers: `--duration 12` for quick looks or `--full-track` to cover the complete song.

The command will:

1. Analyze the audio file and emit `analysis.json` (beats, energy curve, drop time) in a fresh job directory.
2. Randomize the Neon Pulse template parameters.
3. Launch headless Chrome to render deterministic frames.
4. Ask FFmpeg to combine those frames with the source audio into a 1080×1920 MP4, complete with optional fade in/out and gain controls. Rendering progress is streamed from Puppeteer so long clips no longer look "stuck".

Outputs land under `output/<job-id>/` alongside the intermediate JSON artifacts.

### Curated + chart-driven music catalog

- Deezer's public chart feed provides a steady stream of popular metadata. The pipeline now feeds those titles/artists into yt-dlp so `licensed_music/chart_full/` fills up with full-length MP3s instead of 30-second previews.
- Optional: drop evergreen/popular MP3s into `licensed_music/curated/` or edit `config/curated_tracks.json` to describe external paths, hashtags, or chorus offsets.
- The trend finder samples chart downloads first, then curated entries, and finally any other local inventory before falling back to a synthesized placeholder.

## Next steps

- Extend `TrendFinder` to scrape trending audio metadata or ingest from Telegram.
- Add additional templates (e.g., waveform visualizers, text animations, particle bursts) following the same four-file structure.
- Inject overlay captions or CTA text by feeding subtitle files into FFmpeg after rendering.
- Route final MP4s to your Telegram uploader or TikTok API client to close the automation loop.

## Automation service (API, scheduler, Telegram)

The `automation/` package turns the renderer into a headless factory that can queue jobs, fire recurring schedules, and accept Telegram bot commands.

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch the API server

```bash
python -m automation --host 127.0.0.1 --port 8000 --reload
```

Endpoints:

- `POST /jobs` — enqueue a render/upload job (supports `audio_path`, `template_id`, `platforms`, fades, `full_track`).
- `GET /jobs` / `GET /jobs/{id}` — inspect history and status.
- `POST /schedules` — create interval-based schedules that auto-enqueue jobs.
- `GET /templates` — discover available HTML scenes.

### Scheduler & worker threads

The API process spins up:

- A persistent worker that calls `web_pipeline.orchestrator.run_job()` and pipes the finished MP4 into uploader plugins.
- A lightweight scheduler that polls the SQLite-backed rules and enqueues jobs when their `next_run` timestamp is due.
- Automatic restart logic that re-queues any `pending` or `queued` jobs if the service restarts mid-flight.

Artifacts (analysis JSON, parameters, MP4, upload notes) continue to land under `output/<job-id>/`, while mirrored uploads live under `uploads/<platform>/` for auditing.

### Telegram bot

Set `AUTOVIDOGEN_TELEGRAM_TOKEN` (and optionally `AUTOVIDOGEN_TELEGRAM_ADMINS`) in your environment, then run:

```bash
python -m automation.telegram_bot
```

Commands:

- `/render` — choose a template from an inline keyboard and enqueue a job using default audio/template settings.
- `/jobs` — view the five most recent jobs + statuses.
- `/start` — basic instructions.

Make sure the automation API (`python -m automation --host 127.0.0.1 --port 8000`) is already running before launching the bot. The bot calls the API using `AUTOVIDOGEN_API_URL` (defaults to `http://localhost:8000`). Extend `automation/telegram_bot.py` to capture captions, hashtags, and platform selections per chat.

### Upload plugins

Uploader implementations live under `automation/uploaders/`. By default, every platform mirrors the final MP4 into `uploads/<platform>/` so the rest of the workflow can be tested without API keys. To wire real uploads:

- **YouTube Shorts** — provide `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, and `YOUTUBE_REFRESH_TOKEN`, then replace the `NotImplementedError` block in `youtube.py` with a Google API client call.
- **Instagram Reels** — set `IG_GRAPH_TOKEN` and `IG_BUSINESS_ID`, then implement the container + publish flow in `instagram.py`.
- **TikTok** — supply `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`, `TIKTOK_ACCESS_TOKEN`, and connect to TikTok's Open API in `tiktok.py` if you plan to upload finished clips there (the music sourcing no longer depends on TikTok).

Add new uploader classes plus configuration to `automation/uploaders/manager.py` to target other platforms or webhooks.

### Auto-generated music subtitles

- When a chart/curated song is selected, the orchestrator queries the LRCLIB API for synced lyrics and feeds them into the template config.
- The Neon Pulse template renders those lines as tasteful glassmorphic captions near the bottom of the frame, timed to the provided timestamps.
- If a lyric lookup fails (instrumental, no match, or offline), the overlay simply stays hidden.

### Demo smoke test

Verify the worker locally without the API:

```bash
python -m automation.demo
```

This script boots the runtime, enqueues a `neon_pulse` job with the sample `Vance Joy - Riptide.mp3`, and watches until the render + local mirror completes.

### Run tests

```bash
pytest
```

The current suite covers the trend finder to ensure chart downloads, curated fallbacks, and rotation logic behave deterministically. Add more tests under `tests/` as automation features expand.
