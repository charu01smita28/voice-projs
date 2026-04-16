# Running Lesson 4 locally (without Jupyter)

Converted `Lesson4.ipynb` → `lesson4.py` so it runs as a plain Python script, avoiding Jupyter/VSCode setup.

## Key change from the notebook
The notebook uses `jupyter.run_app(...)` with DeepLearning.AI's hosted LiveKit token server. Locally we use the standard LiveKit CLI entrypoint:

```python
agents.cli.run_app(WorkerOptions(entrypoint_fnc=entrypoint))
```

This means we need our own LiveKit Cloud project for creds (free tier works).

## Setup

```bash
cd building-voice-ai-agents
python3.10 -m venv .venv
source .venv/bin/activate
pip install -r "requirements (1).txt"
```

Python **3.10.11** specifically (matches the course). If missing: `brew install python@3.10`.

## `.env` file (create in `building-voice-ai-agents/`)

```
OPENAI_API_KEY=...
ELEVEN_API_KEY=...
LIVEKIT_URL=wss://<your-project>.livekit.cloud
LIVEKIT_API_KEY=...
LIVEKIT_API_SECRET=...
```

Get LiveKit creds free at https://livekit.io → create project → API Keys.

## Run

```bash
source .venv/bin/activate

# Easiest — talk via terminal mic, no LiveKit room UI needed
python lesson4.py console

# Or connect to a LiveKit room (needs a frontend or LiveKit playground to join)
python lesson4.py dev
```

## Pinned versions (from `requirements (1).txt`)
- `livekit-agents[openai, silero, elevenlabs]==1.0.11`
- `fastapi==0.115.8`, `uvicorn==0.34.0`
- `python-dotenv==1.0.1`, `httpx==0.28.1`, `ipython==8.13.2`

## Next steps / TODO
- [ ] Install Python 3.10.11 if not already installed
- [ ] Create venv + install requirements
- [ ] Grab LiveKit Cloud creds, fill `.env`
- [ ] Try `python lesson4.py console` first
- [ ] Experiment with ElevenLabs voice IDs (see notebook Step 5):
  - Roger: `CwhRBWXzGAHq8TQ4Fs17`
  - Sarah: `EXAVITQu4vr4xnSDxMaL`
  - Laura: `FGY2WhTYpPnrIDTdsKH5`
  - George: `JBFqnCBsd6RMkjVDRZzb`
