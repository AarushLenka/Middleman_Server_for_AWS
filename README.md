# Middleman Server for AWS

Lightweight Flask middleman server that receives AWS IoT (HTTP) messages and forwards them to a Supabase table via the Supabase REST API.

- Exposes a single HTTP endpoint that handles AWS confirmation requests and IoT POST payloads.
- Posts cleaned payloads to a Supabase REST endpoint (table: `Data`) using a Supabase API key.

---

## Features / Why this is useful

- Simple, minimal gateway for AWS IoT to persist messages in Supabase.
- Zero-dependency logic beyond Flask + requests — easy to deploy on Heroku, a VM, or container platforms.
- Minimal processing: it extracts a `message` wrapper when present and forwards JSON directly to Supabase with `Prefer: return=representation` enabled so Supabase returns inserted rows.

---

## Quick links

- Repository: https://github.com/AarushLenka/Middleman_Server_for_AWS
- Issues: https://github.com/AarushLenka/Middleman_Server_for_AWS/issues
- Contributing guidelines: docs/CONTRIBUTING.md
- License: LICENSE

---

## Requirements

- Python 3.8+ recommended
- pip
- A Supabase project with REST API enabled and a table named `Data` (or change `TABLE_NAME` in `app.py`)
- Environment variable: `SUPABASE_API_KEY` (service role or anon key depending on use)

Files reviewed in this repo:
- `app.py` — main Flask application
- `requirements.txt` — runtime dependencies (`flask`, `requests`, `gunicorn`)
- `Procfile` — for Heroku deployment (`web: gunicorn app:app`)

---

## Quickstart — Local (development)

1. Clone the repo
   ```bash
   git clone https://github.com/AarushLenka/Middleman_Server_for_AWS.git
   cd Middleman_Server_for_AWS
   ```

2. Create a virtual environment and install deps
   ```bash
   python -m venv .venv
   source .venv/bin/activate    # Windows: .venv\Scripts\activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

3. Configure environment variables
   - Set `SUPABASE_API_KEY` to your Supabase REST key.
   - Optionally set `PORT` (default 5000).

   Example (macOS / Linux):
   ```bash
   export SUPABASE_API_KEY="your_supabase_api_key_here"
   export PORT=5000
   ```

4. Run the app (development)
   ```bash
   python app.py
   ```
   Or run with gunicorn (production-like):
   ```bash
   gunicorn app:app
   ```

---

## Configuration

Open `app.py` to view or update:

- `SUPABASE_URL` — the Supabase project REST base URL (currently hard-coded).
- `TABLE_NAME` — default: `Data`. Change to match your Supabase table.
- `SUPABASE_API_KEY` — read from the environment.

Secure the `SUPABASE_API_KEY` and do not commit it to source control. Use platform secrets/config-vars in production.

---

## Example requests

- AWS confirmation (GET)
  - AWS uses a confirmation token as a GET parameter; the app simply returns 200.
  ```bash
  curl "https://<your-server>/?confirmationToken=abc123"
  ```

- IoT payload (POST)
  - The service expects JSON. If your incoming message is wrapped inside a `message` field, the app will extract it; otherwise it forwards the JSON payload as-is.
  ```bash
  curl -X POST "https://<your-server>/" \
    -H "Content-Type: application/json" \
    -d '{"message": {"device": "sensor-1", "temp": 22.5}}'
  ```

Expected behavior:
- The server logs the raw payload, extracts `message` (if present), and issues an HTTP POST to:
  ```
  https://<your-supabase-project>.supabase.co/rest/v1/Data
  ```
  with headers:
  - `apikey: <SUPABASE_API_KEY>`
  - `Authorization: Bearer <SUPABASE_API_KEY>`
  - `Content-Type: application/json`
  - `Prefer: return=representation`

The endpoint returns JSON with `status: ok` and the Supabase status code on success.

---

## Deploying

Heroku (quick)
- The repository includes a `Procfile` (`web: gunicorn app:app`) so it is Heroku-ready.
- On Heroku:
  1. Create an app
  2. Set config var `SUPABASE_API_KEY`
  3. Push this repository
  4. Ensure the app has access to the public internet to reach your Supabase instance

Container (example Dockerfile)
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PORT=5000
EXPOSE 5000
CMD ["gunicorn", "app:app", "--bind", "0.0.0.0:5000"]
```

---

## Logs & Debugging

- The app prints logs to stdout (simple print-based logging). For production, integrate structured logging.
- To see raw payloads, check server logs — the app prints incoming JSON which helps debugging AWS IoT payload formats.

---

## Security & Notes

- Protect `SUPABASE_API_KEY`. Use a service role key only if necessary and understand its privileges.
- The app does not currently authenticate or verify message provenance. If you're exposing this publicly, add:
  - Request signature verification or a shared secret header
  - HTTPS + strict TLS
  - Rate limiting / WAF as needed

---

## Contributing & Getting help

- Found a bug or want an enhancement? Open an issue: https://github.com/AarushLenka/Middleman_Server_for_AWS/issues
- Contribution guidelines: see docs/CONTRIBUTING.md
- For in-repo documentation, add content under `docs/` and link to it from here.

If you need help understanding how the code forwards messages or customizing it to other backends (e.g., PostgreSQL, S3, another REST API), open an issue or a discussion in the repository.

---

## Maintainers

- Maintainer: AarushLenka — https://github.com/AarushLenka

---

## License

See the LICENSE file in this repository.

---
