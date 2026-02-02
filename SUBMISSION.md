## TRP1 – AI Content Generation Submission

### 1. Environment Setup & Configuration

- **Local environment**

  - OS: Windows 10+
  - Python: 3.12+ (managed by `uv` via `pyproject.toml`)
  - Working directory: `trp1-ai-artist`

- **Installation steps**

  - Cloned the repo and installed dependencies:
    - `git clone https://github.com/10xac/trp1-ai-artist.git`
    - `cd trp1-ai-artist`
    - `uv sync`
  - Verified the CLI entrypoint:
    - `uv run ai-content --help`

- **Environment variables / APIs**

  - `.env` in project root, based on `.env.example`:
    - `GEMINI_API_KEY=...` – Google AI Studio key for:
      - Lyria (music, instrumental only)
      - Veo (video, text-to-video and image-to-video)
      - Imagen (image generation, not directly used in this test)
    - `AIMLAPI_KEY=...` – AIMLAPI key for:
      - MiniMax Music 2.0 (music with vocals & reference audio)
    - `KLINGAI_API_KEY`, `KLINGAI_SECRET_KEY` – optional, for Kling video provider.
  - **Configured for the test**
    - Google Gemini (`GEMINI_API_KEY`) – required for Lyria & Veo flows.
    - AIMLAPI (`AIMLAPI_KEY`) – recommended for MiniMax vocals; if unavailable, the MiniMax commands below are still valid but will fail until this key is added.

- **Installation verification commands**
  - CLI help:
    - `uv run ai-content --help`
  - Provider discovery:
    - `uv run ai-content list-providers`
      - Music: `lyria`, `minimax`
      - Video: `veo`, `kling`
      - Image: `imagen`
  - Preset discovery:
    - `uv run ai-content list-presets`

---

### 2. Codebase Understanding

#### 2.1 Package Structure (`src/ai_content/`)

- **`core/`**

  - `provider.py`: Protocols for `MusicProvider`, `VideoProvider`, `ImageProvider`.
  - `registry.py`: `ProviderRegistry` with decorator-based registration (plugin-style).
  - `result.py`: `GenerationResult` dataclass (uniform success/failure interface).
  - `exceptions.py`: Provider-specific error types.
  - `job_tracker.py`: SQLite-backed job tracking for long-running / asynchronous jobs.

- **`config/`**

  - `settings.py`: Pydantic `Settings` model, loads from `.env` and optional YAML.
    - Nested sections: `google`, `aimlapi`, `kling`.
    - Exposes defaults like `google.music_model`, `google.video_model`, etc.
  - `loader.py`: YAML config loader used by `configure()`.

- **`providers/`**

  - `google/`
    - `lyria.py`: `GoogleLyriaProvider` (`@ProviderRegistry.register_music("lyria")`).
    - `veo.py`: `GoogleVeoProvider` (`@ProviderRegistry.register_video("veo")`).
    - `imagen.py`: `GoogleImagenProvider` (`@ProviderRegistry.register_image("imagen")`).
  - `aimlapi/`
    - `client.py`: `AIMLAPIClient` for submitting jobs, polling status, downloading files.
    - `minimax.py`: `MiniMaxMusicProvider` (music with vocals & reference audio).
  - `kling/`
    - `direct.py`: `KlingDirectProvider` for direct Kling text/image-to-video.
  - `__init__.py`: Imports the provider subpackages and re-exports main classes; simply importing `ai_content.providers` registers all providers with `ProviderRegistry`.

- **`presets/`**

  - `music.py`: `MusicPreset` dataclass; registry `MUSIC_PRESETS`.
  - `video.py`: `VideoPreset` dataclass; registry `VIDEO_PRESETS`.
  - `__init__.py`: `get_music_preset`, `get_video_preset`, `list_music_presets`, `list_video_presets`.

- **`pipelines/`**

  - `base.py`: `PipelineConfig`, `PipelineResult` (multi-step orchestration result container).
  - `music.py`: `MusicPipeline` with:
    - `performance_first` (instrumental-first).
    - `lyrics_first` (lyrics-first with structure tags).
    - `reference_based` (style transfer from reference audio URL).
    - `compare_providers` (side-by-side provider comparison).
  - `video.py`: `VideoPipeline` with:
    - `text_to_video`.
    - `image_to_video`.
    - `compare_providers`.
  - `full.py`: longer multi-modal pipelines (music + image + video + FFmpeg-like merge).

- **`integrations/`**

  - `archive.py`: Archive.org search + metadata.
  - `media.py`: Media utilities.
  - `youtube.py`: YouTube upload integration (not required for this challenge, but present).

- **`cli/`**

  - `main.py`: Typer CLI definition (`ai-content` entrypoint).
    - Imports `ai_content.providers` to force provider registration.
    - Wires CLI commands (`music`, `video`, `list-providers`, `list-presets`, `music-status`, `jobs*`).

- **`utils/`**
  - `lyrics_parser.py`: `parse_lyrics_with_structure` for adding verse/chorus/bridge tags.
  - `file_handlers.py`, `retry.py`: utility helpers.

#### 2.2 Provider System & Capabilities

- **Music providers**

  - `lyria` (`GoogleLyriaProvider` – `providers/google/lyria.py`)
    - Real-time WebSocket streaming via `google.genai` live music API.
    - **Supports:**
      - Instrumental generation only (`supports_vocals = False`).
      - Real-time streaming (`supports_realtime = True`).
      - No reference audio (`supports_reference_audio = False`).
    - Configured via:
      - `GEMINI_API_KEY` in `.env`.
      - `google.music_model = "models/lyria-realtime-exp"` in `Settings`.
  - `minimax` (`MiniMaxMusicProvider` – `providers/aimlapi/minimax.py`)
    - MiniMax Music 2.0 via AIMLAPI HTTP API.
    - **Supports:**
      - Vocals / lyrics (`supports_vocals = True`, `lyrics` payload field).
      - Reference audio for style transfer (`supports_reference_audio = True` via `reference_audio_url`).
      - Not real-time (job-based polling).
    - Uses `AIMLAPIClient` to:
      - Submit job (`submit_generation`).
      - Poll for completion (`wait_for_completion`).
      - Download final audio (`download_file`).
    - Configured via:
      - `AIMLAPI_KEY` in `.env`.
      - `aimlapi.music_model = "minimax/music-2.0"`.

- **Video providers**

  - `veo` (`GoogleVeoProvider` – `providers/google/veo.py`)
    - Text-to-video and image-to-video via Google Veo 3.1.
    - **Supports:**
      - Text-to-video (prompt only).
      - Image-to-video (`first_frame_url`).
      - Multiple aspect ratios: `"16:9"`, `"9:16"`, `"1:1"`, `"21:9"` (in presets).
    - Config:
      - `GEMINI_API_KEY` in `.env`.
      - Default model: `google.video_model = "veo-3.1-generate-preview"`.
  - `kling` (`KlingDirectProvider` – `providers/kling/direct.py`)
    - Direct KlingAI v2.1, slow but highest quality.
    - **Supports:**
      - Text-to-video.
      - Image-to-video.
    - Config:
      - `KLINGAI_API_KEY`, `KLINGAI_SECRET_KEY` in `.env`.

- **Image providers**

  - `imagen` (`GoogleImagenProvider`)
    - Image generation (not required by the test but available for pipelines).

- **Vocals / lyrics support**
  - **MiniMax** is the provider that supports vocals / lyrics (via `lyrics` field).
  - Lyria explicitly logs that lyrics are ignored: instrumental-only.

#### 2.3 Pipelines (`pipelines/` directory)

- **Purpose**

  - Encapsulate _workflows_ (not just single API calls).
  - Combine:
    - Presets (style, BPM, aspect ratio).
    - Providers (music / video / image).
    - Utilities (lyrics parsing, job tracking).
  - Produce a `PipelineResult` that can contain multiple `GenerationResult` outputs.

- **Examples**
  - `MusicPipeline.performance_first(style="jazz")`
    - Picks the `jazz` music preset.
    - Builds an instrumental-only prompt emphasizing no vocals.
    - Calls `ProviderRegistry.get_music(provider)` (default: `lyria`).
  - `MusicPipeline.lyrics_first(lyrics, style="soul", provider="minimax")`
    - Parses and structures raw lyrics using `lyrics_parser`.
    - Adds style headers and structure tags.
    - Calls `MiniMaxMusicProvider.generate` with lyrics for vocal generation.
  - `VideoPipeline.text_to_video(style="fantasy", provider="veo")`
    - Uses a video preset if no explicit prompt is given.
    - Configures aspect ratio and passes prompt into Veo.

---

### 3. Preset System

#### 3.1 Music presets (name → BPM, mood)

From `presets/music.py` and `uv run ai-content list-presets`:

- `jazz` – **95 BPM**, mood **nostalgic**
- `blues` – **72 BPM**, mood **soulful**
- `ethiopian-jazz` – **85 BPM**, mood **mystical**
- `cinematic` – **100 BPM**, mood **epic**
- `electronic` – **128 BPM**, mood **euphoric**
- `ambient` – **60 BPM**, mood **peaceful**
- `lofi` – **85 BPM**, mood **relaxed**
- `rnb` – **90 BPM**, mood **sultry**
- `salsa` – **180 BPM**, mood **fiery**
- `bachata` – **130 BPM**, mood **romantic**
- `kizomba` – **95 BPM**, mood **sensual**

#### 3.2 Video presets (name → aspect ratio)

From `presets/video.py` and `uv run ai-content list-presets`:

- `nature` – **16:9**
- `urban` – **21:9**
- `space` – **16:9**
- `abstract` – **1:1**
- `ocean` – **16:9**
- `fantasy` – **21:9**
- `portrait` – **9:16**

#### 3.3 How to add a new preset

- **Music preset**

  - Edit `src/ai_content/presets/music.py`:
    - Define a new `MusicPreset`:
      - `name="afrobeats"`
      - `prompt="..."` (style description)
      - `bpm=105`
      - `mood="energetic"`
      - `tags=[...]`
    - Add it to the registry:
      - `MUSIC_PRESETS["afrobeats"] = AFROBEATS`
  - The new preset will automatically appear in:
    - `uv run ai-content list-presets`
    - `get_music_preset("afrobeats")`

- **Video preset**
  - Edit `src/ai_content/presets/video.py`:
    - Define a new `VideoPreset` with `name`, `prompt`, `aspect_ratio`, `duration`, and `style_keywords`.
    - Add it to the `VIDEO_PRESETS` dict.
  - It will then show up in `list-presets` and `get_video_preset("your-preset")`.

---

### 4. CLI Commands & Options

#### 4.1 Available commands (`uv run ai-content --help`)

- **Core generation**

  - `music` – Generate music with AI.
  - `video` – Generate video with AI.

- **Discovery**

  - `list-providers` – List all available music, video, and image providers.
  - `list-presets` – List all music and video style presets (with BPM/aspect).

- **Long-running jobs**

  - `music-status` – Check MiniMax music job status and optionally download final audio.
  - `jobs` – List tracked generation jobs (status, provider, type, output).
  - `jobs-stats` – Aggregate stats by status, provider, and type.
  - `jobs-sync` – Poll the AIMLAPI API to sync and optionally auto-download MiniMax jobs.

- **Global options**
  - `--verbose / -v` – Enable debug logging.
  - `--config / -c` – Specify YAML config file path.

#### 4.2 `music` command options

From `cli/main.py`:

- `--prompt / -p` (required): Base style/prompt text (overridden by `--style` if provided).
- `--provider` (default: `lyria`): `lyria` or `minimax`.
- `--style / -s` (optional): Music preset name (e.g., `jazz`, `cinematic`). Sets `prompt` and `bpm` from preset.
- `--duration / -d` (default: `30`): Duration in seconds.
- `--bpm` (default: `120`): Beats per minute (overridden by preset when `--style` is used).
- `--lyrics / -l PATH`: Lyrics text file path (used primarily by MiniMax).
- `--reference-url / -r URL`: Reference audio URL for MiniMax style transfer.
- `--output / -o PATH`: Where to save the output file (otherwise defaults to `exports/`).
- `--force / -f`: Bypass duplicate-detection in job tracker and force a new generation.

#### 4.3 `video` command options

- `--prompt / -p` (required): Scene description (overridden by preset when `--style` is set).
- `--provider` (default: `veo`): `veo` or `kling`.
- `--style / -s` (optional): Video preset name (e.g., `nature`, `fantasy`).
- `--aspect / -a` (default: `"16:9"`): Aspect ratio (e.g., `16:9`, `9:16`, `1:1`, `21:9`).
- `--duration / -d` (default: `5`): Duration in seconds (Veo treats this as approximate).
- `--image / -i PATH`: Local keyframe image; currently requires the image to be accessible via a URL, but CLI warns you about this.
- `--output / -o PATH`: Output file path.

---

### 5. Content Generation Log

> Note: The commands below are ready to run once API keys are in `.env`.
> Replace output paths and prompts as desired and record actual filenames/durations after each run.

#### 5.1 Required audio: instrumental (Lyria – Google Gemini)

- **Goal**: 30s jazz instrumental using Lyria preset.
- **Command**:
  - `uv run ai-content music --prompt "placeholder" --style jazz --provider lyria --duration 30 --output exports/music/jazz_lyria_30s.wav`
- **Notes**:
  - `--prompt` is required by the CLI but ignored when `--style` is set; the preset’s prompt and BPM (95 BPM, nostalgic) are used.
  - Output saved under `exports/music/` (or as specified by `--output`).

#### 5.2 Required audio: vocals (MiniMax via AIMLAPI)

- **Preparation**

  - Create a lyrics file, e.g. `data/lyrics_soul_ballad.txt`.
  - Example content:
    - (free-form lyrics; `MusicPipeline.lyrics_first` can auto-tag verses/choruses if you use the pipeline instead of direct CLI).

- **Command (job submission)**

  - `uv run ai-content music --prompt "Soulful ballad with emotional vocals" --provider minimax --lyrics data/lyrics_soul_ballad.txt --duration 60 --output exports/music/soul_vocals_minimax.mp3`

- **If the job is long-running / times out**
  - Note the `generation_id` printed by the CLI.
  - Check status and download later:
    - `uv run ai-content music-status <generation_id> --output exports/music/soul_vocals_minimax.mp3`
  - Or manage via job utilities:
    - `uv run ai-content jobs`
    - `uv run ai-content jobs-sync --download`
    - `uv run ai-content jobs-stats`

#### 5.3 Required video: nature style (Veo – Google Gemini)

- **Goal**: 5s nature video using a preset.
- **Command**:
  - `uv run ai-content video --prompt "placeholder" --style nature --provider veo --duration 5 --output exports/video/nature_veo_5s.mp4`
- **Notes**:
  - `--prompt` is required but overwritten by the `nature` preset prompt.
  - Aspect ratio defaults to `16:9` (as per the preset).

#### 5.4 Bonus: combine audio + video into a music video (FFmpeg)

- **Assuming files**

  - Video: `exports/video/nature_veo_5s.mp4`
  - Audio: `exports/music/jazz_lyria_30s.wav` (or a MiniMax vocals track)

- **Command**

  - `ffmpeg -i exports/video/nature_veo_5s.mp4 -i exports/music/jazz_lyria_30s.wav -c:v copy -c:a aac -shortest exports/output/nature_jazz_music_video.mp4`

- **Result**
  - Short music video combining Veo visuals with Lyria or MiniMax audio, ready for YouTube upload.

---

### 6. Challenges & Troubleshooting

- **Unicode logging error on Windows console**

  - **Symptom**:
    - `UnicodeEncodeError: 'charmap' codec can't encode character '\U0001f3b5'` when running the music command with Lyria on a Windows `cp1252` console.
  - **Cause**:
    - The Lyria provider logged with a music-note emoji (`🎵`), which cannot be encoded in the default Windows codepage.
  - **Fix**:
    - Updated `GoogleLyriaProvider` log line to avoid non-ASCII characters:
      - Changed from `logger.info("🎵 Lyria: Generating ...")` to `logger.info("Lyria: Generating ...")`.
    - Re-ran `uv run ai-content music ...` successfully without the encoding crash.

- **Real-time Lyria streaming**

  - **Observation**:
    - Uses `google.genai` live music API with WebSockets; requires stable network and `GEMINI_API_KEY`.
  - **Behavior**:
    - Streams audio chunks, aggregates them into a `.wav`, and saves under `exports/`.
  - **Troubleshooting tips**:
    - If no file appears:
      - Check `GEMINI_API_KEY` is set correctly.
      - Re-run with `--verbose` to inspect logs.
      - Reduce `--duration` (e.g., 10 seconds) to test.

- **MiniMax long-running jobs**
  - **Behavior**:
    - MiniMax jobs may take several minutes.
    - The framework’s job tracker stores `generation_id`, status, and paths in a SQLite DB.
  - **Strategy**:
    - Submit once, then:
      - Monitor: `uv run ai-content music-status <id>`
      - Or batch: `uv run ai-content jobs-sync --download`

---

### 7. Insights & Learnings

- **Architecture**

  - Clear separation of concerns:
    - Protocol-based providers (`MusicProvider`, `VideoProvider`, `ImageProvider`).
    - Registry pattern for plugin-style extensibility.
    - Pipelines for user-facing workflows.
    - Job tracker and `GenerationResult` for robust async flows and cost control.

- **Provider design**

  - Each provider cleanly encapsulates one external API (Google / AIMLAPI / Kling).
  - Using `GenerationResult` instead of exceptions simplifies multi-provider orchestration and comparisons.

- **What I would improve**

  - Add more explicit CLI hints when required options are effectively overridden by presets (e.g., allowing `--style` without `--prompt`).
  - Provide ready-made `make` targets specifically aligned to the TRP1 tasks (e.g., `make trp1-jazz`, `make trp1-video-nature`).
  - Add a built-in CLI shortcut for “music + video + FFmpeg merge” as a single pipeline command.

- **Comparison to other AI tools**
  - Compared to monolithic SaaS-style tools, this repo:
    - Feels closer to a developer SDK with strong typing and modular design.
    - Makes it straightforward to plug in new providers via decorators and protocols.
    - Provides better observability for long-running operations via its job tracker.

---

### 8. YouTube & Links

- **YouTube uploads**

  - [ ] `YouTube Link #1` – Instrumental or vocals track only
    - Title: `[TRP1] <Your Name> – <Track Description>`
    - Description: include:
      - Prompt(s) used.
      - Provider: `lyria` or `minimax`.
      - Preset: e.g., `jazz (95 BPM, nostalgic)`.
      - Any creative constraints (duration, mood, structure).
  - [ ] `YouTube Link #2` – Short music video (bonus)
    - Title: `[TRP1] <Your Name> – <Music Video Description>`
    - Description: include:
      - Audio prompt, provider, preset.
      - Video prompt, provider, preset.
      - FFmpeg command (or summary) used for merging.

- **Repository**
  - GitHub repo for this work: _(insert your fork or submission repo URL here)_.

---

### 9. Checklist

- [ ] Environment configured (`uv sync`, `.env` with keys).
- [ ] `uv run ai-content --help` works.
- [ ] `uv run ai-content list-providers` and `list-presets` show expected providers/presets.
- [ ] At least 1 instrumental audio file generated (Lyria).
- [ ] (Optional but recommended) At least 1 vocal track generated (MiniMax).
- [ ] At least 1 video file generated (Veo).
- [ ] (Bonus) Audio + video merged into a music video (FFmpeg).
- [ ] YouTube upload(s) created, titles/descriptions filled.
- [ ] This `SUBMISSION.md` updated with actual commands, prompts, filenames, and YouTube links.
