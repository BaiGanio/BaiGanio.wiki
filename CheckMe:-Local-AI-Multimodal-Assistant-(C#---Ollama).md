[[Home|Home]]
# local-ai
# Local AI Multimodal Assistant (C# + Ollama)

A fully local AI assistant that supports:

- Text chat (LLM)
- Voice transcription (Whisper)
- Image understanding (CLIP)
- Simple frontend (HTML/JS or Blazor)
- 100% offline
- No API keys required

Perfect for workshops, teaching, and experimentation.

---

## 🚀 Features

- Runs entirely on your machine
- Uses Ollama for local LLM inference
- C# Minimal API backend
- Optional Whisper + CLIP integration
- Simple UI for students to extend

---

## 🛠 Requirements

- .NET 8 SDK
- Ollama installed
- A model pulled (e.g., Mistral)
- Macbook M1 chip or higher

## Getting started
✅ Step 1 — Install Homebrew (if not installed)
```bash
brew --version
```
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

✅ Step 2 — Install Ollama and start the service
```bash
brew install ollama
```
```bash
ollama serve
```

✅ Step 3 — Download a model and test it
```bash
ollama pull mistral
```
```bash
ollama run mistral
```

✅ Step 4 — Install .NET SDK
```bash
dotnet --version
```
```bash
brew install --cask dotnet-sdk
```
