# Chess Move Reaction AI

A chess-move explanation prototype with a Python/FastAPI backend, terminal interface, and React/TypeScript board. Current reactions are rule-based using features from `python-chess`. Optional Stockfish analysis adds before/after evaluations; a generative AI service is not required.

## Setup

Requires Python 3.10+ and Node.js/npm compatible with `frontend/package.json`. Install a Stockfish executable separately if you want engine evaluations.

```bash
git clone https://github.com/siaslas/chess-move-reaction-ai.git
cd chess-move-reaction-ai
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app:app --reload --port 8000
```

On Windows, activate with `.venv\Scripts\Activate.ps1` in PowerShell. Open <http://localhost:8000/docs> for the API or <http://localhost:8000/healthz> for a health check.

In another terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open the Vite URL printed in the terminal and drag a legal move on the board to request an explanation. The frontend calls `/api/analyze`; its Vite configuration forwards API traffic to the backend.

## CLI and configuration

From `backend/` with the environment active:

```bash
python cli.py --fen "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1" --move "e4"
python -m pytest -q
```

Moves accept SAN (`Nf3`) or UCI (`g1f3`). `POST /api/analyze` accepts `fen` and `move`, returning a normalized move, reaction, and details.

Set `STOCKFISH_PATH` in the process environment to an executable path to enable the optional engine; `STOCKFISH_DEPTH` defaults to 12. `CORS_ORIGINS` defaults to `*`; the current parser accepts one configured origin. See [backend/README_backend.md](backend/README_backend.md) for the backend module map.
