# PriceProofSA
A runnable portfolio implementation for documenting South African retail pricing discrepancies. ASP.NET Core 8, EF Core SQLite, vanilla JavaScript, Tesseract OCR and generated PDF reports.

## Run with Docker
Install Docker Desktop or Docker Engine with Compose. Copy `.env.example` to `.env`, set a unique admin password (at least 12 characters), then run `docker compose up --build`. Open http://localhost:8080. Register a consumer account, sign in, upload a PNG/JPEG receipt or shelf image and enter the advertised and charged prices. OCR extracts text; the discrepancy is calculated from the manually verified values. Download the evidence and PDF from the case list. Admin login is `admin@priceproof.local` with the configured password. The password is only used at initial admin creation.

## Run locally
Install .NET 8 SDK and Tesseract with English language data on PATH. Run `dotnet run --project src/PriceProofSA --urls http://localhost:8080`. Optional environment variable `AdminPassword` seeds an administrator. Run `dotnet test tests/PriceProofSA.Tests` for unit tests. Data persists in `data/` relative to the working directory. OCR failures do not prevent manual case submission.

## Design
Cookie authentication, hashed passwords, antiforgery header, owner-scoped evidence, role-based admin reporting, SHA-256 evidence fingerprint, request logging, fixed-window IP rate limiting, `/health` liveness and `/ready` database readiness. SQLite schema is created on first run. PDF uses a minimal built-in ASCII renderer. No external OCR credentials needed.

## Verification checklist
Register, log in, upload a real image with advertised 10 and charged 15, verify difference 5, OCR output and PDF. Sign in as another user and verify the original evidence URL returns 404. Verify admin endpoints return 403 for consumers. Restart and verify persistence. Check `/health` and `/ready`.

## Limitations / deployment
This source was generated in an environment without the .NET SDK or Docker; build and tests have not been executed. This is a portfolio implementation, not a production-certified service. Before public deployment add HTTPS, durable data-protection keys, migrations, email verification, login-specific throttling, image decoding and resource isolation, transactional evidence storage, retention/deletion policies, backups, pagination for admin reporting, and integration tests. OCR is not automatic price matching; users confirm the prices. PDF supports ASCII only and long lines may overflow. Reports are not legal findings. Do not upload sensitive real receipts to a public demo. Audit records currently cover case creation only.
