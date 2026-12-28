# Assumptions, Decisions & Limitations

**Project:** SWYNEX Simulated Recruitment Portal — Task 02: Build Application API  
**Data Notice:** All records in `input/` and `data/synthetic-examples.json` are fictional synthetic practice data with zero PII, passwords, or API keys.

---

## 1. Supplied Facts vs. Proposed Decisions

| Topic | Type | Detail |
|---|---|---|
| Core record schema | **Supplied fact** | `input/practice-data.csv` & `input/mock-input.json` supply 24 unique records with 5 fields: `application_id`, `role`, `status`, `submitted_date`, `reviewer_role`. |
| Status values | **Supplied fact** | Exactly 3 values: `pending` (10), `open` (9), `closed` (5). No extra statuses are introduced. |
| Role separation | **Supplied fact** | Application `role` (`owner`, `agent`, `requester`) is distinct from `reviewer_role` (`recruiter`, `viewer`). |
| Placeholder dates | **Supplied fact** | `data-dictionary.csv` lists `ISO date/time`, whereas `practice-data.csv` stores `Submitted Date 1`–`5`. Values are preserved verbatim and flagged `PLACEHOLDER_SYNTHETIC` / `WARN_NON_ISO_PLACEHOLDER`. |
| Transition rules | **Proposed decision** | `pending → open`, `pending → closed`, and `open → closed` are permitted for `acting_reviewer_role = "recruiter"`. `closed → any state` and `open → pending` return `409 Conflict`. |
| Viewer RBAC | **Proposed decision** | `acting_reviewer_role = "viewer"` is read-only; status mutation requests return `403 Forbidden` (`UNAUTHORIZED_VIEWER_READ_ONLY`). |
| HTTP framework | **Proposed decision** | Implemented with Python standard library (`http.server.ThreadingHTTPServer` + `sqlite3`) for zero-dependency reproducibility on any Python 3.10+ environment. |
| Synthetic API examples | **Proposed decision** | Additional create/status demo payloads (`APPLICATION-9001`–`9003`) are stored separately in `data/synthetic-examples.json` and tagged `source = "synthetic_api"` inside SQLite. |

---

## 2. Database & Storage Rules

- `input/practice-data.csv` is **never modified** by API calls.
- On startup, `ApplicationDB` creates `data/applications.db` with two tables (`applications`, `status_history`) and seeds the 24 supplied CSV records idempotently (`source = "supplied_csv"`).
- Newly created records via `POST /api/applications` are labeled `source = "synthetic_api"` and appended to `status_history` with code `CREATED`.
- Every valid status update via `PATCH`/`POST /api/applications/{id}/status` updates `applications.status`, refreshes `updated_at`, and appends an audit row to `status_history`.

---

## 3. Known Limitations

1. **No real authentication / sessions:** Because no user accounts exist in the supplied CSV, `acting_reviewer_role` is passed explicitly in the JSON request body to demonstrate server-side RBAC enforcement.
2. **Placeholder `submitted_date` strings:** Chronological date-range filtering is not performed on `Submitted Date 1`–`5`; strict ISO validation is opt-in via `?strict_iso=true` on `POST /api/applications`.
3. **Local sandbox only:** CORS is permissive for local browser testing (`127.0.0.1`); this service is not hardened for production internet deployment.
4. **No delete endpoint:** Records are intentionally preserved for auditability (Task 02 requires create/list/status endpoints).
