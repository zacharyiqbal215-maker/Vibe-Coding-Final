# PromptForge: project overview

This document captures the project as it stands on November 24, 2026. See [README.md](README.md) for the full setup and API reference.

## What PromptForge does

PromptForge turns a written description of a part into CadQuery Python code, builds a 3D model, and makes it available as STL and OBJ files. The OpenAI model writes parameterized CAD code; it does not generate raw STL or mesh data. The resulting model can be inspected in an interactive browser viewport before export.

## What's built

- A dark, workshop-style interface with a 3D viewport, model controls, and local build history.
- A request bar with example prompts and a preferred STL or OBJ format. Once a model is loaded, the bar can be tucked away and reopened with **New model request**.
- Orbit, zoom and pan controls, a print-bed grid, wireframe mode, and a dimensions overlay.
- Dimension sliders and number inputs. Changes are staged locally until **Save settings** rebuilds the model without another OpenAI request.
- A refinement field for design changes, plus an editable CadQuery source panel with a Run action.
- Downloads for STL, OBJ and the CadQuery Python source, along with dimensions, volume, estimated PLA weight and triangle count.
- Clearer connection errors and a same-origin `/api` proxy from the web app to FastAPI.

## How the pieces fit

```text
Description → OpenAI writes CadQuery → validated CAD worker → STL / OBJ
                    ↑                         ↓
              refine request           preview, stats, history
```

- **Frontend:** Next.js App Router, TypeScript, Tailwind CSS, React Three Fiber and drei, in `web/`.
- **Backend:** Python FastAPI and CadQuery, in `api/`.
- **Storage:** SQLite and generated model files under `api/data/` by default.
- **Configuration:** `OPENAI_API_KEY` and optionally `OPENAI_MODEL` in the repository-root `.env.local`. Keep this file private and out of version control.
- **Containers:** `docker-compose.yml` runs the web and API services together.

The backend checks generated code with Python's AST module, allows only CadQuery and math imports, and runs geometry builds in a worker with a 20-second job timeout. Generation can retry up to three times when the code or geometry fails validation. These restrictions help constrain execution, but they should not be treated as a proven security boundary for a public service without further isolation and review.

## Run locally

The recommended macOS setup uses Docker Desktop. From the repository root, copy `.env.example` to `.env.local`, set the API key privately, then run:

```bash
docker compose up --build
```

Open `http://localhost:3000`; the API is at `http://localhost:8000`. The README also includes separate local development instructions and commands for the sandbox and example checks. OpenAI generation and refinement use the configured API account and may incur usage charges.

For the Windows workspace used during development, the installed environment was started from two terminals:

```powershell
# Terminal 1, from the api directory
..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000

# Terminal 2, from the web directory, using the workspace's bundled Node
..\work\tools\node-v22.14.0-win-x64\node.exe .\node_modules\next\dist\bin\next dev --port 3004
```

Then open `http://127.0.0.1:3004/` in Codex. The bundled Node and `.venv` paths are specific to this workspace; follow the README when setting up a fresh machine.

## Useful checks

- `GET /health` on port 8000 checks that the API is responding.
- `GET /api/health` on the web port checks the frontend-to-backend proxy.
- The backend includes pytest coverage for the parameter parser and sandbox behavior, plus scripts for fixed CAD examples and end-to-end prompt examples. The latter make OpenAI API calls.
- If the interface appears unstyled, check whether the active Next.js server is serving its CSS assets. Avoid running a production build and development server against the same `.next` output at the same time.

## Hosting considerations

The current app runs locally and has not been deployed to GitHub Pages. GitHub Pages serves static frontend files, while PromptForge also needs a running FastAPI/CadQuery backend and persistent storage. A public deployment would require adapting the frontend's current Next.js proxy, choosing a backend host, protecting the API and its credentials, and reviewing isolation for generated and user-edited code. SQLite and generated files need durable storage if history is to survive server restarts.
