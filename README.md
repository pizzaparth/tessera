# Tessera

A second brain for your AI conversations. Tessera combines an Obsidian-style markdown vault and graph with an AI assistant, so what you learn in a chat gets saved as linked notes.

It is a hobby project. See [docs/description.md](docs/description.md) for what it is and why it exists.

## Getting started

Requires Node.js 18+.

```bash
git clone git@github.com:pizzaparth/tessera.git
cd tessera
npm install
cp .env.example .env   # add API keys for the providers you want to use
npm run dev
```

- Client: `http://localhost:5173`
- API server: `http://localhost:3001`

API keys are optional. Without one, a built-in fallback generates concepts so you can still try the app.

Supported keys in `.env`: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `DEEPSEEK_API_KEY`. `PORT` sets the server port.

## Build

```bash
npm run build
```

## Stack

React, TypeScript, Tailwind CSS, Vite, and an Express server that proxies requests to the AI providers.
