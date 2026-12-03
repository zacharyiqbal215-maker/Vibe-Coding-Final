# PromptForge

PromptForge turns a short description into parameterized CadQuery code, runs it in a constrained CAD worker, and returns a 3D-printable STL and OBJ with a live browser preview.

## What it includes

- A Next.js App Router dashboard with a request bar, preferred STL/OBJ output selector, React Three Fiber STL viewer, print-bed grid, orbit/zoom/pan controls, wireframe and dimensions toggles, history, editable source, downloads, and print stats.
- A FastAPI service backed by SQLite that records prompts, code, parameters, STL/OBJ paths, dimensions, volume, triangle count, and timestamp.
- OpenAI Responses API generation and refinement, with code-fence cleanup and up to three model-assisted repair attempts.
- A CadQuery worker that checks imports and code with Python's AST module, restricts exposed primitives, and enforces a 20-second job limit. Parameter changes are staged and applied with **Save settings** without an LLM call.

> **Local testing only:** The API accepts generated and edited Python code. Its current restrictions are not a proven security boundary, and the API has no user authentication or usage limits. Do not expose it publicly or rely on the worker as isolation for untrusted users. OpenAI requests may use paid API credits.

## macOS setup

### Docker (recommended)

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Copy `.env.example` to `.env.local` and set `OPENAI_API_KEY`. Optionally set `OPENAI_MODEL`; it defaults to `gpt-6-astra`.
3. From the repository root, run:

   ```bash
   docker compose up --build
   ```

4. Open [http://localhost:3000](http://localhost:3000). The API is available at [http://localhost:8000](http://localhost:8000).

### Local development

Install Python 3.12+, Node 22+, and [uv](https://docs.astral.sh/uv/). CadQuery is installed from PyPI with the API requirements.

```bash
cp .env.example .env.local
# Edit .env.local and add OPENAI_API_KEY. Do not commit this file.

uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r api/requirements.txt

# Terminal 1
cd api
../.venv/bin/python -m uvicorn app.main:app --reload --port 8000

# Terminal 2
cd web
npm install
npm run dev
```

The API loads the repository-root `.env.local`. For a different model, set `OPENAI_MODEL` there before starting FastAPI.

The browser calls the Next.js `/api` proxy rather than FastAPI directly. With local development, the proxy defaults to `http://127.0.0.1:8000`; Docker routes it to the `api` service automatically. To use another API host, set `PROMPTFORGE_API_ORIGIN` before starting or building the web app.

### Windows local development

Install Python 3.12, Node.js 22, and the dependencies from the repository root. Create `.env.local` from `.env.example` and set your API key privately.

```powershell
Copy-Item .env.example .env.local
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r api\requirements.txt

# Terminal 1, from the repository root
cd api
..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000

# Terminal 2, from the repository root
cd web
npm ci
npm run dev
```

Open `http://localhost:3000` (or the local URL printed by Next.js). A status of `ok` at `http://localhost:3000/api/health` confirms the frontend proxy can reach FastAPI.

## Preparing a GitHub repository

This folder is ready to be added to a repository. `.gitignore` excludes local environment files, the virtual environment, build artifacts, workspace tools, generated model files, and the database. Before uploading, review all files to be committed and verify that no keys, private prompts, or generated models are included. Keep `.env.local` on your computer; `.env.example` contains no key.

Create an empty repository on GitHub, then run the following from this folder, replacing the URL with the new repository's HTTPS or SSH URL:

```bash
git init
git add .
git status
git commit -m "Add PromptForge"
git branch -M main
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```

Uploading the source does not automatically publish the app. GitHub Pages serves static files and cannot run the Python API. This frontend currently depends on a Next.js server rewrite, so Pages would require a static-export adaptation and a separate backend connection. For personal testing, keep FastAPI bound to `127.0.0.1` and your key local; exposing it to a hosted page also requires careful browser-origin and security design.

## Verification

```bash
# Sandbox static validation, import blocking, timeout, parameter parsing, and STL export
cd api
../.venv/bin/python -m pytest -q

# Five fixed CadQuery models through the sandbox
../.venv/bin/python examples/verify_sandbox.py

# With the API running and an OpenAI key configured: five prompt → code → STL calls
../.venv/bin/python examples/verify_api.py
```

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/generate` | Generate CAD from `{ prompt, units, output_format: "stl" | "obj", previous_code? }`. Both files are built; the requested format is marked as the preferred download. |
| `POST` | `/regenerate` | Apply declared parameter values to stored code without an LLM call. |
| `POST` | `/refine` | Ask the model to revise a stored generation. |
| `POST` | `/run-code` | Validate and run edited CadQuery source. |
| `GET` | `/generations` | Load SQLite-backed build history. |
| `GET` | `/files/{id}.stl` / `.obj` / `.py` | Download either mesh format or CadQuery source. |

All model code uses millimetres. Input requests flagged as inches are converted by the model before CAD execution.
