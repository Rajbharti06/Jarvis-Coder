# Jarvis Coder

A small coding environment that runs on your own machine: a code editor, a terminal, a file explorer and an AI assistant in one window. It works with local models through Ollama, or with a cloud provider if you add a key.

This is a personal project and still a work in progress. I built it to learn how AI editors work on the inside.

## What is in it

- **Editor:** Monaco with tabs, a diff view, inline code generation, hover explanations and code analysis.
- **Assistant:** chat about your code, plus an agent mode for longer tasks.
- **Local or cloud models:** Ollama for offline use. OpenAI, Anthropic, Mistral, Groq and Moonshot can be used with your own key.
- **Workspace tools:** browse and save files, run commands, search the code by meaning, and use Git (status, diff, add, commit, branch).
- **Command line client** in `cli/`, which talks to the same backend.

## How it works

```text
React + Monaco + xterm.js  ->  FastAPI backend  ->  Ollama or a cloud provider
CLI                        ->                   ->  workspace files, Git, shell
```

By default the backend runs in offline mode and always uses Ollama. If you turn that off, it chooses the provider from the model name. One thing to know: outside offline mode, if you pick a local model and Ollama is not running, **it switches to an online model**. Stay in offline mode if your code must not leave your machine.

## Run it

You need Python 3.10+, Node.js 20+ and, for local models, [Ollama](https://ollama.com). Start the backend from the repo root.

```bash
git clone https://github.com/Rajbharti06/Jarvis-Coder.git
cd Jarvis-Coder
pip install -r backend/requirements.txt
uvicorn backend.main:app --reload --port 8000
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Optional command line client:

```bash
cd cli
pip install -r requirements.txt
python jarvis_cli.py
```

Provider keys go in `backend/config.json`. Copy [`backend/config.example.json`](backend/config.example.json) to start, and never commit the real file.

More detail: [architecture](docs/Architecture.md) and [roadmap](docs/Roadmap.md).

## Limits

- **Run it only on your own computer.** The backend can run shell commands. It blocks a few dangerous ones and starts in the workspace folder, but that is not a sandbox.
- The API accepts requests from any origin, and the routes do not check who is signed in.
- There are no automated tests yet.
