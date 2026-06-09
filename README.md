# Whiskey
Assessment 
TTB Label Review Prototype

Standalone proof-of-concept web app that extracts text from uploaded label images and verifies key fields against application metadata: brand name, class/type, alcohol content (ABV), net contents, producer/bottler, and presence of the Government Health Warning. Built for fast local processing (Tesseract OCR) and simple agent review.

Quick highlights
￼   Fast single-image review target <5s on modest hardware
￼   Batch processing via zip + manifest.json
￼   Senior-friendly UI with large buttons and clear results
￼   No persistent storage in prototype mode (suitable for demo on restricted networks)

Made-up sample brand names (for testing)
￼   OLD TOM DISTILLERY
￼   STONE'S THROW
￼   BLUE RIDGE CELLARS
￼   NORTHHARBOR RUM
￼   GRANITE CREEK BREWING

Repository layout
￼   backend/ — FastAPI service, OCR & validation logic
￼   frontend/ — React upload UI
￼   samples/ — sample label images and manifest examples
￼   docs/ — design notes, validation rules, government-warning text
￼   docker-compose.yml — quick local demo orchestration

Requirements
￼   Docker & Docker Compose (recommended), or:
  ￼   Python 3.11, Tesseract OCR installed, pip
  ￼   Node 18+, npm

Quickstart (Docker, recommended)
1.	Clone the repo:
   git clone <repo-url>
2.	Start services:
   docker-compose up --build
^[3. UI: http://localhost:3000](ordered-list-item-level:0)
^[4. API docs (backend): ￼

Quickstart (no Docker)
Backend:
￼   cd backend
￼   python -m venv .venv
￼   source .venv/bin/activate
￼   pip install -r requirements.txt
￼   uvicorn app.main:app --reload --port 8000

Frontend:
￼   cd frontend
￼   npm install
￼   npm start

How to run a single-image check (UI)
1.	Open the UI.
2.	Click "Choose file" and select a label image (photo or scan).
3.	Paste application metadata JSON into the metadata box (example below).
4.	Click "Run review".
5.	Inspect the extracted fields, checks, and verdict. Use "needs_review" to quickly triage and override when necessary.

Example metadata JSON for OLD TOM DISTILLERY:
{
  "brand_name": "OLD TOM DISTILLERY",
  "class_type": "Kentucky Straight Bourbon Whiskey",
  "alcohol_content": "45% Alc./Vol. (90 Proof)",
  "net_contents": "750 mL",
  "producer": "Old Tom Distillery, Bardstown, KY",
  "government_warning": "STANDARD"
}

Notes:
￼   For prototype, government_warning value "STANDARD" indicates the application included the required standard warning; the app verifies presence on label.
￼   ABV and net contents matching is strict equality in the prototype (adjustable).

Batch processing (manifest.zip)
￼   Create a zip that contains:
  ￼   image files (e.g., old_tom_001.jpg)
  ￼   manifest.json mapping file names to metadata objects

manifest.json example:
{
  "old_tom_001.jpg": {
    "brand_name": "OLD TOM DISTILLERY",
    "alcohol_content": "45% Alc./Vol. (90 Proof)",
    "net_contents": "750 mL",
    "government_warning": "STANDARD"
  },
  "stone_01.jpg": {
    "brand_name": "STONE'S THROW",
    "alcohol_content": "40% Alc./Vol.",
    "net_contents": "750 mL",
    "government_warning": "STANDARD"
  }
}

Upload the zip to /api/review/batch using the frontend batch upload or curl:
curl -X POST "￼" -F "zipfile=@manifest.zip"

Example curl (single)
curl -X POST "￼" -F "image=@old_tom_001.jpg" -F 'metadata={"brand_name":"OLD TOM DISTILLERY","alcohol_content":"45% Alc./Vol. (90 Proof)","net_contents":"750 mL"}'

Configuration & tuning
￼   FUZZY_MATCH_THRESHOLD (rapidfuzz token_sort_ratio): adjustable in backend/.env or processing.py (prototype default ~85)
￼   Preprocessing steps (resize, sharpen) in processing.py — tweak for camera angles or glare
￼   Toggle batch processing via PROCESS_BATCH env var

Validation rules (prototype)
￼   Brand: fuzzy match against application brand (configurable tolerance)
￼   ABV & net contents: exact-string match by default
￼   Government Warning: prototype checks presence; production must perform exact-text, font-weight, and positioning checks per TTB requirements

Known limitations
￼   OCR errors on extreme angles, glare, or very small type
￼   Government warning exact-format enforcement not implemented (prototype)
￼   No COLA integration; designed as standalone proof-of-concept

Security & deployment notes
￼   Prototype avoids external cloud OCR by default to accommodate restricted outbound networks
￼   Do not use prototype for production PII handling without agency security review and FedRAMP-compliant environment
￼   For production, add authentication, secure storage, audit logs, and a hardened deployment pipeline

Testing
￼   Backend unit tests: cd backend && pytest
￼   Frontend: cd frontend && npm test
￼   Use samples/ directory to validate edge cases (mixed case brand names, punctuation differences, small-footer warnings)

Next steps / suggested improvements
￼   Add image enhancement pipeline (deskew, de-glare) to handle poor photos
￼   Fine-tune extraction rules for TTB exact government warning text and location
￼   Add human-in-the-loop review UI with one-click accept/reject and quick edits
￼   Design integration plan and security requirements for COLA integration (auth, FedRAMP)
