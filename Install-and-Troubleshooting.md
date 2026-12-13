# Install and troubleshooting

The long-form companion is `INSTALL.md` in the repo — it covers manual install, every dependency, and every error you're likely to hit. The essentials:

## Ollama

The app needs Ollama running on `localhost:11434`. Verify:

```bash
curl http://localhost:11434/api/tags
```

You should get a JSON response listing your models. If not, start Ollama (`ollama serve`, or open the Ollama desktop app). Install: macOS `brew install ollama` or ollama.com; Linux `curl -fsSL https://ollama.com/install.sh | sh`; Windows installer from ollama.com.

## A model

```bash
ollama pull nemotron-3-nano:4b
```

Or any other model — the app discovers what you have automatically.

## Python

Python 3.9 or newer (`python3 --version`). On macOS with Homebrew Python, note that Homebrew Python doesn't bundle Tkinter by default — see `INSTALL.md` in the repo for the fix.

## Microphone

System mic, USB mic, AirPods — anything that shows up to macOS as an input device.

Back to [[Home]].
