# Rekan Wicara

Rekan Wicara is a mobile app for Deaf and hard-of-hearing people who choose to practice speaking Indonesian.
The user records a 2.5-second video of their face and voice. A local analysis server compares lip shape and
voice against the target and returns two separate indicators, Lips and Voice, plus one short hint to try next.
All feedback is visual (color, icon and text), with optional vibration. Nothing relies on sound.

Rekan Wicara is a practice aid. It is not a diagnostic tool or therapy, and it does not replace a speech
therapist or teacher. Results are system estimates for practice, not clinical assessments.

## Why

Speech practice usually depends on hearing. A teacher or therapist says whether a sound was right, and the
learner compares it with what they hear. Between sessions, a Deaf learner has no feedback they can check on
their own, and speech therapists are not available everywhere.

Rekan Wicara replaces that audio feedback with things the learner can see. For the vowel "u", for example, the
result screen draws the target lip outline and the user's own lip outline on the same chart, so the learner can
see that their lips were too wide and not rounded enough. Voice features such as loudness are shown as charts
and a status instead of a sound.

The app has two kinds of users:

- The learner, who practices alone at home between sessions with a teacher or therapist.
- A companion (family member or teacher), who unlocks a PIN-protected mode to add practice words and manage
  the account.

## How it works

1. The user picks an item. Level 1 covers the vowels a, i, u, e and o. Levels 2 and 3 cover eight everyday
   words (TOLONG, POLISI, API, SAKIT, OBAT, ALAMAT, MAKAN, HAUS) and their syllables.
2. The app shows a model video and step-by-step instructions, one step per card.
3. The user records a 2.5-second clip. The app sends it to `POST /v2/analyze` with the user's Supabase token.
   Uploads are limited to mp4 or mov and 15 MB by default (`MAX_UPLOAD_MB`).
4. The server verifies the token and uses FFmpeg to extract 16 kHz mono audio and video frames.
5. A quality check looks for a visible face, audible voice and enough duration. If it fails, the response is
   `retry` with a hint, and no result is recorded.
6. MediaPipe Face Landmarker measures lip contour and opening. Parselmouth (Praat) measures intensity, pitch
   and formants. Wav2Vec2 transcribes the speech so it can be compared with the target text.
7. Threshold rules in [server/app/config/thresholds.yaml](server/app/config/thresholds.yaml) produce a status
   for Lips and for Voice: Sesuai (matches), Mendekati (close, Level 1 only) or Belum sesuai (not yet). There
   is no numeric score.
8. The server deletes the recording, including on errors, and returns JSON with numbers, statuses and chart
   data.
9. The app shows the result and saves history (numbers and statuses only) to Supabase. When offline, a local
   queue holds the data and syncs later.

Calibration is optional. From Settings, the user can record a resting mouth and the vowels a, i and u so scoring
adapts to their face and voice. Without calibration, the server uses population defaults.

In companion mode, the companion can add, edit and delete custom words with their own video (up to 50 MB and
120 seconds), syllables (up to 6) and instructions (up to 5 steps). Instructions can be drafted by Google Gemini
and edited before saving. The PIN locks for 30 seconds after 5 wrong tries, and the companion session ends after
5 minutes without a touch.

```mermaid
flowchart LR
    subgraph Phone["Phone (Expo Go)"]
        UI["UI and camera"]
        Q["Offline queue<br/>(AsyncStorage)"]
        PIN["Companion PIN<br/>(SecureStore)"]
    end

    subgraph Laptop["Local server (FastAPI)"]
        API["API v1 and v2"]
        FF["FFmpeg<br/>audio and frames"]
        MP["MediaPipe<br/>mouth geometry"]
        PM["Parselmouth<br/>voice features"]
        W2V["Wav2Vec2<br/>(separate venv)"]
        RU["Threshold rules<br/>thresholds.yaml"]
        CAL[("Calibration<br/>numbers only")]
    end

    subgraph Cloud["Supabase"]
        AUTH["Auth"]
        DB[("Postgres + RLS<br/>profile, history, progress,<br/>companion words")]
        ST[("Storage<br/>model videos")]
    end

    LLM["Google Gemini<br/>(optional)"]

    UI -- "video + audio" --> API
    API --> FF --> MP & PM & W2V
    MP & PM & W2V --> RU
    RU -- "JSON numbers and status" --> UI
    API <--> CAL
    UI <-- "sign-in, history, words" --> AUTH & DB
    UI -- "signed URL" --> ST
    Q -. "sync when online" .-> DB
    API -- "target text only" --> LLM
    API -- "token check" --> AUTH
```

### What is stored

| Data | Where | Notes |
|---|---|---|
| Practice recordings | Not stored | Deleted after analysis, including on errors |
| Calibration numbers | `DATA_DIR/calibration` on the server | Numbers only |
| Profile, history, progress | Supabase Postgres | Row-level security per `auth.uid()`; numbers and statuses only |
| Companion words and videos | Supabase Postgres and Storage | Tied to the account owner |
| Companion PIN | SecureStore on the phone | Never sent to the server |
| Development dataset | Local `data/` folder | Recorded with written consent; not committed |

Server logs contain only method, route template, status code and duration. The face is used only for mouth
geometry. There is no face recognition.

## Getting started

### Prerequisites

- Python 3.11 (pinned in `server/.python-version` and `server/pyproject.toml`)
- FFmpeg and ffprobe on `PATH`
- Node.js 22.13 or newer
- A phone with Expo Go for SDK 58, on the same Wi-Fi network as the laptop
- A Supabase project, unless you use mock mode (see [Trying it without Supabase](#trying-it-without-supabase))

The commands below use Windows PowerShell, which is the setup the team tested. `npm.cmd` and `npx.cmd` avoid
the PowerShell `.ps1` script policy. macOS and Linux commands for the server are in
[server/README.md](server/README.md).

```powershell
py -3.11 --version
ffmpeg -version
ffprobe -version
node --version
```

### 1. Server

```powershell
cd server
py -3.11 -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
.venv/Scripts/python.exe scripts/download_models.py
```

The last script downloads the MediaPipe Face Landmarker model, which is not in Git. The source URL uses
`latest`, so compare the printed SHA-256 with the one the team tested:
`64184e229b263107bc2b804c6625db1341ff2bb731874b0bcc2fe6544e0bc9ff`.

### 2. Wav2Vec2

Scoring for Level 1 and the eight words needs Wav2Vec2. It runs in its own virtual environment. Do not install
it into `server/.venv`. From the repository root:

```powershell
py -3.11 -m venv ml/wav2vec2/.venv
ml/wav2vec2/.venv/Scripts/python.exe -m pip install -r ml/requirements-wav2vec2.txt
ml/wav2vec2/.venv/Scripts/python.exe -B ml/tools/download_wav2vec2.py
```

The download is about 1.2 GB and is checked with SHA-256. After that, inference runs offline on the CPU. The
server calls this interpreter by its path inside the repository, so do not move the folder. Without it,
`/v2/analyze` returns `wav2vec2_unavailable`.

### 3. Supabase

1. Create a Supabase project and enable the Email provider.
2. Run [docs/supabase/schema.sql](docs/supabase/schema.sql) in the SQL Editor, then
   [custom_words_manual.proposed.sql](docs/supabase/custom_words_manual.proposed.sql) for companion words and
   [tutorial_default_read_policy.proposed.sql](docs/supabase/tutorial_default_read_policy.proposed.sql) for
   the default model videos.
3. Create a private bucket named `rekan-wicara-tutorials` and upload the model videos under `default/...`.
   See [docs/SPEC.md](docs/SPEC.md) section 5 and [docs/supabase/AUTH.md](docs/supabase/AUTH.md).
4. Put the project URL and anon key in `app/.env` and `server/.env`. The service-role key goes only in
   `server/.env`.

### 4. AI instruction drafts (optional)

The "Buat dengan AI" button on the companion word screen calls Google Gemini through its Chat
Completions-compatible endpoint. Create a key in Google AI Studio and set:

```dotenv
LLM_API_URL=https://generativelanguage.googleapis.com/v1beta/openai/chat/completions
LLM_API_KEY=<your key>
LLM_MODEL=gemini-3.5-flash-lite
```

The team tested this model on 14 November 2026. If Google retires it, switch to another available flash model.
The system prompt lives in [server/app/content/instruction_prompt.txt](server/app/content/instruction_prompt.txt)
and can be edited without code changes. Only the target word or syllable is sent to Gemini, never recordings.
Without these variables the endpoint returns `AI_UNAVAILABLE` and everything else keeps working.

### 5. Run the server

```powershell
cd server
.venv/Scripts/python.exe -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --no-access-log
```

Find the laptop's Wi-Fi IPv4 address with `ipconfig`, then open `http://<laptop-ip>:8000/v1/health` in the
phone's browser. The JSON should show `mock_mode: false`. Interactive API docs are at `/docs`.

The server reads `server/.env` only at startup, and `--reload` does not watch it, so restart the server after
every change. Shell variables override `.env`, so make sure the terminal has not inherited `DEBUG` or
`MOCK_MODE` from another session.

### 6. Run the app

```powershell
cd app
npm.cmd ci
if (!(Test-Path .env)) { Copy-Item .env.example .env }
npx.cmd expo login --no-browser
npx.cmd expo start -c --lan --go
```

Sign in to the same Expo account in the CLI and in Expo Go, then scan the QR code or open
`exp://<laptop-ip>:8081`. Allow camera, microphone and local network access. Restart Metro with `-c` after
every `.env` change. If the phone cannot connect, check that the IP has not changed and that Windows Firewall
allows ports 8000 and 8081 on Private networks. Do not turn the firewall off.

### Environment variables

Commented examples are in [app/.env.example](app/.env.example) and [server/.env.example](server/.env.example).
`.env` files are not committed.

`app/.env`. Every `EXPO_PUBLIC_*` value is bundled into the app, so put only public values here.

| Variable | Default | Description |
|---|---|---|
| `EXPO_PUBLIC_API_URL` | none | Server address on the LAN, `http://<laptop-ip>:8000` |
| `EXPO_PUBLIC_SUPABASE_URL` | empty | Supabase project URL |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | empty | Anon or publishable key, limited by RLS. Never the service-role key |
| `EXPO_PUBLIC_USE_MOCK` | `false` | `true` uses bundled sample data for catalog, accounts and companion words |
| `EXPO_PUBLIC_ANALYZE_API` | `v2` | `v2` calls `/v2/analyze`. `mock` returns sample results. Unknown values fall back to `v2` |

`server/.env`

| Variable | Default | Description |
|---|---|---|
| `HOST`, `PORT` | `0.0.0.0`, `8000` | Bind address. `0.0.0.0` lets a phone on the same Wi-Fi reach the laptop |
| `MOCK_MODE` | `false` | `true` makes `/v1/analyze` and `/v1/calibrate` return samples. `/v2/analyze` ignores it |
| `DATASET_MODE` | `false` | `true` enables `POST /v1/dataset/upload` for dataset recording sessions |
| `DEBUG` | `false` | `true` enables debug and experiment endpoints. Keep it off for demos |
| `DATA_DIR` | `../data` | Local data folder (calibration, dataset), relative to `server/` |
| `SCORER_MODE` | `rules` | The only accepted value. Wav2Vec2 is not controlled here |
| `ENGINE_VERSION` | `0.1.0` | Engine version reported in responses and history |
| `MAX_UPLOAD_MB` | `15` | Upload size limit for practice clips |
| `FACE_MODEL_PATH` | `models/face_landmarker.task` | MediaPipe model, relative to `server/` |
| `TMP_DIR` | empty | Per-request temp folder. Empty uses the system temp. Always deleted |
| `SUPABASE_URL` | empty | HTTPS project URL. Required for all `/v2` endpoints |
| `SUPABASE_ANON_KEY` | empty | Used with the caller's JWT so RLS still applies |
| `SUPABASE_SERVICE_ROLE_KEY` | empty | Only for account deletion and team video uploads. Never in the app |
| `TUTORIAL_UPLOADER_IDS` | `[]` | JSON array of team recorder account UUIDs. Empty denies all tutorial uploads |
| `LLM_API_URL`, `LLM_API_KEY`, `LLM_MODEL` | empty | Gemini settings for AI instruction drafts |

### Trying it without Supabase

The app requires sign-in, and no shared credentials are committed. To try the interface without Supabase or
Wav2Vec2, set this in `app/.env`:

```dotenv
EXPO_PUBLIC_USE_MOCK=true
EXPO_PUBLIC_ANALYZE_API=mock
```

Mock sessions use a fake token that `/v2/analyze` rejects, so both values are needed. Sign in with any email
and password, for example `demo@contoh.id`. Passwords are not stored. The companion PIN must be four digits
that are not all the same or in a straight run, so `1234` is rejected and `2580` works. Results are labeled as
samples and are not real scoring. Calibration still calls the server, so run it with `MOCK_MODE=true` to try
calibration without analysis.

These emails trigger error states: `salah@contoh.id` (wrong credentials), `dipakai@contoh.id` (email already
registered, on sign-up), `cek@contoh.id` (check-your-email screen), `mati@contoh.id` (no connection).

For real scoring, set up Supabase, create an account from the sign-up screen with your own email, and set
`EXPO_PUBLIC_USE_MOCK=false` and `EXPO_PUBLIC_ANALYZE_API=v2`.

## Development

Server, from `server/`:

```powershell
.venv/Scripts/python.exe -m pytest -q
.venv/Scripts/python.exe -m ruff check app tests ../ml
.venv/Scripts/python.exe -m ruff format --check app tests ../ml
```

App, from `app/`:

```powershell
npm.cmd test
npm.cmd run typecheck
npm.cmd run lint
```

Notes on tests:

- Server tests need FFmpeg on `PATH`, because video fixtures are generated during the run.
- Tests marked `requires_model` use the real MediaPipe model and are skipped if
  `server/models/face_landmarker.task` has not been downloaded. Add `-rs` to see skip reasons, or run only those
  tests with `pytest -m requires_model`.
- ML tests run inside the server test suite on synthetic data. The recorded dataset is not needed to run the
  app or the tests.
- There is no build step for release. The app targets Expo Go; no APK or IPA is built.

## Project structure

| Folder | Contents |
|---|---|
| `app/` | Expo app (React Native 0.88, Expo SDK 58, TypeScript strict, expo-router) |
| `server/` | FastAPI server. The analysis pipeline is in `server/app/pipeline` |
| `ml/` | Dataset, labeling, threshold tuning, evaluation and Wav2Vec2 tools. Reuses the server pipeline |
| `docs/` | Spec, design, evaluation report, model card, third-party list, Supabase schema |
| `media/` | Placeholder folders for local model videos (video files are not committed) |
| `data/` | Local development data. Not committed |

Key documents: [SPEC.md](docs/SPEC.md) (API contract in section 5), [design.md](docs/design.md),
[EVAL_REPORT.md](docs/EVAL_REPORT.md), [MODEL_CARD.md](docs/MODEL_CARD.md),
[THIRD_PARTY.md](docs/THIRD_PARTY.md), [AUTH.md](docs/supabase/AUTH.md), [server/README.md](server/README.md),
[app/README.md](app/README.md).

### Team

| Member | Area | Work |
|---|---|---|
| Rico Aldy Kusuma | Frontend and scoring pipeline | UI design in Figma and its Expo implementation; design system and accessibility; lip and voice scoring (lip landmarks, acoustic features, calibration, segmentation, threshold rules, hints); dataset, threshold tuning and evaluation tools; frontend integration with API v2; documentation |
| Steven Jonathan Sihombing | Backend and data | API v2 (catalog, scoring, instructions); authentication and account deletion; Supabase persistence and RLS; companion words CRUD; model videos in Storage; Wav2Vec2 integration and the LLM instruction generator |
| Muhammad Helmi Abdulbaqi | App foundation and media | Initial Expo app scaffold; video and audio recording and upload; team dataset collection tool; early media pipeline (FFmpeg, recording quality checks, face feature extraction) |

Cross-role work such as recording and cross-labeling the dataset was shared by all three members.

### Models and services

| Model or service | Used for | Notes |
|---|---|---|
| MediaPipe Face Landmarker (`face_landmarker.task`, float16) | 478 face landmarks and blendshapes per frame to measure lip opening and shape | Pretrained, Apache-2.0. Runs locally on the server |
| Wav2Vec2 [`Wikidepia/wav2vec2-xls-r-300m-indonesian`](https://huggingface.co/Wikidepia/wav2vec2-xls-r-300m-indonesian) | Speech to text (greedy CTC, no language model) to compare with the target text | Apache-2.0. Runs offline on the CPU. Details in [WAV2VEC2_POC.md](docs/WAV2VEC2_POC.md) |
| Praat through Parselmouth | Intensity, pitch and formant measurement | Signal processing, not machine learning. GPL-3.0-or-later |
| Google Gemini (`gemini-3.5-flash-lite`) | Drafts step-by-step pronunciation instructions for companion words | Receives only the target text. Output is validated by the server and reviewed by the companion |
| Threshold rules (`rules.py`, `hints.py`, `thresholds.yaml`) | Status and hint for Lips and Voice | Written by the team. Thresholds tuned on team recordings |

The team did not train or fine-tune any model. Team recordings were used only to tune thresholds and to test.
The full list of third-party components, versions and licenses is in [docs/THIRD_PARTY.md](docs/THIRD_PARTY.md).

## Evaluation

Leave-one-speaker-out evaluation of the rule-based lip and voice scorer, on 81 clips from 3 team members, all
recorded on iPhones in one quiet room:

| Measure | Result | Target |
|---|---|---|
| Closed lips detected | 56/60 (93%) | 90% or more |
| Voiced vs silent with closed lips | 43/50 (86%) | 80% or more |
| Vowels a, i, u | 19/23 (83%) | 85% or more, not met |
| Word status | 12/22 (55%) | 80% or more, not met |
| Server processing time, p90 | 984 ms | 5 s or less |

These numbers are early evidence from hearing adult speakers. They are not accuracy figures for the target
users. Details are in [EVAL_REPORT.md](docs/EVAL_REPORT.md) and [MODEL_CARD.md](docs/MODEL_CARD.md).

## Known limitations

- Not tested with Deaf speakers, children or Android cameras.
- Wav2Vec2 scoring (Level 1 and the eight words) has not been evaluated with Deaf speakers. The model was
  trained on hearing speakers, so Deaf speech may be judged differently from what was intended.
- The eight words are scored by Wav2Vec2 and have not been evaluated with recordings. The word status row
  above measured older m/p/b words (mama, papa and others) with the rule scorer; those words are no longer in
  the app.
- Telling p from b, and word scoring in general, are still weak in the rule evaluation.
- The vowels e and o were added later and are not part of the evaluation above.
- Each scoring request starts a new Wav2Vec2 process and reloads the model, which took about 8 seconds on the
  test laptop.
- The latest UI has not been tested on devices at 200% text size, on 360 dp screens or with screen readers.
- Hints, lip drawings and default instructions have not been reviewed by a speech therapist.
- The server runs on a laptop on the local network. There is no hosted deployment, and the phone must be on
  the same Wi-Fi.
- Setup and the Wav2Vec2 runtime were tested on Windows only.

## License

The team's code is released under the [MIT License](LICENSE). Third-party components keep their own licenses,
including the GPL terms of Parselmouth and Praat and the license of the FFmpeg build you install. The MIT
License in this repository does not replace them.
