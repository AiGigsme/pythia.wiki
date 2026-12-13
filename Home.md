# Pythia — Local Voice Assistant

A desktop voice assistant that runs entirely on your machine via Ollama. Talk to it, type to it, ground it in your business documents, switch between models on the fly. Built for testing local LLMs against real-world question-answering tasks.

## What it does

- **Voice in, voice out.** Speak a question, hear the answer through high-quality local TTS.
- **Document grounding.** Point it at a folder of `.md` SOPs and ask questions specific to your business.
- **Smart routing.** When you have multiple documents, an LLM router picks the most relevant one per query.
- **Model switching.** Test any Ollama model from a dropdown — see which size and family work best for your use case.
- **Transcript export.** Auto-saves your conversation history as JSON for systematic comparison.
- **Conversation memory.** Follow-up questions work — it remembers what you were just discussing.
- **No cloud dependencies.** Everything (model, TTS, doc grounding) runs locally. The only network call is Google Speech Recognition for STT, which is replaceable.

## Start here

- [[Getting-Started]] — prerequisites, one-command install, launch
- [[Install-and-Troubleshooting]] — verifying Ollama, models, Python/Tkinter, microphones

Source and canonical description: https://github.com/AiGigsme/pythia (README.md, INSTALL.md)
