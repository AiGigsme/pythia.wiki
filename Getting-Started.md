# Getting started

## Prerequisites

- **macOS, Linux, or Windows** (macOS gets the best out-of-box voices)
- **Python 3.9+**
- **[Ollama](https://ollama.com)** installed and running
- **A microphone** (built-in is fine)

## Install (one command)

**macOS:**

```bash
bash install.sh
```

**Linux/Windows or any platform:**

```bash
python3 install.py
```

The installer will:

1. Verify Python and Ollama are installed
2. Install system dependencies (PortAudio, FLAC, Tk)
3. Create a Python virtual environment in `.venv/`
4. Install Python packages
5. Offer to pull the default model (`nemotron-3-nano:4b`, ~2.8GB)
6. Set up sample SOPs and transcript folders
7. Generate a `launch.sh` (or `launch.bat`) script

## Launch

After install completes:

```bash
./launch.sh
```

A desktop window opens. Pick a model, pick a mode, start asking questions.

Back to [[Home]].
