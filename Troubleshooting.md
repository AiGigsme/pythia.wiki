# Troubleshooting by error

Condensed from `INSTALL.md` in the repo (the long-form guide — start there for anything deeper). Install checklist: [[Install-and-Troubleshooting]].

## `ModuleNotFoundError: No module named '_tkinter'`

Tkinter is missing. On Homebrew Python install the matching version (check `python3 --version` first): `brew install python-tk@3.14` (substitute your minor version, e.g. `@3.13`). Easiest alternative: Python from python.org, which bundles tkinter.

## `ModuleNotFoundError: No module named 'speech_recognition'`

Your virtual environment isn't activated: `source .venv/bin/activate` — the prompt should show `(.venv)`.

## PyAudio install fails: `portaudio.h not found`

Install the PortAudio dev headers, then re-run `pip install pyaudio`: macOS `brew install portaudio`; Ubuntu `sudo apt install portaudio19-dev`; Fedora `sudo dnf install portaudio-devel`.

## `flac ... not found`

The Google Speech recognizer encodes audio as FLAC before uploading. Install the `flac` CLI: macOS `brew install flac`; Ubuntu `sudo apt install flac`; Fedora `sudo dnf install flac`; Windows `choco install flac`.

## Mic doesn't pick up speech (silence, silence, silence)

1. macOS: System Settings → Privacy & Security → Microphone — enable your terminal app.
2. System Settings → Sound → Input — speak and watch the level meter jump; fix the input device if needed.
3. In the app, try lowering the energy threshold in `voice_assistant_gui.py`: `ENERGY_THRESHOLD = 250` → `150` if your mic is quiet.

## Mic cuts you off mid-sentence

Raise the pause threshold in `voice_assistant_gui.py`: `PAUSE_THRESHOLD = 2.2` → `2.5` or `3.0`.

## "Sorry, I had a problem thinking" — LLM error

1. Is Ollama running? `curl http://localhost:11434/api/tags`
2. Is the model installed? `ollama list`
3. Enough RAM? Big models need a lot — try a smaller one.
4. Cloud model? Anything with `:cloud` in the name needs authentication; the app marks them `[cloud]` and won't auto-select them, but a manually picked cloud model will fail.

## Ava / premium voice not available (shows Samantha instead)

System Settings → Accessibility → Spoken Content → System voice → Manage Voices: download Ava (English US), verify with `say -v "?" | grep -i ava`, then restart the GUI.

## Routing picks the wrong document

The router LLM uses each file's `## ROUTING` description. Edit the wrong file's description to be more specific (or less inclusive) — e.g. expand the FAQ's ROUTING text to mention phone/email/contact if those questions keep landing in `operations.md`.

## Empty replies / stale conversation history

- Some smaller models occasionally return empty strings; if it's consistent with one model, switch models.
- Each model switch (with "Yes" to clear) starts fresh history; Manual Clear works too. Depth is `MAX_HISTORY_TURNS = 6` (last 6 user+assistant pairs).

## Going fully offline / updating / uninstalling

- Offline STT: install Vosk (`pip install vosk`), download a model, and use `--offline-stt` in the CLI (`voice_assistant.py`). The GUI has no offline-STT toggle yet.
- Update packages: activate `.venv`, then `pip install --upgrade -r requirements.txt`. Update Ollama itself with `brew upgrade ollama` (macOS) or ollama.com.
- Uninstall: the app is self-contained — remove `.venv`, `sops`, `transcripts` in the project folder (optionally `~/.voice_assistant_config.json`); system deps can stay.

Back to [[Home]].
