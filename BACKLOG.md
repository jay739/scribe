# Backlog

Work on scribe that is understood well enough to start without digging back through old PRs. Items are ordered by how much it hurts to leave them undone, not by effort. Finished items are removed once the release that carries them ships. GitHub Issues are for anything that needs discussion with users; this file is the working queue.

## B-1: Prove speaker labels against the real diarization model

- **Status:** blocked (needs a Hugging Face token on the GPU box)
- **Size:** S
- **Touches:** `scribe/engine/diarizer.py` (`_get_pipeline`, `diarize`), `scribe/engine/merge.py` (`merge`), `scripts/make_test_audio.ps1`, `.env` (`SCRIBE_HF_TOKEN`, never committed)
- **Why:** speaker labels are the headline feature, and they have never run against the real model. The merge logic is unit-tested with hand-made turns and the pipeline code follows the pyannote.audio 4 API, but the gated model has never been downloaded (`models/hf` holds no pyannote files), so every end-to-end run so far fell back to plain transcription. pyannote.audio 4.0.7 also warns at import that torchcodec failed to load. `diarize` passes an in-memory waveform, which that warning names as the way around it, but no run has confirmed it.
- **Done when:** with a token that has accepted the conditions for `pyannote/speaker-diarization-community-1`, the two-voice clip from `scripts/make_test_audio.ps1` comes back from both the CLI (`--diarize`) and the web UI with two speakers and every line given to the right voice, and `/api/health` reports `diarization_available: true`.

## B-2: Make the published wheel run

- **Status:** open
- **Size:** S
- **Touches:** `pyproject.toml` (package data under `[tool.setuptools]`), `scribe/config.py` (`ROOT`, `DATA_DIR`, `MODELS_DIR`, the `load_dotenv` call), `scribe/server.py` (`WEB_DIR`, the `StaticFiles` mount), `.github/workflows/ci.yml`
- **Why:** the wheel that `release.yml` publishes cannot start the server. Built from `main` on 2026-12-17, it holds only the `.py` files, so `scribe/web/` is missing and the `StaticFiles` mount raises `RuntimeError: Directory '...' does not exist` as soon as `scribe.server` is imported. Even with the UI packaged, `config.ROOT` is the folder above the package, which for an installed copy is `site-packages`. Uploads, results, the job database and the model downloads would all be written into the Python install, and `.env` would be read from there. CI never builds the wheel, only a tag push does, so none of this shows up before a release. Risk: changing `ROOT` also moves where a source checkout keeps its data, so the existing `data/` and `models/` folders must keep working, or the models get downloaded again.
- **Done when:** a wheel installed into a fresh venv serves the web UI from `scribe serve`, keeps data and models in a per-user folder unless `SCRIBE_DATA_DIR` and `SCRIBE_MODELS_DIR` say otherwise, the README says where an installed copy keeps them and where it reads `.env`, and CI builds the wheel on every code PR and fails if `scribe/web/index.html` is not inside it.

## B-3: Publish v0.1.0

- **Status:** open (do B-2 first)
- **Size:** S
- **Touches:** `scribe/__init__.py` and `pyproject.toml` (both say `0.1.0`), a new `CHANGELOG.md`, `.github/workflows/release.yml` (the `body:` text, a checksum step), `README.md` (a version badge)
- **Why:** the code says 0.1.0 but there is no tag, no GitHub release and no changelog, so there is nothing to install or pin to. The release workflow ships no checksums, and its `body:` is hard-wrapped, which GitHub renders as a line break in the middle of a sentence. Its install hint (`pip install <wheel file>`) also says nothing about the CUDA build of torch that `scripts/setup.ps1` installs from the cu128 index first.
- **Done when:** tag `v0.1.0` has a GitHub release carrying the wheel, the sdist and `SHA256SUMS.txt`, with notes taken from the `CHANGELOG.md` entry (no stray `<br>`) and install steps that end in a working GPU install, and the code version, tag, changelog and badge all say 0.1.0.

## B-4: Free GPU memory when idle

- **Status:** open
- **Size:** S
- **Touches:** `scribe/engine/transcriber.py` (`release`, `_get_model`), `scribe/engine/diarizer.py` (`release`), `scribe/jobs.py` (`_worker_loop`), `scribe/config.py` (a new setting), the configuration table in `README.md`
- **Why:** the models load lazily so they can also be let go, because the GPU's 8 GB is shared with other work. Both `release()` functions exist but nothing calls them, so after the first job Whisper and the pyannote pipeline stay loaded until the server exits. Risk: reloading large-v3 delays the next job, so unloading after every job would make back-to-back uploads slow. An idle timeout avoids that.
- **Done when:** after a configurable idle time (documented in the README table) the server drops both models, `nvidia-smi` shows its memory use fall, and the next job loads them again and succeeds.

## B-5: Export files whose names are not Latin script

- **Status:** open
- **Size:** XS
- **Touches:** `scribe/server.py` (`export`, the `Content-Disposition` header)
- **Why:** the upload's name goes into the download header as is, and Starlette encodes header values as Latin-1, so for a job uploaded as `会议.mp3` or any Telugu or Hindi name, building the response raises `UnicodeEncodeError` and the export returns a 500. The transcript still shows in the UI, but no format can be downloaded. A `"` in the name produces a malformed header.
- **Done when:** jobs named `会议.mp3`, `రికార్డింగ్.m4a` and `a"b.wav` export under their original stem, using the RFC 6266 `filename*=UTF-8''...` form with an ASCII `filename=` fallback, and a test covers it.

## B-6: Show errors people can act on

- **Status:** open
- **Size:** M
- **Touches:** `scribe/jobs.py` (`_run_job`, the `except Exception` that stores `f"{exc}\n{traceback...}"`), `scribe/audio.py` (`decode`), `scribe/web/app.js` (the error tooltip in `jobRow`, the alert in `upload`, `fetchJSON`), a new `scribe/errors.py`
- **Why:** a failed job shows its raw Python traceback as a tooltip, and an upload the server refuses shows the unparsed JSON body (`{"detail": ...}`) in an alert. Some failures have no message at all: for a video with no audio track, `decode` calls `next()` on an empty generator, which raises `StopIteration` with empty text, so the job fails with nothing but a traceback. Everything lands in one bare `except Exception`, so the code cannot tell a bad file from a GPU that ran out of memory.
- **Done when:** job failures come from a small closed set of error types (unreadable or silent file, GPU out of memory, model download failed, anything else), each with a message that names the problem and the fix, the UI shows that message while the traceback goes only to the server log, and a refused upload shows the server's `detail` text.

## B-7: Stop a job when it is deleted

- **Status:** open
- **Size:** S
- **Touches:** `scribe/jobs.py` (`delete`, `_run_job`, `result_path`), `scribe/web/app.js` (the delete button in `jobRow`)
- **Why:** deleting a running job removes its row and upload, but the worker carries on. The GPU works on it to the end, then `_run_job` writes `data/results/<id>.json`, which no row points at and nothing ever deletes. The delete button also asks nothing first, so one stray click loses a finished transcript.
- **Done when:** deleting a running job stops it at the next stage or segment and leaves no files behind, and the UI asks before deleting a finished job.

## B-8: Test the API and job queue without a GPU

- **Status:** open
- **Size:** M
- **Touches:** `tests/` (new `test_server.py` and `test_jobs.py`), `scribe/server.py`, `scribe/jobs.py`, `scribe/cli.py`, `.github/workflows/ci.yml` (the `Install check tools` step), `pyproject.toml` (`dev` extras)
- **Why:** the 13 tests cover only `merge.py` and `formats.py`. Upload checks, the job lifecycle, restart recovery in `start_worker`, delete, the result and export endpoints and the CLI have no tests, so B-2, B-5, B-6 and B-7 would all land unguarded. torch, faster-whisper and pyannote are imported lazily, so these paths can run in CI with `transcriber.transcribe` and `diarizer.diarize` replaced by stubs.
- **Done when:** CI runs FastAPI `TestClient` tests, without torch installed, that upload a small file, follow the job to `done`, fetch every export format, delete it and check its files are gone, and start the worker with a `running` row in the database to check it gets queued again.

## B-9: Lock dependency versions

- **Status:** open
- **Size:** S
- **Touches:** `pyproject.toml` (`dependencies`), a new `uv.lock`, `scripts/setup.ps1`, `CONTRIBUTING.md`
- **Why:** every dependency has only a lower bound, and torch is not listed at all: `scripts/setup.ps1` installs whatever cu128 build is newest that day. pyannote.audio has broken scribe's calls once already, when version 4 replaced `use_auth_token` with `token` (now handled by the fallback in `diarizer._get_pipeline`). The next major release of pyannote.audio, faster-whisper or torch can break a fresh install while the existing `.venv` keeps working, so nobody notices until someone else tries to set it up.
- **Done when:** `scripts/setup.ps1` installs from a committed lock file (torch included, from the cu128 index), the versions in it are the ones the last end-to-end check passed on, and Dependabot or a scheduled CI job proposes updates.

## B-10: Ship a container image for self-hosting

- **Status:** open
- **Size:** L
- **Touches:** new `Dockerfile` and `compose.yaml`, `.github/workflows/release.yml` (build and push the image), `scribe/config.py` (`DEVICE` and `COMPUTE` defaults on a host with no GPU), `scribe/server.py` (an upload size limit), `README.md`
- **Why:** scribe is meant to run as a self-hosted service behind a reverse proxy, with a CPU fallback for hosts that have no NVIDIA card, but today it only runs from a source checkout. It has no authentication and no upload size limit, so with `SCRIBE_HOST=0.0.0.0` anyone who can reach the port can upload files of any size, read every transcript and delete jobs. The proxy has to carry that.
- **Done when:** each release tag publishes a container image with a compose file that uses the GPU when there is one and falls back to CPU when there is not, uploads are capped at a configurable size, the README covers running it behind nginx with access control, and the deployed service has had a security review (TLS, headers, who can reach it).

## B-11: Measure accuracy on real recordings

- **Status:** open
- **Size:** M
- **Touches:** `scribe/engine/transcriber.py` (the `model.transcribe` call: `vad_filter=True` on default parameters, `beam_size=5`), `scripts/` (a small evaluation script)
- **Why:** the only end-to-end check used a clean clip made with Windows speech voices, which says nothing about noisy rooms, crosstalk, accents or long meetings. The voice activity filter runs on its defaults, which were never tested against anything.
- **Done when:** at least three real recordings (one noisy, one with people talking over each other, one over an hour long) have hand-checked reference transcripts, a script reports word error rate and speaker attribution accuracy against them, and the filter settings are chosen from those numbers and recorded beside them.

## B-12: Choose language and model per job

- **Status:** open
- **Size:** S
- **Touches:** `scribe/server.py` (the form fields of `create_job`), `scribe/jobs.py` (`_run_job` reads `options["model"]`), `scribe/web/index.html` and `scribe/web/app.js` (`upload`), `README.md`
- **Why:** the API takes a `language` field but the web UI never sends one, so every upload relies on auto-detection. `_run_job` already reads a per-job `model` option, but `create_job` has no field for it, so that path can never run. The CLI has both `--language` and `--model`. Risk: `_get_model` replaces the loaded model whenever the size changes, so jobs that alternate between two sizes reload a model every time.
- **Done when:** the UI has a language picker (auto-detect by default) and a model picker limited to sizes the server allows, the API accepts both and rejects unknown values with a clear message, and the README documents them.

## B-13: Show progress while diarizing

- **Status:** open
- **Size:** XS
- **Touches:** `scribe/engine/diarizer.py` (`diarize`), `scribe/jobs.py` (`_run_job`, the `diarize` stage)
- **Why:** with speaker labels on, the progress bar stops at 60% for the whole diarization stage and then jumps to 95%, which on a long file looks like a hang. In pyannote.audio 4, `SpeakerDiarization.apply` takes a `hook` argument, and the library ships a `ProgressHook` built on it.
- **Done when:** the bar moves during diarization of a recording several minutes long.

## B-14: Use the scribe logo in the web UI

- **Status:** open
- **Size:** XS
- **Touches:** `scribe/web/index.html` (the emoji `<link rel="icon">`, the `<h1>`), `docs/logo.svg`
- **Why:** the browser tab shows a microphone emoji from a data URL and the header is plain text, while the README and the landing page use `docs/logo.svg`.
- **Done when:** the tab and the header show the scribe logo, served from `scribe/web/` so it ships in the wheel (B-2).

## B-15: Start the worker from a lifespan handler

- **Status:** open
- **Size:** XS
- **Touches:** `scribe/server.py` (`_startup`, decorated with `@app.on_event("startup")`)
- **Why:** FastAPI 0.139 warns that `on_event` is deprecated and points to lifespan handlers instead. The FastAPI dependency has no upper bound, so a release that drops `on_event` would break the server.
- **Done when:** the worker starts from a `lifespan` handler and importing `scribe.server` prints no deprecation warning.

## B-16: Show the app in the README

- **Status:** open
- **Size:** XS
- **Touches:** `README.md`, `docs/` (a recording)
- **Why:** the README describes dropping a file in and reading a colour-coded transcript but shows neither, so a visitor cannot see what they would get before setting up a GPU stack.
- **Done when:** the README opens with a short GIF or WebP of a file being dropped in, the job progressing and the transcript coloured by speaker, recorded after B-1 so the labels are real.

## Ideas, not yet scoped

These need a design before they become items: live transcription from a microphone, a watched folder that transcribes new files as they arrive, and writing subtitle files next to videos in a Jellyfin library.
