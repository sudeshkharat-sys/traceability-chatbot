# Project memory (read this at the start of every session)

## Parts Visualizer (PartLabeler) showed 0 failures on the server but worked locally

**Symptom:** After uploading the Excel and annotating a drawing (tyre, engine, headlamp...), the
local app showed failure counts and graphs. The deployed server showed 0 everywhere, with the
same code.

**Root cause:** `nashik-chatbot-pq/app/queries/part_labeler_queries.py` used optional-filter
SQL like

    AND (:base_model IS NULL OR base_model = ANY(:base_model))

When no filter is selected the Python value is `None`. With **psycopg 3** (the server) the
parameters are sent separately from the SQL ($1, $2...), so Postgres cannot infer the type of a
bare `NULL` and raises

    psycopg.errors.AmbiguousParameter: could not determine data type of parameter $2

**psycopg2** (local) pastes values into the SQL text on the client, so `NULL IS NULL OR ...`
is valid and the same query worked. The request therefore returned HTTP 500 on the server only.

**Why it looked like 0 and not an error:** the frontend (`PartLabeler.js`,
`updateAllLabelFailures` / `updateAllLabelFailuresAllSources`) wrapped the fetch in
`try/catch` and set the count to 0 in the `catch`, and it did not check `res.ok`. A 500
response (`{"detail": ...}`) has no `failureCount`, so the sum was also 0. A real zero and a
failed request looked identical. Data, Excel upload, user_id, and the label saving were not
the problem.

**Fix (commit 24d3d1b):** every list parameter is cast explicitly, so it works on both drivers:

    AND (CAST(:base_model AS text[]) IS NULL OR base_model = ANY(CAST(:base_model AS text[])))

Applied to base_model, mis_bucket, mfg_qtr, month_val, buyoff_stage, defect_type,
battery_motor, online_offline, search_terms (warranty, RPT, GNOVAC, RFI, ESQA, EV queries).

**Follow-up (frontend):** failed lookups now log to the console and show a red banner above the
workspace listing the parts/sources that failed, so an error is never shown as a silent 0.

## Rules for new SQL (do this every time)
- Any optional list filter written as `:param IS NULL OR col = ANY(:param)` MUST use
  `CAST(:param AS text[])` in both places. Never use a bare `:param IS NULL`.
- Never swallow API errors into a default value (0, [], ...). Check `res.ok`, log the error,
  and show it to the user.
- Do not assume local equals server. Local may run psycopg2, the server was seen running
  psycopg 3. `requirements.txt` has `psycopg2-binary` and `sqlalchemy` unpinned. Local has
  `psycopg2-binary==2.9.12`, `psycopg==3.3.3` (also installed), `SQLAlchemy==2.0.49`.
  Pinning was discussed and deliberately deferred (live server, Docker rebuild risk).

## How to debug "works locally, wrong on server"
1. Browser F12 -> Network (tick Keep log) -> filter `warranty-lookup` -> check Status and the
   Response tab. 500 with a SQL error means a backend/query problem. `[]` means no rows for
   that `userId`.
2. Also check `/api/data-status?userId=<id>` to see how many rows are loaded for that user.

## Deployment facts
- Server backend runs in Docker (`python main.py`, `/usr/local/bin/python3.11`); the user has
  no Docker/sudo access on it. Code changes need an image rebuild/redeploy to take effect.
- Workflow: work happens in the GitHub repo; files are then copied into a second folder that
  syncs to Bitbucket `main`, which is what the server deploys from. A fix is not live until
  it is in Bitbucket `main` and redeployed.
- Session branches: `ccr-e3f750a0-2ix3pe` (earlier session) and `ccr-4620f8cf-k0pj1s`
  (this fix); both carry the SQL fix.
- Roles/permissions live in two places that must be kept identical:
  `backend/api/deps.py` (`ROLE_ALLOWED`) and `frontend/src/services/api/authService.js`.
- The user works on Windows PowerShell locally (no `grep`; use `Select-String` or `findstr`)
  and the server is Linux over Azure Bastion.

## VAPT work (Nov 2026) - branch `vapt-fixes` (working branch stays `ccr-e3f750a0-2ix3pe`)

**Two scans:** (1) Checkmarx code scan, report `pfmea_ai/report_updated.pdf` (216 pages, 237 issues:
4 Critical, 12 Medium, 221 Low). (2) Acunetix live scan, run by the testers against UAT
(`https://mai-quality-bot-uat.m-devsecops.com/`, Azure VM private IP 10.226.0.19). Test accounts: see
`pfmea_ai/aiagvda_updated.pdf` and `nashik-chatbot-pq/scripts/create_vapt_users.py`.

**Done on `vapt-fixes`** (commits 9cf54fd, 4de22de):
- `scripts/create_users.py`: username/email validated (Checkmarx "command injection" = false positive on `input()`).
- `scripts/data_loading.py`: Neo4j password now from env `NEO4J_PASSWORD` (no hardcoded value).
  Also asks 3 confirmations (YES / BACKUP-DONE / DELETE-ALL-DATA) because it DELETES the whole Neo4j graph.
- `main.py`: `/docs` and `/openapi.json` off unless env `ENABLE_API_DOCS=true`.
- `nginx.conf`: login/signup rate limit (10/min/IP, 429), `server_tokens off`, CORS on `/documents/` = own host only.
- Error leaks: API routes, health routes, `part_labeler_service` return a generic message; details go to server log.
  Left alone on purpose: `app/tools` and `app/agents` (errors are fed back to the LLM so it can retry) and
  user-facing ValueError messages (username taken, invalid credentials, PFMEA 400s).
- Logs: no usernames/query text in `state_db_connector.py` / `auth_service.py` logs.

**NOT done yet / open:**
- Token in `sessionStorage` (10 Medium Checkmarx findings, `authService.js`): proper fix = httpOnly cookie. Risky
  (login, every API call, logout, /ws, downloads, CSRF). Plan: do it behind an off-by-default switch, only if
  the testers insist. Ask them whether Medium findings must be zero.
- CSP in `nginx.conf` still has `'unsafe-inline' 'unsafe-eval'` and `http:`. Tightening can blank the React/Three.js UI. Test on UAT only.
- PDF viewer (`PdfViewerModal.js` line 9) loads pdf.worker from `unpkg.com`. May fail with no internet / strict CSP;
  better to serve the worker locally.
- Frontend Low findings not fixed: Secret Leak / Privacy Violation in error messages (`deleteUser`, `updateRole`, `signup`).
- Missing HSTS finding is probably a false positive (nginx already sends the header).
- Old Neo4j password was hardcoded in `data_loading.py` and is still in git history (see
  `git show 6ff0b03:nashik-chatbot-pq/scripts/data_loading.py`). Rotate it if it is the live one. Do NOT write it in code or in this file.

**Data safety facts:**
- Postgres = users/passwords, chat history, labels, warranty tables. Neo4j = traceability graph built from CSVs.
  OpenSearch = vectors (rebuildable). `uploads_data` volume = 3D models and station docs.
- `docker compose down` keeps data (named volumes). NEVER use `down -v`: it deletes all volumes.
- `data_loading.py` reads CSVs from `/app/csv-data` inside the container. That path is NOT mounted in
  `docker-compose.yml` or copied in the Dockerfile, so where the CSVs live on the server is UNKNOWN. Find out before ever running it.

**Caution about my earlier advice:** the user has no Docker/sudo on the server and deploys through Bitbucket `main`
(see Deployment facts). Backup/deploy commands that need `docker` must be run by whoever has server access.

## VAPT round 3 (Acunetix scan, `pfmea_ai/test3.pdf`, scanned Dec 4 after Friday's auth commits)
**Findings:** Critical lodash 4.17.21 (CVE-2026-4800); High path traversal / LFI (`GET /%2fetc%2fpasswd` returned the file);
Medium `/uploads/` folder listing, lodash prototype pollution, HSTS, weak TLS ciphers; Informational CSP/COOP/COEP/CORS `*`/source maps.
**Cause of traversal:** `main.py` SPA catch-all did `frontend_path / full_path`; a path starting with `/` replaces the base in pathlib.
**Fixed (all safe, no DB touched):**
- `main.py`: resolved path must stay inside the build dir (`is_relative_to`).
- `nginx.uat.conf`: `autoindex off` on `/uploads/` (direct file links still work). Debug: set `autoindex on;` + `nginx -s reload`.
- `frontend/package.json`: `overrides` lodash `^4.18.0` (lock now 4.18.1). Rebuild frontend and click every module before deploy.
- `Dockerfile`: `GENERATE_SOURCEMAP=false` by default. Debug build: `--build-arg GENERATE_SOURCEMAP=true`.
**Deliberately NOT changed (can break the app):**
- CSP tightening: could blank Z-Stage 3D viewer (blob:/workers), PDF.js worker, Teams `frame-ancestors`. Use `Content-Security-Policy-Report-Only` first.
- `Access-Control-Allow-Origin: *` on `/uploads/`: it only controls other websites READING files, NOT uploading. Restrict only after checking Teams/other origins load them.
- TLS cipher list: removing too many can lock out old browsers / Zscaler. Remove only weak ones, test from a company laptop.
**Rule we follow:** every hardening change should have a way for us to turn it off for debugging (env var, build arg, or one clearly commented nginx line) while the default stays safe.
**Open:** the scan report contains a live `session=` cookie; if that account is active, treat it as exposed.

**Round 3 addendum (nginx.uat.conf):**
- `/uploads/` location now repeats HSTS + `X-Content-Type-Options`. Reason: nginx drops ALL server-level `add_header` lines in a location that has its own `add_header`, so the scan flagged HSTS only on `/uploads/` URLs.
- Removed CBC cipher `ECDHE-RSA-AES256-SHA384` (the one cipher Acunetix named). Four GCM ciphers remain. If an old client or Zscaler fails to connect, add it back and `nginx -s reload`.
- Other headers (X-Frame-Options, Referrer-Policy, CSP) are also dropped on `/uploads/` for the same reason; not repeated yet.
- `nginx.uat.conf`: `Referrer-Policy` changed to `strict-origin-when-cross-origin`; added `Permissions-Policy` (camera, microphone, geolocation, payment, usb off).
  Both also repeated inside `/uploads/` (same add_header inheritance reason). Frontend has no camera/mic/location/fullscreen code.
  If a future feature needs one of them (for example video recording), remove it from the Permissions-Policy line and reload nginx.
  `nginx.conf` (non-UAT) was not changed.

## Deployment facts and how we send changes (learned Dec 9 2026)
**Two folders, two repos (they do NOT share git history, so never merge one into the other):**
- Local git folder = GitHub repo, branch `vapt-fixes`. Code is in the `nashik-chatbot-pq` sub-folder. We work and test here.
- Server folder = Bitbucket `main`. Its root IS `nashik-chatbot-pq`, so GitHub `nashik-chatbot-pq/X` maps to server folder `X`.
- Bitbucket `main` is what the server deploys from. Nothing is live until it is pushed there and redeployed.
- Never copy into the server folder: `memero.md`, `.claude`, `pfmea_ai/` (scan reports), `package-lock.json`, `.env`, `ssl`, keys.
  (`package-lock.json` is skipped on purpose: the Docker build runs `npm install`, which reads the lodash `overrides`.)
- UAT nginx uses `nginx.conf` in the server folder (compose mounts `./nginx.conf`). `nginx.uat.conf` exists only in GitHub; it is
  not in the server folder. Do not copy it over `nginx.conf` (server name and other lines may differ). Make small edits instead.

**How we verify and send, step by step (Git Bash):**
1. Local folder: make a patch of only our commits for the code files:
   `git diff <first-commit>~1 <last-commit> -- nashik-chatbot-pq/main.py nashik-chatbot-pq/Dockerfile nashik-chatbot-pq/frontend/package.json > ~/vapt3.patch`, then `cat` it and read every `+`/`-` line.
2. Server folder: `git status` must be clean and `git pull` done. Then `git apply --check -p2 <patch>`. Only on "OK" apply it.
   `git apply -p2 --include='main.py' --include='frontend/package.json' <patch>` applies chosen files only.
3. If one file does not apply (the Dockerfile did): insert the lines with a small `awk`/`sed` command, first checking the anchor line
   appears exactly once (`grep -n`). Never overwrite a whole file with the local copy (it can erase server-side changes).
4. `git diff` and `git status --short`: only the expected files, small numbers. Then commit. Check with `git show --stat HEAD`.
5. Windows shows "LF will be replaced by CRLF": harmless line-ending warning.
6. `git push` to Bitbucket `main` starts the deploy.

**Server deploy steps (Linux, Azure Bastion):**
1. `git pull`, then `git log --oneline -3` to confirm our commits.
2. `docker compose down` (NEVER add `-v`: it deletes Postgres, Neo4j and uploads data).
3. `docker volume ls | grep frontend-build`, then `docker volume rm <that name>` (only this one). Without it nginx keeps serving the OLD frontend.
4. `docker compose build`, then `docker compose up -d`. Down+up recreates nginx, so it reads the new `nginx.conf`.
5. `docker compose ps`, `docker exec traceability-nginx nginx -t`.
6. Rollback of an nginx change: `git revert <commit>`, push, repeat steps 1-4.

**Checks after deploy (run ON the server with localhost; the server cannot resolve its own public name):**
- `curl -sk -o /dev/null -w "%{http_code}\n" https://localhost/` -> 200
- `curl -sk -o /dev/null -w "%{http_code}\n" https://localhost/uploads/` -> 403 (folder list closed; file links and uploads still work)
- `curl -sk "https://localhost/%2fetc%2fpasswd" | head -c 200` -> starts with `<!doctype html>`, never `root:x:0`
- `curl -skI https://localhost/ | grep -i "strict-transport\|referrer\|permissions"` -> 3 headers
- Source map: get the main js name from `curl -sk https://localhost/ | grep -o 'main\.[a-z0-9]*\.js'`, then HEAD `/static/js/<name>.map` -> 404
- Browser: log in, open each card, upload one file and open it again, F12 console has no red errors; open the site from a company laptop (Zscaler).
- A blank page at `/%2fetc%2fpasswd` in the browser is correct (React shows nothing for that path).

**Known harmless issue:** nginx shows `(unhealthy)` in `docker compose ps`. The healthcheck runs `wget http://localhost/health` on port 80,
which redirects to the public name, and the server cannot resolve it ("bad address"). Users are not affected (`restart: unless-stopped`
does not restart for unhealthy). Not caused by VAPT changes. Possible later fix: healthcheck to `https://localhost/health` with
`--no-check-certificate`. Do it in a separate change, not during retest.

**Local Neo4j note:** a local Neo4j on a laptop is empty (traceability answers say "no data"). Real graph data is on the server. For local tests
either point `NEO4J_URL` in the local `.env` at the server Neo4j (read-only questions only; never run `scripts/data_loading.py` against it) or use UAT.

**Status after Dec 9 deploy:** all Critical/High/Medium findings of the Dec 4 Acunetix scan are fixed and checked on the server. Still open
(Informational): CSP (6), CORS `*` on /uploads/, COOP, COEP. Next: testers re-run the scan; justify or fix the open ones (CSP report-only first).

## Data security and Azure OpenAI (Dec 9 2026) - PENDING: discuss with manager first, do NOT change yet
**Context:** in the QLense call the business said the data is private and asked how it is kept safe.

**Azure OpenAI and training (to confirm before promising):**
- As far as we know, Microsoft's Azure OpenAI terms say prompts and answers are not used to train OpenAI or Microsoft
  models and are not shared with OpenAI. Microsoft may keep prompts up to 30 days for abuse monitoring; a company can apply
  to switch that off ("modified abuse monitoring").
- Could not open Microsoft's page from the Claude session (learn.microsoft.com blocked). Check the current page
  "Data, privacy, and security for Azure OpenAI Service" and ask IT: which Azure region, and is abuse monitoring off.
- The app uses Azure OpenAI (`AZURE_CHAT_ENDPOINT`), not public OpenAI.

**What really goes to the model:** the user's question PLUS the matching data rows (for example warranty rows with dealer
verbatim, part, vendor). So "data never leaves our server" is NOT true. True statement: it goes only to the company's own
Azure OpenAI resource and is not used for training (once confirmed).

**What we can assure today (checked in code):** runs on the company Azure server in Docker; uploads stored in our Postgres;
HTTPS; login + server-side role checks; httpOnly cookie sessions; login rate limit; QLense search filters by `user_id`
(each user sees only their own uploads); generic errors, no usernames in logs; VAPT in progress.

**Gaps to discuss with manager (not changed yet):**
1. `docker-compose.yml` publishes ports on all interfaces: Postgres 5432, Neo4j 7474/7687, OpenSearch 9200/9600,
   backend 5000 (bypasses nginx). OpenSearch has `plugins.security.disabled=true` (no password).
   If Azure firewall (NSG) does not block these, the databases can be read directly from the network.
   Possible fix (later, after approval): bind them to `127.0.0.1:<port>:<port>` or remove the port lines; nginx keeps 80/443.
   Before changing: check who/what uses these ports directly (for example someone connecting to Neo4j 7474 from a laptop).
2. Password hashing upgrade is behind `PASSWORD_HASH_UPGRADE` (off by default). Check it is on in UAT/production.
3. Encryption at rest and backups: unknown from the repo. Ask IT.

**Suggested line for the business (after confirming with IT):** QLense runs on our company Azure server. Only logged-in
users with the right role see data, and each user sees only their own uploads. For answers, the question and the matching
records go to our company's Azure OpenAI resource, which under Microsoft's terms is not used to train models or shared
with OpenAI. Region and abuse-monitoring settings are being confirmed with IT; open database ports are being closed as part of VAPT.

## QLense: how the two agents and the document pipeline work (discussed Dec 10 2026)
**Two separate agents (landing page cards):**
- "Qlense guideline and standard" (`feature=guideline`) = `StandardsGuidelinesAgent`. Only document Q&A: tools `search_standards`, `think`, `write_todos`.
  Output events: thinking, progress, token, citations, error. ALL retrieved chunks are sent as citations (no filtering).
- "QLense Assistant" (`feature=qlense`) = `QLenseAgent`, two phases.
  Phase 1: `search_quality_issues` runs FIXED SQL (not LLM-written) over 5 tables (Warranty, RPT, GNOVAC, RFI, eSQA), filtered by `user_id`,
  up to 100 rows per table, table is rendered by the UI from the tool result (LLM never retypes rows).
  Phase 2 (only after the user asks): `search_standards` over the `Problem_Solved` PDFs; the prompt forbids inventing a fix;
  citations are kept only if the document name appears in the answer text.
- Both agents share ONE tool (`search_standards`) and ONE index setting (`OPENSEARCH_INDEX_NAME`; code default `qlense_assistant_index`,
  `.env.example` says `standard_guidelines_index`). Check what the real server `.env` has: Guidelines and Assistant may be reading the same index.

**Document pipeline (no SharePoint or Google code exists in the repo):**
1. Files sit in a LOCAL folder (`DOCUMENT_INPUT_DIRECTORY`; Assistant PDFs in `data_qlense/Problem_Solved/`). Scanner reads only `*.pdf`/`*.Pdf`,
   not sub-folders, not docx/xlsx/pptx. Someone must copy files in by hand.
2. `invoke scrape-documents`: SHA256 hash per file, row in Postgres `scraped_docs` with status `incomplete`.
   Edited file = new hash = new row; old chunks are NOT deleted (old and new text can both be searchable).
3. `invoke create-embeddings`: Docling converts PDF (OCR off, tables on, 300 s timeout) -> HybridChunker (tables as Markdown, headings kept)
   -> Azure OpenAI embeddings (`text-embedding-ada-002`) -> OpenSearch (faiss, batches of 50, id `{doc_id}_{n}`) + copy in Postgres `chunks`.
   Chunk hash skips unchanged chunks. Document becomes `complete` only with zero errors. Scanned (image) PDFs give empty text because OCR is off.
4. Question time: embed the question, OpenSearch returns top 5 chunks (max 10), LLM answers from them.
**Why OpenSearch (our reasoning, not written in the repo):** fast nearest-meaning vector search, keyword search possible, metadata stored with
each vector, self-hosted in Docker. Postgres only does bookkeeping (`scraped_docs`, `chunks`). OpenSearch container uses about 5 GB RAM.
**Answers are only as current as the last ingestion.** Ask the data owner: who copies files in, and who re-runs the two invoke commands?

## QMS data plan (requirements from the team, Dec 10 2026) - design only, nothing built yet
**Requirements heard:** data in a Google Cloud Storage (GCS) bucket; cross-product functionality; compliance; data privacy; a BRD;
chat agent and queries must reach the bucket content; QMS file types mp4, xls, docx, zip, pptx; data includes part parameter measurements.
**Design:** GCS bucket -> sync job (read-only service account) -> catalog table in Postgres + local copy -> classify by type ->
docx/pptx/pdf: Docling -> chunks -> OpenSearch; xls/xlsx: rows into Postgres tables + fixed-SQL tool (like `search_quality_issues`);
zip: unpack safely (size, file count, depth limits, no zip-slip) then route each inner file; mp4: speech-to-text, phase 2 only if needed.
**Decisions taken as advice:**
- The chat agent should NOT call the bucket directly. It queries OpenSearch (text) and a Postgres catalog (file list). Only the sync job holds bucket credentials.
- Measurements go to SQL, not vectors (exact values, ranges, pass/fail need maths).
- Cross-product: put `product`, `model`, `plant`, `part_no`, `doc_type`, `source`, `allowed_roles` as metadata on every chunk and row; tools take optional filters.
  Prefer a separate QMS index (or a metadata filter). Today `search_standards` is fixed to one global index.
- Use the GCS `generation` number and md5 to detect replaced files, and delete old chunks of a replaced file.
- Spreadsheets need a mapping per template (merged cells, units, header rows). Need sample files before designing columns.
**Privacy gaps found in today's code (see also the Azure section above):**
1. Chat REST/WebSocket (`/conversations/.../ws`) trusts `user_id` (default 1) and `agent_type` sent by the browser; no token or role check there.
   Other modules use `require_modules(...)`. The landing-page role check is only in the browser.
2. OpenSearch security is disabled and port 9200 is published (same for Postgres 5432, Neo4j).
3. No per-document permission: any user of an agent can retrieve any chunk in its index. Fix: `allowed_roles` on chunks + filter at search time.
4. Chunks and answers go to Azure OpenAI (policy question for the manager).
5. Guidelines agent returns all retrieved chunks as citations. 6. No audit table of who asked what.
**BRD outline:** purpose/users, in/out of scope, data sources (bucket, folders, owner, update rate), functional needs, metadata, access control,
privacy and compliance (name the standards, for example ISO 9001 / IATF 16949, to be confirmed), non-functional (volume, speed, audit, retention),
acceptance criteria (for example 20 real questions with known answers), risks.
**Questions to ask the manager:** what "bucket access directory by chat agent and query" means; bucket name, layout, size; what "cross product" means;
which compliance standards; may QMS text go to Azure OpenAI; who sees which folders; do the mp4 files matter; sample xlsx files and the BRD;
which agent should serve QMS (Guidelines, Assistant, or a new third one).
**Suggested order:** (1) token + role check on the chat WebSocket, (2) close DB/OpenSearch ports, (3) manager answers, (4) GCS sync job,
(5) metadata + `allowed_roles` in ingest and search, (6) xlsx measurements, (7) zip, (8) mp4 only if justified.

## QMS meeting 2 notes (Dec 2026) - requirements and open questions, design only
**What the QMS team said about today:**
- Portal documents should be separated by user / role. Current QMS has NO separation.
- Users upload files into their Google bucket in no fixed order.
- File names look like `<name>` + date and time stamp of the release.
- Released and unreleased documents sit in the SAME bucket. There is no property or label that tells them apart.

**What they want:**
- Snapshot logic, data segregation and aggregation.
- Mapping of data to QMS user and role (who can see which documents).
- A scheduler that runs every 24 hours, finds new or updated documents, fetches them and puts them in the vector DB (knowledge base).
- Only RELEASED (verified) documents must be used. Unreleased documents must never reach the chat.

**Question from the QMS team:** the data is on Google and our app is on an Azure VM. How will it connect and fetch?
Options to explain: (a) mount the bucket on the VM, (b) a sync job that logs in to Google with a read-only service account.
Our advice from the earlier design: option (b). The sync job is the only part with Google credentials; the chat agent never touches the bucket.
A mount makes the bucket look like a local folder, so it is harder to control and audit.

**Open points to settle with them:**
- How do we know a document is released? Ask for one of: a separate folder or bucket for released files, a label/metadata on the file, or a list (index file) of released documents. File name alone is not safe.
- Which role or user may see which folder or document type (need the mapping table from them).
- What "snapshot" means: a copy of the released set at a point in time (so answers are repeatable and can be audited)?
- A data-safety review: outbound only from Azure to Google, key stored safely, no open ports, audit log of what was fetched.

**To do before next meeting:** make an architecture diagram (GCS bucket -> sync scheduler every 24 h -> released-only filter -> catalog in Postgres -> chunks with role metadata in OpenSearch -> chat agent with role filter). Main concern to show: data safety.

## QMS glossary and "why sync, not mount" (explained Dec 2026, for the manager meeting)
**Plain terms**
- **Bucket / object:** Google's word for a cloud folder and the files in it. Not a normal disk: every read is a request over the internet and needs a login.
- **Mount:** make a non-local storage look like a local folder (like a USB drive shown as `E:`). The bucket would appear at e.g. `/mnt/qms-bucket`. It looks local but every read is secretly a network call.
- **FUSE driver (`gcsfuse`):** FUSE = "Filesystem in USErspace", a Linux feature that lets a normal program pretend to be a disk. The driver translates "read this file" into Google web requests. Cost: extra software to secure, always running, holds the Google login in memory, in Docker often needs extra privileges.
- **md5:** a fingerprint of the file content. Same content = same code; one changed letter = a different code. Google stores it. We compare it with yesterday's to find changed files. Good for spotting changes, not used as a security lock.
- **generation number:** a number Google gives each version of a file; a replaced file gets a new, larger number. generation says "a new version exists", md5 says "content really changed". Store both for audit.
- **Service account:** a login for a program, not a person. Give it a read-only role (Storage Object Viewer) on that one bucket only. If leaked, someone can read but not change or delete.
- **Sync job + 24 h scheduler:** log in, list files, keep only RELEASED, compare md5/generation, download new or changed, chunk and embed into OpenSearch, write a log line per file. Runs a few minutes, then stops.
- **Chunk / embedding / vector DB:** document cut into small pieces; each piece turned into numbers that capture meaning; OpenSearch finds the closest pieces to a question. The chat reads this, never the bucket.
- **Inbound / outbound:** the direction a connection STARTS, not where data flows. Outbound = our VM dials out (to Google). Inbound = someone dials in to our VM.
- **NSG:** Azure firewall with separate inbound and outbound rule lists.

**Mount vs sync** (a mount can also be read-only; the real choice is a live mount vs a scheduled copy)
1. Released and unreleased files share one bucket. A mount exposes all of them to the app; sync copies only released ones, so unverified files never enter our system.
2. We need the data in the vector DB, not live reads; the copy-and-process job is needed anyway.
3. A mount ties chat uptime to Google. With sync, a failed run only means data is a day old.
4. The credential is used only a few minutes a day inside the job. If the chat app is hacked, the bucket is out of reach.
5. Sync gives an audit log (file, md5, generation, time) and repeatable answers (snapshot).
6. A mount needs a FUSE driver and often extra Docker privileges; sync is one script with outbound HTTPS.
**Where a mount is better:** simpler setup, always fresh, suits live access to huge files. If they want fresher data, run the same sync every 15 min.
**Inbound/outbound answer:** sync only makes outbound HTTPS (443) calls to Google; no inbound port is opened for Google. We can also limit outbound to Google storage and Azure OpenAI. IT must confirm the NSG allows it.
**To confirm with IT:** where the service account key lives (best: Workload Identity Federation, no key file; else Azure Key Vault with rotation); encryption at rest; backups.
**Manager Q&A:** Google reaching our VM? No, we only dial out. Service account leaks? Read-only, one bucket, rotate. Sync fails? Chat keeps the last good copy, alert, retry. Document withdrawn after release? The job must delete its old chunks; ask QMS how withdrawal is shown. Released-only? The file name has only date/time, so ask QMS for a released folder, a label, or a released list.
**Diagram file:** `qms_architecture.html` in the repo root (architecture, daily workflow, data safety layers).

## QMS developer task list (Dec 2026) - nothing built yet; order matters
**Goal:** get released QMS documents from the Google bucket onto the Azure VM, then into Postgres and OpenSearch, with role-based access.

**Step 1 - Access (people outside our team; blocks everything else)**
- QMS Google admin: create a service account, role Storage Object Viewer on that one bucket only; give us bucket name and folder layout.
- IT: key handling. Best = Workload Identity Federation (no key file). Else key in Azure Key Vault + rotation plan.
- IT: allow OUTBOUND HTTPS (443) from the VM to Google storage. Open no inbound port.
- QMS team: tell us how a file is marked released (released folder, label, or released list). File name alone is not enough.
- QMS team: role-to-folder / document-type mapping table.

**Step 2 - Prove the connection (developer, small)**
- Add `google-cloud-storage` to the backend image requirements.
- Write a tiny script that lists the bucket files. Done when it prints the names.

**Step 3 - Sync job (developer)**
- Runs every 24 h (scheduler / `invoke` task). Keep only released files.
- Compare md5 + generation with the last run; download only new or changed files to a folder on the VM.
- Safe download rules: allowed types only, size limit, zip checks (file count, depth, no zip-slip).
- New Postgres catalog table: file name, generation, md5, released flag, time, status. Log one line per file.
- On failure: keep last good data, raise an alert, retry next run.

**Step 4 - Postgres and embeddings (reuse the existing pipeline, change four things)**
- Read from the synced folder (today a hand-filled `DOCUMENT_INPUT_DIRECTORY`).
- Accept docx and pptx, not only pdf (scanner reads only `*.pdf` today).
- Add metadata to every chunk: product, model, plant, part_no, doc_type, source, allowed_roles.
- When a file is replaced, delete its old chunks (today old and new text can both be searchable).

**Step 5 - Role filter and privacy (developer)**
- Token + role check on the chat WebSocket (today it trusts `user_id` and `agent_type` from the browser).
- Every search filters by `allowed_roles`. Prefer a separate QMS index or a metadata filter.
- Audit table: who asked what, which documents were used.
- Close published ports for Postgres, Neo4j, OpenSearch, backend 5000 (needs approval; check who uses them first).

**Step 6 - Later**
- xlsx measurements into Postgres tables + fixed-SQL tool (needs sample files and a mapping per template).
- mp4 speech-to-text only if QMS says it matters.

**Unknowns to ask:** bucket size and VM disk space; first-load time; may QMS text go to Azure OpenAI; compliance standards; which agent serves QMS; how a withdrawn document is shown.
**Definition of done (for testing):** 20 real questions with known answers; an unreleased file never appears in any answer; a user without the role never sees a restricted document.

## QMS: how we connect to Google, and released vs unreleased (Dec 18 2026)
**Two phases (diagram `qms_simple_flow.html`):** Phase 1 = one-time full load (list, keep released, download all, tag roles, embed all, save OpenSearch + Postgres catalog with md5 + generation).
Phase 2 = every 24 h: list, compare with catalog; same md5/generation = skip; new or changed = download, tag, embed only these. Deleting chunks of withdrawn/replaced files is NOT in the diagram for now (user said leave it out); the older task list above still mentions it, decide later.

**Connection method:** Python library `google-cloud-storage` inside the sync job (`client.list_blobs`, `blob.download_to_filename`; blob has `.name`, `.md5_hash`, `.generation`, `.updated`, `.metadata`). Login = read-only service account (Storage Object Viewer).
Prove identity by Workload Identity Federation (best, no key file) or a JSON key in Azure Key Vault with rotation. IT allows outbound 443 only. Other tools considered: `gcloud storage rsync` / `gsutil rsync` and `rclone` (easy copy, but cannot apply our released rule or catalog), `gcsfuse` mount (not chosen), Google Storage Transfer Service (QMS pushes to Azure Blob; extra storage to secure). Library call names are from memory of the docs; developer should re-check.

**Released vs unreleased: the bucket has no marker today, file name only has a date/time stamp (not enough).** Options, best first:
A. QMS keeps a separate `released/` folder or bucket; service account is granted access to ONLY that part (Google enforces it).
B. QMS sets a label/custom metadata (for example `status=released`); our job reads `blob.metadata` (our code enforces it).
C. QMS gives a list/index of released files (can drift from the bucket).
Fail-safe: no clear released mark = unreleased; never copy first and filter later; log every skipped and copied file.
Question for QMS: can you put verified files in a separate `released` folder, or set a label when verified?

**If the separation job also falls to us (no marker from QMS): approval gate**
1. Job LISTS the bucket only, records each file in the Postgres catalog as `pending` (name, md5, generation, time). No download, no embedding.
2. A file becomes `released` by: (a) an approval page used by one or two named QMS approvers (records who and when), or (b) an uploaded released list (CSV/index), or (c) a status field inside the document (only if QMS confirms it is always present; do not rely on it alone).
3. Only `released` files are downloaded, tagged with roles, embedded and saved.
4. Default is unreleased. A changed file goes back to `pending` until approved again (manager decision, may feel slow).
5. Developer work: `status` + approver columns in the catalog; approver role in login; approval page or list import; sync job downloads only `released`; audit rows.
Role segregation is separate: `allowed_roles` on each chunk from the QMS role mapping.
