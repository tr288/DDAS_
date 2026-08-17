# DDAS — Data Download Duplication Alert System
## Backend Architecture, API Contract & Team Handoff Guide

---

## 1. System Overview & Architecture

The **DDAS Backend** is a high-performance FastAPI service designed to prevent institutional data duplication. It processes uploaded datasets, generates exact SHA-256 cryptographic hashes and 64-bit SimHash fuzzy fingerprints, detects duplicate or near-duplicate files, and tracks institutional storage savings.

```
+-------------------+           +-------------------+           +-------------------+
|                   |           |                   |           |                   |
|   React Frontend  |  -------> |  FastAPI Backend  |  -------> | Database (Postgres|
|  (User & Admin)   |  <------- |   (/api/v1/...)   |  <------- |   or SQLite)      |
|                   |           |                   |           |                   |
+-------------------+           +-------------------+           +-------------------+
        ^                                 |
        |======= WebSocket Alerts ========|
                   (/api/v1/ws/alerts)
```

---

## 2. Core Backend Logic — How It Works

### A. Streaming Upload & Dual Hashing Strategy
When a file is submitted for checking or storage:
1. **Streaming Storage**: The backend streams the upload in 1MB chunks to a private temporary file. Upload size is capped at `MAX_UPLOAD_BYTES` (default: 1GB).
2. **SHA-256 Hash**: Guarantees 100% exact duplicate detection.
3. **64-bit SimHash Fingerprinting**:
   - Content is broken into chunks, hashed using BLAKE2b, and combined into a 64-bit bit-vector.
   - Near-duplicate match quality is computed via **Hamming Distance Similarity**:
     $$\text{Similarity Score (\%)} = \text{round}\left(\frac{64 - \text{Hamming Distance}}{64} \times 100\right)$$
   - Files with similarity $\ge 88\%$ are flagged as **near-duplicates**.

---

### B. Two-Step Upload Safeguard (Check → Receipt → Persist)
To prevent accidental duplicate storage and handle network race conditions:

```
[ Step 1: POST /api/v1/check-upload ]
      │
      ├──> Hashes file & queries database
      │
      ├──> If UNIQUE: Returns check receipt (expires in 15 mins)
      └──> If DUPLICATE: Returns match details + emits WebSocket Alert
      │
[ Step 2: User Decision ]
      │
      ├──> Option A (Unique File): POST /api/v1/upload + receipt_id
      │     └──> Validates receipt -> Saves physical file -> Marks receipt consumed
      │
      └──> Option B (Duplicate Override): POST /api/v1/duplicate-overrides + reason
            └──> Logs auditable override record -> Reuses existing file storage (0 extra bytes)
```

---

### C. Zero-Waste Storage Deduplication
- Files are saved on disk under a content-addressable storage key: `storage/{sha256[0:2]}/{sha256}`.
- If a user overrides a duplicate warning and forces an upload, **no second copy is saved to disk**. The database records the audit log and links to the canonical file, saving storage space.

---

### D. Real-Time WebSocket Alerts
- Administrators or client browsers connected to `WS /api/v1/ws/alerts` receive instant push notifications whenever a user triggers a duplicate detection check.

---

## 3. Complete API Endpoints Reference

Base URL: `http://localhost:8000/api/v1`

### 1. `POST /api/v1/check-upload`
- **Purpose**: Inspects a file without saving it to disk permanently.
- **Form Data**:
  - `file`: File binary
  - `uploader_id`: String (user ID/email)
  - `department`: String (optional, e.g., "Finance", "HR")
- **Response**:
  ```json
  {
    "receipt_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "status": "duplicate", // or "unique"
    "sha256": "cfa91999db71fa6c2a595b0b13303fa2baeb05e03a749d50675c951d7af9ff02",
    "size_bytes": 1048576,
    "duplicate": {
      "kind": "exact", // "exact" or "near"
      "similarity_score": 100,
      "file": {
        "id": "e4a21...",
        "filename": "existing_dataset.csv",
        "uploader_id": "user_john",
        "department": "Finance",
        "size_bytes": 1048576,
        "created_at": "2026-08-16T20:00:00Z"
      }
    },
    "expires_at": "2026-08-16T21:30:00Z"
  }
  ```

---

### 2. `POST /api/v1/upload`
- **Purpose**: Permanently stores a unique file. Requires a valid, unconsumed, unexpired receipt from `check-upload`.
- **Form Data**:
  - `file`: File binary
  - `receipt_id`: UUID string
  - `uploader_id`: String
  - `department`: String (optional)
- **Response** (`201 Created`):
  ```json
  {
    "file_id": "b9f2c10a-...",
    "status": "stored",
    "sha256": "cfa91999db71fa6c2a595b0b13303fa2baeb05e03a749d50675c951d7af9ff02",
    "size_bytes": 1048576
  }
  ```

---

### 3. `POST /api/v1/duplicate-overrides?uploader_id={user_id}`
- **Purpose**: Records an intentional duplicate download override with a mandatory business justification.
- **JSON Body**:
  ```json
  {
    "receipt_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "matched_file_id": "e4a21...",
    "reason": "Required for isolated departmental auditing",
    "department": "HR"
  }
  ```
- **Response**:
  ```json
  {
    "status": "override_logged",
    "storage_reused_bytes": 1048576,
    "matched_file_id": "e4a21..."
  }
  ```

---

### 4. `GET /api/v1/dashboard-stats`
- **Purpose**: Powers the Admin & Institutional Dashboard analytics.
- **Response**:
  ```json
  {
    "total_unique_files": 42,
    "total_unique_storage_bytes": 10737418240,
    "storage_saved_bytes": 5368709120,
    "duplicate_rate_percent": 33.33,
    "checks_total": 63,
    "trend": [
      { "date": "2026-08-16", "checks": 12, "duplicates": 4 }
    ],
    "department_breakdown": [
      { "department": "Finance", "events": 20, "duplicate_saved_bytes": 2147483648 }
    ]
  }
  ```

---

### 5. `GET /api/v1/recent-activity?limit=25`
- **Purpose**: Returns the activity audit feed for the Admin & User pages.

---

### 6. `WS /api/v1/ws/alerts`
- **Purpose**: Real-time WebSocket channel for broadcasting duplicate alerts to admin clients.

---

## 4. What to Hand Over to the Frontend Team

Give the Frontend Team these instructions to integrate React with the backend:

1. **Replace `src/services/api.js` Mock Calls**:
   - Change `mockApi` functions to fetch from `http://localhost:8000/api/v1`.

2. **Implement the 2-Step Upload Flow**:
   - **Step 1**: When user selects a file to download/add, call `POST /api/v1/check-upload`.
   - **Step 2A (If `status === "unique"`)**: Call `POST /api/v1/upload` with the `receipt_id`.
   - **Step 2B (If `status === "duplicate"`)**: Display the **Duplicate Alert Modal** showing similarity score, existing filename, and original uploader.
     - If user cancels: Abort.
     - If user clicks "Override & Use Existing": Call `POST /api/v1/duplicate-overrides` with the user's entered reason text.

3. **Dashboard Integration**:
   - Replace local storage statistics in Admin Dashboard with `GET /api/v1/dashboard-stats`.
   - Replace activity table data with `GET /api/v1/recent-activity`.

4. **WebSocket Notifications**:
   - Open a WebSocket connection to `ws://localhost:8000/api/v1/ws/alerts` on the Admin dashboard to show live toast notifications when duplicates are detected.

---

## 5. What to Hand Over to the Backend Team

Give the Backend Team these instructions for maintainability, database configuration, and future expansion:

1. **Database Configuration**:
   - Local Dev: Standard zero-install SQLite (`sqlite+aiosqlite:///./ddas.db` in [.env](file:///c:/Users/prroh/Documents/Codex/2026-08-16/build/outputs/ddas-backend/.env)).
   - Production / Staging: PostgreSQL 15+ (`postgresql+asyncpg://user:pass@host:5432/ddas`).

2. **Core Source Code Structure**:
   - `app/main.py`: FastAPI initialization, CORS middleware, lifespan table creation, and WebSocket hub.
   - `app/routers/api.py`: All 6 DDAS API routes, streaming file reader, and fuzzy match prefiltering.
   - `app/services/fingerprints.py`: BLAKE2b 64-bit SimHash vector fingerprint generator and Hamming similarity calculator.
   - `app/models.py`: SQLAlchemy models (`FileRecord`, `CheckReceipt`, `ActivityLog`, `DuplicateAlert`).
   - `seed.py`: Utility script to re-populate sample data (`python seed.py`).

3. **Next Technical Tasks for Backend Team**:
   - **Auth Integration**: Connect JWT authentication (OAuth2 / Bearer tokens) to extract `uploader_id` from token claims rather than form parameters.
   - **File Download Endpoint**: Add `GET /api/v1/files/{file_id}/download` with streaming response and authorization checks.
   - **Alembic Migrations**: Add Alembic migration scripts before deploying to shared production databases.
   - **S3 / Blob Storage Adapter**: Replace `storage_root` local filesystem moves with an S3/Supabase Storage client when scaling horizontally.

---

## 6. How to Run & Verify Locally

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
2. **Initialize Database & Seed Data**:
   ```bash
   python seed.py
   ```
3. **Run Dev Server**:
   ```bash
   uvicorn app.main:app --reload
   ```
4. **Run Test Suite**:
   ```bash
   python -m pytest --basetemp=./storage/pytest_tmp -p no:cacheprovider
   ```
