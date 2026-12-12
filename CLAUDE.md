# CLAUDE.md

## Project Overview

EEDI Misconception Analyzer — a Modal-deployed ML app that identifies mathematical misconceptions from student quiz responses. Ranked 13th in the [EEDI Kaggle competition](https://www.kaggle.com/competitions/eedi-mining-misconceptions-in-mathematics/). Uses a fine-tuned Qwen 2.5 14B embedding model with LoRA adapters to retrieve the top 25 misconceptions via cosine similarity search.

Live app: retired (Modal app `eedi` stopped Dec 2026). To redeploy, run `cd src && modal deploy app.py`. This needs the `eedi_data_models` volume and serves at the same URL as before.

## Architecture

```
Frontend (React/Vite/TypeScript)  →  FastAPI backend  →  Qwen 14B model inference
         eedi_frontend/                 src/                src/eedi_api_service/inference/
```

All deployed as a single Modal ASGI app on an A100 GPU.

## Directory Structure

- `src/app.py` — Modal deployment entry point. Defines the image, volumes, GPU, and ASGI app.
- `src/eedi_api_service/create_app.py` — FastAPI app with two endpoints:
  - `POST /api/misconceptions/analyze` — runs inference
  - `GET /api/subjects-and-constructs` — returns dropdown data from CSV
- `src/eedi_api_service/inference/model_inf.py` — Model loading (module-level) and inference. This is the core ML code.
- `eedi_frontend/` — React + Vite + Tailwind frontend. Built output goes to `eedi_frontend/dist/`.
- `deploy_assets/` — Sample data files for local development.

## Key Technical Details

### Modal Deployment (`src/app.py`)
- Image: Debian slim, Python 3.12
- GPU: `"A100"` (40GB). Can also use `"A10G"` (24GB) or `"A100-80GB"`.
- Volume: `eedi_data_models` mounted at `/root/cache` — contains model weights, embeddings, and data CSVs.
- `startup_timeout=600` — needed because the 14B model takes ~30s to load on A100.
- `timeout=600` — request execution timeout.
- Frontend dist is added to image via `Image.add_local_dir()` and served as static files.
- Backend source is added via `Image.add_local_dir(".", "/app/backend")`.

### Model Loading (`model_inf.py`)
- Model loads at **module import time** (not lazily). This means all loading happens during container startup when `create_app.py` imports `model_inf`.
- Uses 4-bit quantization via bitsandbytes (`load_in_4bit=True`, NF4).
- LoRA adapter (r=64, alpha=128) applied via PEFT.
- Pre-computed misconception embeddings loaded from joblib file.
- Inference: generates query embeddings → cosine similarity against misconception embeddings → returns top 25.

### Modal Volume Files (at `/root/cache/`)
- `models/base/qwen2.5_14b_instruct` — base Qwen 2.5 14B model
- `models/adapters/qwen2.5_14b/eedi-qwen14b-emb-adapter-exp16/adapter.bin` — LoRA weights
- `embeddings/qwen2.5_14b_exp16/misconception_embs_qwen14b_exp16.joblib` — pre-computed embeddings
- `data/train_formatted.csv` — training data (used for subject/construct dropdowns)
- `data/misconception_mapping.csv` — misconception ID → name mapping

## Commands

### Deploy to Modal
```bash
cd src
modal deploy app.py
```

### Frontend Development
```bash
cd eedi_frontend
npm install
npm run dev          # Dev server on port 5173
npm run build        # Build to dist/ (required before deploying)
```

### Local Backend Development
```bash
cd src
PYTHONPATH=. uvicorn eedi_api_service.create_app:create_app --reload --port 8000
```

## Common Issues

- **Startup timeout**: If the model fails to load within `startup_timeout`, increase it in `app.py`. On A100, loading takes ~30s. On A10G, it can take several minutes.
- **Mount deprecation (Modal 1.0+)**: `Mount` objects are removed. Use `Image.add_local_dir()` instead. Already migrated.
- **Module mode**: When deploying with a module path (e.g., `src.app`), use `modal deploy -m src.app`. When using a file path (`app.py`), no `-m` flag needed.
- **Frontend changes**: Must run `npm run build` in `eedi_frontend/` before deploying so the `dist/` folder is up to date.
