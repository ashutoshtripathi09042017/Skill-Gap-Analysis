# AI Driven Skill Gap Analysis

AI Driven Skill Gap Analysis is a full-stack application that compares a candidate's resume with a job description and recommends relevant NPTEL courses. The user uploads both documents as PDFs, the backend extracts their text and analyzes their skills, and the frontend displays resume skills, missing skills, and the most relevant course recommendations.

The repository is a monorepo with a Next.js frontend and a FastAPI backend.

## Features

- PDF resume and job-description uploads
- PDF text extraction
- Gemini-powered resume skill extraction
- Job-description comparison and missing-skill identification
- Gemini embedding generation for missing skills
- FAISS semantic course search
- Top-five NPTEL course recommendations with similarity scores
- Course name, discipline, instructor, institute, and URL output
- Light and dark UI themes
- Independent frontend and backend deployment

## Technology stack

### Frontend

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- ESLint

### Backend

- Python
- FastAPI
- Uvicorn
- pdfplumber/PDF text extraction
- Google Gemini API
- FAISS
- Pandas and NumPy
- python-multipart for upload handling

## Repository structure

```text
.
├── backend/
│   ├── app/
│   │   ├── main.py                    # FastAPI application and API routes
│   │   └── services/
│   │       ├── analysis_service.py    # End-to-end analysis pipeline
│   │       ├── pdf_service.py         # PDF text extraction
│   │       ├── gemini_service.py      # Gemini skill extraction and gap analysis
│   │       ├── embedding_service.py   # Gemini embedding generation/checkpointing
│   │       ├── faiss_service.py       # NPTEL FAISS index construction
│   │       └── recommendation_service.py # Course retrieval and formatting
│   ├── data/
│   │   ├── nptel_course_catalog.csv   # Course metadata
│   │   ├── nptel_embeddings.npy       # Generated course embeddings
│   │   └── nptel_courses.faiss        # Search index
│   └── requirements.txt
├── frontend/
│   ├── app/
│   │   ├── page.tsx                   # Main upload and results interface
│   │   ├── layout.tsx
│   │   └── globals.css
│   ├── public/
│   ├── package.json
│   └── README.md                      # Framework-generated frontend notes
├── docs/
│   ├── architecture.md
│   ├── decisions.md
│   ├── plan.md
│   └── schema.md
└── README.md
```

## How it works

1. The frontend validates that both inputs are PDF files.
2. It sends the resume and job description to `POST /analyze` as multipart form fields named `resume` and `job_description`.
3. FastAPI writes the uploads to temporary files.
4. `pdf_service.py` extracts text from every PDF page using pdfplumber.
5. Gemini extracts meaningful skills from the resume.
6. Gemini compares the job description with the resume skills and identifies important missing skills.
7. Missing skills are combined into a course-search query.
8. Gemini creates a normalized embedding for the query.
9. FAISS searches the normalized NPTEL course embeddings with inner-product/cosine-style similarity.
10. The top five matching catalog rows are returned to the frontend.
11. Temporary upload files are deleted after processing.

## API

### `GET /health`

Health check:

```json
{
  "status": "ok",
  "service": "AI Driven Skill Gap Analysis API"
}
```

### `POST /analyze`

Multipart fields:

- `resume`: resume PDF
- `job_description`: job-description PDF

Example response:

```json
{
  "resume_skills": ["Python", "FastAPI"],
  "missing_skills": ["Docker", "Kubernetes"],
  "recommendations": [
    {
      "course_name": "Course name",
      "discipline": "Discipline",
      "instructor": "Instructor",
      "institute": "Institute",
      "course_url": "https://...",
      "similarity_score": 0.75
    }
  ]
}
```

FastAPI also provides interactive API documentation at `/docs` and alternative documentation at `/redoc` when running locally.

## Local setup

### Prerequisites

- Python 3.10 or newer recommended
- Node.js and npm
- A Google Gemini API key
- PDF inputs that contain extractable text

Scanned/image-only PDFs may produce little or no text unless OCR is added.

### 1. Backend

From the repository root:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
$env:GEMINI_API_KEY="your_gemini_api_key"
```

Optionally select the generation model:

```powershell
$env:GEMINI_MODEL="gemini-2.5-flash"
```

The code's current default is `gemini-3.8-flash` if `GEMINI_MODEL` is unset. Confirm that the model name is available to your Gemini account/API because model availability can change.

Run the API:

```powershell
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Run from `backend/` so Python resolves imports such as `app.services...` correctly.

### 2. Frontend

In another terminal:

```powershell
cd frontend
npm install
```

Set the backend URL locally if it is not running at the frontend's production fallback:

```powershell
$env:NEXT_PUBLIC_API_URL="http://localhost:8000"
npm run dev
```

Open `http://localhost:3000`.

For persistent local configuration, create `frontend/.env.local`:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Environment variables exposed with `NEXT_PUBLIC_` are included in frontend/browser code and must not contain secrets.

## Environment variables

### Backend

| Variable | Required | Purpose |
|---|---:|---|
| `GEMINI_API_KEY` | Yes | Authenticates Gemini text generation and embedding requests |
| `GEMINI_MODEL` | No | Overrides the skill-extraction/gap-analysis generation model |
| `FRONTEND_URL` | No | Adds a deployed frontend origin to backend CORS; include the deployed origin only, normally without a trailing slash |

### Frontend

| Variable | Required | Purpose |
|---|---:|---|
| `NEXT_PUBLIC_API_URL` | No | Backend base URL. If unset, the frontend uses its configured production Railway URL |

The backend always permits `http://localhost:3000` and `http://127.0.0.1:3000`. Add `FRONTEND_URL` for a deployed frontend origin.

## NPTEL data

The catalog has 3,351 course rows (3,352 lines including the CSV header) and is stored in `backend/data/nptel_course_catalog.csv`.

Columns:

- `Discipline`
- `Course_Name`
- `Instructor_Name`
- `Institute_Name`
- `Course_URL`

Course text is built from name, discipline, instructor, and institute. The catalog does not contain detailed course descriptions in the current schema.

`nptel_embeddings.npy` contains the 3072-dimensional course vectors, and `nptel_courses.faiss` contains the corresponding FAISS `IndexFlatIP` index. Embeddings and catalog rows must remain aligned because FAISS indices are mapped back to CSV rows.

To rebuild the course index:

```powershell
cd backend
$env:GEMINI_API_KEY="your_gemini_api_key"
python -m app.services.faiss_service
```

The embedding utility batches requests, saves progress to `nptel_embeddings.npy`, waits between batches, and retries after some 429/rate-limit responses. Embedding a large catalog can consume API quota and take significant time.

Only run this rebuild when the catalog or embedding strategy changes. Existing embeddings are reused when their row count matches the CSV.

## Frontend behavior

The main interface is implemented in `frontend/app/page.tsx`.

- Maintains resume/job-description file selections
- Stores the light/dark mode preference in browser local storage
- Restricts uploads by PDF MIME type or `.pdf` filename
- Sends uploads to `${NEXT_PUBLIC_API_URL}/analyze`
- Handles HTTP/API errors and backend connection failures
- Displays resume skills, missing skills, and recommendation cards/links

## Scripts

### Frontend

From `frontend/`:

```text
npm run dev    # Start Next.js development server
npm run build  # Create production build
npm run start  # Start production build
npm run lint   # Run ESLint
```

### Backend

There is no repository-specific test or lint script yet. The backend can be run with Uvicorn and exercised through `/docs`, `/health`, or `/analyze`.

## Deployment

The documented deployment architecture is:

- Frontend: Vercel
- Backend: Railway
- Source: GitHub

For a monorepo deployment:

1. Configure the frontend project with `frontend/` as its root and set `NEXT_PUBLIC_API_URL` to the public backend origin.
2. Configure the backend project with `backend/` as its root directory.
3. Install `backend/requirements.txt`.
4. Set `GEMINI_API_KEY` and, if needed, `GEMINI_MODEL` in the backend environment.
5. Set `FRONTEND_URL` to the deployed frontend origin and redeploy the backend.
6. Verify the backend `/health` endpoint and then test an `/analyze` upload through the deployed frontend.

The frontend currently contains a production Railway URL fallback in `frontend/app/page.tsx`. Replace or configure `NEXT_PUBLIC_API_URL` for another deployment.

## Documentation

- [Architecture](docs/architecture.md): components, request flow, AI/recommendation layers, and deployment
- [Technical decisions](docs/decisions.md): rationale for FastAPI, Next.js, Gemini, FAISS, and data/checkpoint choices
- [Development plan](docs/plan.md): implementation phases and out-of-scope features
- [Data schema](docs/schema.md): catalog, embedding, index, and API-output structures

## Current limitations and future scope

- No user accounts or persistent analysis history
- No relational database
- Course metadata embeddings, not detailed course-description embeddings
- No OCR for scanned/image-only PDFs
- No automated tests or CI configuration in the repository
- No personalized learning plans or progress tracking
- Temporary files are used for uploads instead of streaming to storage
- Gemini 429 handling is limited to the embedding utility and retry logic
- Model names and availability should be verified with the configured Google API account

## Known documentation/configuration caveats

- `docs/architecture.md` and `docs/decisions.md` mention `gemini-2.5-flash`, while `backend/app/services/gemini_service.py` currently defaults to `gemini-3.8-flash` and permits `GEMINI_MODEL` to override it.
- The architecture documentation describes the catalog as 3,351 courses; the CSV is 3,351 data rows plus its header.
- The default frontend API fallback is a specific production Railway URL; use `NEXT_PUBLIC_API_URL` to override it.

## Troubleshooting

### Backend cannot find `GEMINI_API_KEY`

Set `GEMINI_API_KEY` in the backend process environment or deployment settings.

### Frontend cannot connect

Verify `NEXT_PUBLIC_API_URL`, confirm the backend is running, and check that the backend CORS configuration includes the frontend origin.

### CORS errors

For local development, the backend allows localhost ports 3000 and 127.0.0.1 port 3000. For deployment, set `FRONTEND_URL` to the exact deployed frontend origin.

### Empty or poor PDF text

The PDF may be image-only or have extraction-resistant text. The current implementation has no OCR fallback.

### Missing/invalid FAISS or embedding data

Ensure `nptel_course_catalog.csv`, `nptel_embeddings.npy`, and `nptel_courses.faiss` exist in `backend/data/`, remain aligned, and were built with the same catalog.

### Gemini quota/rate-limit errors

Check API quota and account access. The course embedding utility includes batching and 429 waits, but live skill and query embedding calls can still fail when limits are reached.

## Security and cost notes

- Never commit API keys or put them in `NEXT_PUBLIC_*` frontend variables.
- Uploaded PDFs are processed into temporary local files and removed after `/analyze` completes.
- Gemini and embedding calls may incur API usage/cost.
- For public deployments, add appropriate upload limits, request validation, rate limiting, authentication, and abuse monitoring before production use.
