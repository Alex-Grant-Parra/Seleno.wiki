# Getting Started

This page covers a clean local development setup.

## Requirements

- Python 3.11 or newer
- pip
- Git

## Setup

1. Create a virtual environment.

Linux/macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

2. Install dependencies.

```bash
pip install -r utility/requirements.txt
```

3. Create instance/.env.

Minimum values:

```env
FLASK_SECRET_KEY=change-me
ENCRYPTION_KEY=change-me
MAIL_USERNAME=you@example.com
MAIL_PASSWORD=change-me
```

4. Run the server.

```bash
python Server.py
```

## First Run Expectations

- Database tables are created or verified.
- Blueprints in controllers/ are auto-registered.
- WebSocket servers start on ports 4000 and 8000.
- templates/routes.txt is regenerated.

## Troubleshooting

- If startup fails on imports, reinstall dependencies from requirements.
- If .env values are missing, some auth/email/security features may not work.
- If a port is in use, stop conflicting services or change port settings.
