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
