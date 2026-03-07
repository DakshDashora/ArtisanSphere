# Backend analysis (FastAPI + Google Cloud + Firebase + Gemini)

## High-level architecture

The backend is a **FastAPI monolith** that exposes four functional route groups and depends on Google/Firebase services for AI and storage.

- App entrypoint: `Backend/main.py`
- Route modules under `Backend/routes/`
- Shared request/response models in `Backend/schemas.py`
- AI/service clients in `Backend/Config/gemini.py`
- Prompt templates in `Backend/Config/prompts.py`
- Small helper utilities in `Backend/Utils/`

## Runtime flow

1. `main.py` creates a FastAPI app.
2. CORS is configured to allow only `https://artistsphere-cdab2.web.app`.
3. Routers are mounted:
   - `/create` → product description generation
   - `/story` → multi-step Q&A story generation
   - `/translate` → translation endpoint
   - `/poster` → poster generation/editing + upload

## API endpoints and behavior

### 1) Product description generation (`routes/image_desc.py`)
- Endpoint: `POST /create/generate-description`
- Input model: `Product { title, image_url? }`
- Flow:
  - Attempts to normalize image URLs via `extract_direct_image_url`.
  - Runs Google Vision `label_detection` when image URL exists.
  - Builds a Gemini prompt using `imageDescriptionPrompt`.
  - Splits Gemini response into list items using `split_responses`.
- Output model: `ReturnDescriptionSchema { status, aiDescription[] }`

### 2) Story interview flow (`routes/story.py`)
- Endpoints:
  - `POST /story/start-session`
  - `POST /story/answer`
- Session management:
  - Uses **in-memory dict** keyed by UUID (process-local, non-persistent).
- Flow:
  - Starts with a fixed first question.
  - Each answer is appended to session history.
  - Stops on `__STOP__` or when answer count reaches 10.
  - On stop: generates final artisan story with Gemini (`storyPrompt`).
  - Otherwise: asks next question with Gemini (`nextQuestionPrompt`).

### 3) Translation (`routes/translate.py`)
- Endpoint: `POST /translate/translate`
- Uses `google.cloud.translate_v2.Client().translate(...)`.
- Returns `TranslateResponse { success, translated_text }` on success.

### 4) Poster generation (`routes/poster.py`)
- Endpoint: `POST /poster/create-poster/`
- Input model: `PosterRequest { title, description, image_url, style, language }`
- Flow:
  - Downloads source product image with `httpx`.
  - Builds editing prompt for marketing poster output.
  - Calls Vertex AI vision model (`imagegeneration@006`) in threadpool.
  - Uploads generated PNG to Firebase Storage and returns public URL.
- Output model: `PosterURL { success, poster_url }`

## Key dependencies and infrastructure

- FastAPI + Uvicorn for API hosting.
- Google Vision API for image labels.
- Gemini (google-generativeai) for text generation.
- Google Translate API (v2 client) for translation.
- Vertex AI image generation for posters.
- Firebase Admin Storage for poster hosting.
- Dockerfile is ready for Cloud Run-style deployment (`uvicorn main:app --port 8080`).

## Important implementation observations

1. **Statefulness risk**
   - Story sessions are in-memory only; restart or multi-instance scale loses session continuity.

2. **Error-shape inconsistency**
   - Some endpoints return typed response models, while others return raw `{ "error": ... }` dicts on failure.

3. **Potential bug in description prompt input**
   - In `image_desc.py`, label joining currently uses `', '.join(labels[:5][0])`, which joins characters of the first label instead of joining the top 5 labels.

4. **Hardcoded cloud identifiers**
   - Project and bucket IDs are hardcoded in some places; env-based config would improve portability.

5. **Legacy/minimal requirements mismatch**
   - `requirements.txt` appears UTF-16 encoded and heavily pinned; `requirements-lite.txt` is unpinned and broad. This may cause reproducibility drift across environments.

## What this means for next steps

The backend is functional and logically organized by feature, with clear integration points for AI-assisted descriptions, story generation, translation, and poster creation. The most impactful technical debts are session persistence, error consistency, a likely label-join bug, and configuration hardcoding.

If needed next, we can convert this audit into a concrete refactor plan (small PR slices) without breaking current API contracts.
