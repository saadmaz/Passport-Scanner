# Passport Automation Scanner

Upload a photo of a passport's data page and get its fields back as structured data, checked against the machine-readable zone (MRZ) check digits.

**Deployment:** [passport-scanner-tau.vercel.app](https://passport-scanner-tau.vercel.app) (frontend); the API is deployed separately (Railway, `railway.toml`).

## How it works

1. **Preprocess** the image with OpenCV (`backend/services/preprocessing.py`).
2. **Read** the MRZ with Tesseract OCR (`backend/services/tesseract_ocr.py`).
3. **Normalise** the fields: names, dates, nationality and document number (`backend/services/normalizer.py`).
4. **Validate** the ICAO 9303 TD3 check digits for passport number, date of birth, date of expiry and the composite (`backend/services/check_digit.py`).
5. Return the data with a per-field confidence badge in the UI.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/v1/scan` | Upload `passport_image` and receive the extracted, validated fields |
| `POST` | `/api/v1/validate` | Validate a pair of MRZ lines without an image |
| `GET` | `/api/v1/health` | Health check |
| `GET` | `/api/v1/schema` | Response schema |

Requests are rate-limited (`RATE_LIMIT_PER_HOUR`) and can require an API key (`API_KEY`).

## Project structure

```text
backend/    FastAPI app: routers/, services/, models/, tests/, Dockerfile
frontend/   Next.js 15 app: upload zone, passport form, confidence badges, API proxy route
docker-compose.yml   runs the backend on port 8000
```

## Tech stack

- **Backend:** Python 3.11, FastAPI, Pydantic, OpenCV, Tesseract (`pytesseract`), `mrz`, SlowAPI
- **Frontend:** Next.js 15, React 18, TypeScript, Tailwind CSS
- **Quality:** ruff, mypy and pytest in GitHub Actions

## Getting started

You need Python 3.11, Tesseract OCR (`tesseract-ocr` and `tesseract-ocr-eng`) and Node.js 20 or later.

```bash
cp .env.example .env          # set ALLOWED_ORIGINS, API_KEY, RATE_LIMIT_PER_HOUR, BACKEND_URL
docker compose up --build     # backend on http://localhost:8000

cd frontend
npm install
npm run dev                   # frontend on http://localhost:3000
```

Run the backend tests from the repository root:

```bash
pip install -r backend/requirements-dev.txt
pytest backend/tests/
```

## Credits

Forked from [ibrahim794/Passport-Scanner](https://github.com/ibrahim794/Passport-Scanner) and extended by [Saad Mazhar](https://www.saadmaz.com). A single-file Flask predecessor lives in [PP-scanner](https://github.com/saadmaz/PP-scanner).

## Licence

No licence is granted. All rights reserved.
