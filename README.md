# SWYNEX – Application API (Task 02: Build Application API)

A zero-dependency Python REST API for creating, listing, inspecting, and updating synthetic recruitment applications backed by SQLite and seeded verbatim from `input/practice-data.csv`.

- **Scope:** **Task 02 — Build Application API** (SWYNEX Full Stack Development Internship, Curriculum V2), built directly from the preceding **Task 01** baseline output ([`work/task01-baseline.csv`](work/task01-baseline.csv)) and separate working copy ([`work/working-copy.csv`](work/working-copy.csv)).
- **Stack:** Python standard library (`http.server.ThreadingHTTPServer`, `sqlite3`, `csv`, `json`, `unittest`) + self-contained offline API Explorer UI (`web/index.html`) — **zero external dependencies or CDN links**.
- **Data Notice:** All 24 supplied records (`APPLICATION-0001`–`APPLICATION-0024`) and synthetic API examples (`APPLICATION-9001`–`9003`) are fictional practice data with zero PII, passwords, or API keys.

---

## 1. Original-to-Output Workflow

```mermaid
flowchart LR
    A["input/practice-data.csv\n(24 rows, 5 fields — Unmodified)"] --> B["src/db.py\n(Idempotent SQLite Seed)"]
    C["input/data-dictionary.csv\n(Field & Unit Rules)"] --> D["src/validation.py\n(Schema · RBAC · Transitions)"]
    E["data/synthetic-examples.json\n(Labeled Synthetic Demos)"] --> F["src/api_server.py\n(REST Create / List / Status)"]
    B --> F
    D --> F
    F --> G["data/applications.db\n(applications + status_history)"]
    F --> H["output/\napi-records.csv/.json\naudit-summary.json\napi-responses-sample.json"]
    F --> I["tests/test_api.py\n(T01–T06 Real HTTP Tests)"]
    I --> J["validation/\nvalidation-results.csv\ntest-evidence.log"]
    F --> K["web/index.html\n(Live API Explorer UI)"]
```

### Seeded Audit Summary (`output/audit-summary.json`)

| Metric | Counts |
|---|---|
| Total Records | **24** (`source = "supplied_csv"`) |
| `status` | `pending`: **10** · `open`: **9** · `closed`: **5** |
| `role` (application) | `owner`: **10** · `agent`: **8** · `requester`: **6** |
| `reviewer_role` | `recruiter`: **15** · `viewer`: **9** |
| `date_format_status` | `PLACEHOLDER_SYNTHETIC`: **24** (`WARN_NON_ISO_PLACEHOLDER`: **24**) |
| `reviewer_can_transition` | `True`: **12** · `False`: **12** (9 `viewer` + 3 `recruiter` already `closed`) |

---

## 2. REST API Endpoints

Full machine-readable contract: [`openapi.json`](openapi.json) (served at `GET /api/openapi.json`).

| Method | Endpoint | Description | Success / Error Codes |
|---|---|---|---|
| `GET` | `/health` | Health check and live record count | `200` |
| `GET` | `/api/summary` | Live aggregate counts from SQLite | `200` |
| `GET` | `/api/applications` | **List** & filter (`?status=&role=&reviewer_role=&q=&limit=&offset=`) | `200`, `400` |
| `POST` | `/api/applications` | **Create** a new synthetic record (`?strict_iso=true` optional) | `201`, `400`, `409` |
| `GET` | `/api/applications/{id}` | Retrieve single application + `status_history` | `200`, `404` |
| `PATCH` / `POST` | `/api/applications/{id}/status` | **Update status** enforcing RBAC and workflow rules | `200`, `400`, `403`, `404`, `409` |
| `GET` | `/api/applications/{id}/history` | Retrieve audit transition history from SQLite | `200`, `404` |

### Quick Examples (PowerShell)

```powershell
# List pending records assigned to recruiter
Invoke-RestMethod "http://127.0.0.1:8081/api/applications?status=pending&reviewer_role=recruiter"

# Create a synthetic record (APPLICATION-9001)
$body = @{
  application_id = "APPLICATION-9001"
  role = "requester"
  status = "pending"
  submitted_date = "2026-12-29T10:00:00Z"
  reviewer_role = "recruiter"
} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8081/api/applications" -ContentType "application/json" -Body $body

# Update status (pending -> open) as recruiter
$patch = @{ status = "open"; acting_reviewer_role = "recruiter" } | ConvertTo-Json
Invoke-RestMethod -Method Patch -Uri "http://127.0.0.1:8081/api/applications/APPLICATION-9001/status" -ContentType "application/json" -Body $patch
```

---

## 3. Workflow & Permission Rules

- **Supplied statuses only:** `pending`, `open`, `closed`.
- **Role separation:** Application `role` (`owner`, `agent`, `requester`) is strictly separate from `reviewer_role` (`recruiter`, `viewer`).
- **Permitted transitions:** `pending → open`, `pending → closed`, `open → closed` (by `recruiter` only).
- **Blocked transitions:**
  - `viewer` mutation → `403 Forbidden` (`UNAUTHORIZED_VIEWER_READ_ONLY`)
  - `closed → any state` → `409 Conflict` (`TERMINAL_STATE_CLOSED`)
  - `open → pending` / same-state move → `409 Conflict` (`PROHIBITED_TRANSITION`)

---

## 4. Validation Evidence (`T01`–`T06`)

All tests execute against a real `ThreadingHTTPServer` and temporary SQLite database via `py -m unittest -v tests/test_api.py`. Full raw log: [`validation/test-evidence.log`](validation/test-evidence.log).

| ID | Test Case | Expected Result | Observed Result | Status | Evidence |
|---|---|---|---|---|---|
| `T01` | Normal input | List 24 seeded records, match summary counts, create synthetic `APPLICATION-9001` (`201`), transition `pending → open → closed` (`200`), log 3 history rows. | `200` on health/summary/list, `201` created (`synthetic_api`, `VALID_ISO_8601`), `200` (`open`), `200` (`closed`, `is_terminal=true`), history `[CREATED, TRANSITION_APPLIED, TRANSITION_APPLIED]`. | **PASS** | `validation/test-evidence.log`, `output/api-responses-sample.json` |
| `T02` | Missing or empty input | Empty body, malformed JSON, blank required fields, and missing `acting_reviewer_role` return `400` without silent replacement. | All four returned `400` (`INVALID_JSON`, `VALIDATION_FAILED` with `date_format_status=MISSING`, `MISSING_ACTING_REVIEWER_ROLE`). | **PASS** | `validation/test-evidence.log`, `tests/test_api.py` |
| `T03` | Constraint violation | Viewer mutation `403`, `closed → open` `409`, `open → pending` `409`, `?strict_iso=true` placeholder date `400`. | Returned `403 UNAUTHORIZED_VIEWER_READ_ONLY`, `409 TERMINAL_STATE_CLOSED`, `409 PROHIBITED_TRANSITION`, and `400 PLACEHOLDER_SYNTHETIC`. | **PASS** | `validation/test-evidence.log`, `output/api-responses-sample.json` |
| `T04` | Duplicate ID & invalid enums *(synthetic)* | Duplicate `application_id` returns `409`; invalid ID/role/status/reviewer/date return `400`. | Returned `409 DUPLICATE_APPLICATION_ID` and `400` listing all 5 invalid field codes. | **PASS** | `validation/test-evidence.log`, `tests/test_api.py` |
| `T05` | Not found & invalid filter | Unknown ID returns `404` on `GET`/`PATCH`; invalid `?status=unknown` returns `400`. | Returned `404 NOT_FOUND` and `400 INVALID_FILTER`. | **PASS** | `validation/test-evidence.log`, `tests/test_api.py` |
| `T06` | SQLite persistence & CSV immutability | Created record persists across DB reopen; `input/practice-data.csv` SHA-256 unchanged. | Reopened DB returned `APPLICATION-9003` (`open`, `synthetic_api`); CSV SHA-256 unchanged. | **PASS** | `validation/test-evidence.log`, `tests/test_api.py` |

```text
Ran 6 tests in 3.891s

OK
```

---

## 5. Repository Structure

| Path | Purpose | Status |
|---|---|---|
| [`input/practice-data.csv`](input/practice-data.csv) | Supplied practice CSV (24 records, 5 fields) | **Unmodified** |
| [`input/mock-input.json`](input/mock-input.json) | Supplied JSON representation | **Unmodified** |
| [`input/data-dictionary.csv`](input/data-dictionary.csv) | Supplied field definitions & units | **Unmodified** |
| [`input/validation-template.csv`](input/validation-template.csv) | Supplied validation template (`T01`–`T03`) | **Unmodified** |
| [`work/working-copy.csv`](work/working-copy.csv) | Separate working copy of supplied input saved before changes | Working copy |
| [`work/task01-baseline.csv`](work/task01-baseline.csv) | Preceding Task 01 output (`workflow-output.csv`) used as workflow baseline | Preceding baseline |
| [`data/synthetic-examples.json`](data/synthetic-examples.json) | Clearly labeled synthetic demo payloads (`APPLICATION-9001`–`9003`) | Synthetic fixture |
| [`src/db.py`](src/db.py) | SQLite schema, idempotent CSV seed, audit history | Core API |
| [`src/validation.py`](src/validation.py) | Payload validation, date classification, RBAC transition engine | Core API |
| [`src/api_server.py`](src/api_server.py) | HTTP REST server (`/health`, `/api/applications`, `/status`, `/history`, `/summary`) | Core API |
| [`src/export_outputs.py`](src/export_outputs.py) | Reproducible output & sample transcript generator | Reproducibility |
| [`web/index.html`](web/index.html) | Offline API Explorer UI (Light/Dark mode, cobalt/teal palette) | Interactive UI |
| [`openapi.json`](openapi.json) | OpenAPI 3.0.3 API specification | API contract |
| [`output/`](output/) | Generated `api-records.csv/.json`, `audit-summary.json`, `api-responses-sample.json` | **Deliverable** |
| [`tests/test_api.py`](tests/test_api.py) | Automated HTTP test suite (`T01`–`T06`) | Validation tests |
| [`validation/`](validation/) | Recorded `validation-results.csv` and `test-evidence.log` | **Evidence** |
| [`docs/assumptions-and-decisions.md`](docs/assumptions-and-decisions.md) | Facts vs. proposed decisions, storage rules, limitations | Documentation |
| [`start_local.py`](start_local.py) | One-command launcher with health checks (`--check`, `--port`) | Local launcher |

---

## 6. How to Run Locally

```powershell
# 1. Start the API + Interactive Explorer on http://127.0.0.1:8081/
py start_local.py

#    (verify 5 endpoints and exit)
py start_local.py --check

# 2. Regenerate reproducible output/ files
py src/export_outputs.py

# 3. Run automated HTTP validation tests
py -m unittest -v tests/test_api.py
```

---

## 7. Assumptions & Limitations

See [`docs/assumptions-and-decisions.md`](docs/assumptions-and-decisions.md) for the full table. Key highlights:
- Placeholder `submitted_date` labels (`Submitted Date 1`–`5`) are preserved verbatim and flagged rather than silently overwritten.
- No real authentication exists in the supplied dataset, so `acting_reviewer_role` is passed explicitly to demonstrate server-side RBAC.
- Local sandbox only (`127.0.0.1`); no delete endpoint is added (auditability preserved; Task 02 focuses on create/list/status).

---

## 8. Submission Checklist

- [x] API repository with create (`POST`), list (`GET`), and status (`PATCH`/`POST`) endpoints.
- [x] Working files open successfully; input (`input/`), synthetic fixtures (`data/synthetic-examples.json`), and outputs (`output/`) clearly separated.
- [x] README documents tools, steps, original-to-output workflow, assumptions, and limitations.
- [x] Six validation cases (`T01`–`T06`) include expected result, observed result, pass/fail, and real HTTP evidence.
- [x] Zero passwords, API keys, PII, or confidential files; all sample data labeled synthetic.
