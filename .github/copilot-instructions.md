# Copilot instructions for fmtto (Django)

Purpose: Give AI coding agents the minimum, concrete context to work productively in this repo.

## Architecture (big picture)
- Stack: Django 5.x app; Wagtail installed only for images/documents (no page routing), SQLite (dev/prod), Bootstrap 5 UI, optional Debug Toolbar, MkDocs docs served at `/docs/`.
- Apps: core domain is split by feature into Django apps under project root: `bunits`, `plines`, `stations`, `equipments`, `corders`, `porders`, `sparts`, `cpoints`, `defects`, `pdcas`, `dohs`, `skills`, `vitals`, `reports`, plus `home`, `accounts`, `customers`, `products`.
- Entrypoints: `manage.py`, `fmtto/urls.py` wires app URLs; `fmtto/settings.py` configures DB, cache, middleware; `serve.py` runs Waitress (IIS/HTTP Platform) and `web.config` shows Windows deployment shape.
- Data: default DB is `fmtto_db.sqlite3`; read-only mirror `db_fmtto_readonly.sqlite3`; external read-only `qcsystem_remote_db` points to `../fkms_1/db.sqlite3` for QC integration.
- Performance/TV dashboards: `vitals.middleware.PerformanceMonitoringMiddleware` logs page load time and TV activity for paths like `/plines/`, `/cpoints/`, `/equipments/`, `/defects/`. Models in `vitals/models.py` persist metrics and snapshots.

## Local dev workflows
- Environment: Python venv at `.venv`. Install deps: `pip install -r requirements.txt`.
- Run server (task provided): VS Code task "Run Django Development Server" invokes `.venv/Scripts/python.exe manage.py runserver`.
- Migrate and create data:
  - `python manage.py migrate`
  - create superuser: `python manage.py createsuperuser`
  - there are management commands for profiling/monitoring (see below) and some seeding commands referenced in `README.md`.
- Static/docs: MkDocs outputs into `static/site` per `mkdocs/mkdocs.yml`. Access docs at `/docs/` (served by `fmtto.urls` `custom_serve`).

## Testing, profiling, and monitoring
- Unit tests: standard Django tests across apps (`python manage.py test`). Some ad hoc scripts exist at repo root like `test_q_calendar.py` (run with Django configured).
- Dashboard profiling: `python manage.py profile_dashboards [--iterations N] [--clear-cache|--with-cache] [--line-id ID]` (from `plines/management/commands/profile_dashboards.py`).
- System monitoring: `python manage.py monitor_vitals [--once] [--interval 300] [--cleanup]` to record `vitals` metrics and snapshots.
- Troubleshooting: see `TROUBLESHOOTING_GUIDE.md` for cache config on Windows and performance playbooks. Key commands mentioned: `performance_monitor`, `optimize_dashboard`, `warm_cache` (the profiler includes cache warmers); verify cache dir `cache/` exists.

## Project-specific conventions
- Context scoping: `bunits.context_processors.project_context` reads current `BusinessUnit` → `ProductionArea` → `ProductionLine` from session (`session_business_unit`, etc.) and injects these into templates; views should respect these when filtering.
- Caching: project uses Django file-based cache at `BASE_DIR / 'cache'` configured in `settings.py`; code that needs short-lived caching should use `django.core.cache` and be mindful of the Windows file-based backend.
- Multi-DB: use `using('readonly')` for read-only queries when appropriate; default writes to `fmtto_db.sqlite3`.
- Timezone/i18n: `LANGUAGE_CODE = 'es-mx'`, `TIME_ZONE = 'America/Tijuana'`. UI strings and docs are Spanish-first.
- Wagtail usage: Images/Documents only. Admin mounted at `/wagtail_admin/`. No Wagtail page routing is enabled (see `fmtto/urls.py` – `wagtail_urls` and `wagtaildocs_urls` are commented). Don’t add Wagtail Page models; keep using Django apps/views/templates. Respect `WAGTAILDOCS_EXTENSIONS` and media/static paths for uploads.
- TV dashboards: pages intended for TVs should avoid heavy DB loads per refresh; leverage cache and keep queries minimal. The middleware treats requests to `/cpoints/`, `/plines/`, `/home/`, `/equipments/`, `/defects/` as TV traffic.

## Key paths and examples
- URL routing: `fmtto/urls.py` includes app URLs; example: Business Unit maintenance TV page at `bunits:maintenance_display` (`/bunits/<business_unit_id>/maintenance/`) rendered by `bunits/templates/bunits/maintenance_display.html`.
- Reports APIs: see `reports/README.md` for endpoints like `/reports/api/downtime/series/?...` and `/reports/downtime/` page; caching per endpoint is ~60s.
- Performance models: `vitals/models.py` houses `PerformanceMetric`, `SystemLoadSnapshot`, `TVActivityLog`, `UserReportedIssue`.
- Settings to know: `DEBUG_TOOLBAR_ENABLED` via `.env` toggles Debug Toolbar; cache configured under `CACHES`; `REPORTS_CACHE_SECONDS` controls reports cache TTL; `ALLOWED_HOSTS` includes `*` for dev.

## Integration & deployment notes
- Windows/IIS: `web.config` uses `httpPlatform` to run `manage.py runserver` (dev-like). For stable prod, prefer Waitress via `serve.py` with `HTTP_PLATFORM_PORT` env var.
- External QC DB path `BASE_DIR.parent / 'fkms_1'` must exist if features depending on it are used.
- Docs site: build with `mkdocs build --config-file mkdocs/mkdocs.yml`; then access `/docs/`.

## Do/Don't for AI agents
- Do: follow existing app boundaries and URL names; reuse context processors, caching helpers, and management command patterns in `plines`/`vitals`.
- Do: add endpoints under existing apps’ `urls.py` and place templates under `app/templates/app/...`.
- Do: prefer query optimization and short-lived cache for TV pages; keep DB writes out of GET views used by TVs.
- Don’t: change DB engine/paths, or cache backend, without updating `TROUBLESHOOTING_GUIDE.md` and deployment scripts.
- Don’t: introduce long blocking operations in request cycle; use management commands for heavy tasks.
