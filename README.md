# DWSHA GLORY

Black and electric-blue themed web control panel and bot project.

## Run locally
```bash
pip install -r requirements.txt
python app.py
```

## Railway deployment
- Deploy this repository from GitHub.
- The included `Procfile` starts the app with `python app.py`.
- Railway supplies `PORT`; the app reads it automatically.
- Set `OWNER_PASSWORD` and `ADMIN_PASSWORD` as Railway environment variables before exposing the service. Use strong, unique values.

## Data preservation
The web application persists runtime JSON files and the `teams/` directory beside the application. The guest generator also supports a configurable data directory. Preserve and restore all existing JSON files, token/account files, and the `teams/` directory when migrating or redeploying. This source ZIP did not contain runtime user/team databases, so no runtime records were modified or removed.

For new deployments, use `DWSHA_DATA_DIR` for the guest-generator data directory. A legacy data-directory environment variable is still accepted as a backwards-compatible fallback.

## Branding
The interface uses the DWSHA GLORY name, a black/electric-blue palette, and the royal lion emblem in `assets/logo.png`.
