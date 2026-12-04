# Menu AI Agent

A voice-powered restaurant ordering assistant. This branch (v1-Deepgram-en) is the English streaming build: Deepgram Nova-3 transcribes speech over a WebSocket, a LangGraph ReAct agent on Groq handles the order, and Deepgram Aura speaks the reply.

## Builds

This repo has three builds of the same voice ordering assistant:

- [v1-Deepgram-en](https://github.com/AhmedShaaban111/Menu-Ai-agent/tree/v1-Deepgram-en) - English, streaming. Deepgram Nova-3 for speech-to-text over a WebSocket, Deepgram Aura for speech output.
- [v1-ar](https://github.com/AhmedShaaban111/Menu-Ai-agent/tree/v1-ar) - Arabic. ElevenLabs Scribe for speech-to-text, ElevenLabs for speech output, Deepgram streaming with the Arabic model.
- [v1](https://github.com/AhmedShaaban111/Menu-Ai-agent/tree/v1) - the first version: Groq Whisper with FFmpeg preprocessing and browser speech synthesis.

All three share the same LangGraph ReAct agent, the same three tools (menu search over ChromaDB, order validator, category lookup) and the same FastAPI backend.

## Run this build

Set DEEPGRAM_API_KEY, GROQ_API_KEY and GROQ_MODEL in a local .env file (never commit it), install requirements.txt, then start the FastAPI app in main.py. It serves the chat UI at / and exposes /ws/transcribe (streaming speech-to-text), /transcribe, /speak, /chat and /menu.
