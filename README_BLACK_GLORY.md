# BLACK GLORY — private-admin build

## Branding and community
- Product name: **BLACK GLORY**
- Owner label: **BLACK**
- Telegram group button: https://t.me/+yYxrNgH91So3Nzll
- The Telegram link is present in the User, Dashboard, Indexer, and Admin interfaces.

## Admin panel without a login page
The Admin UI no longer shows a password login form. Access is protected by a private URL key and a server-issued HttpOnly session cookie.

1. Generate a long random key (at least 32 random bytes).
2. Set `ADMIN_ACCESS_KEY` in Railway / VPS environment variables. Do not put the key in source code or share it publicly.
3. Open `https://YOUR-DOMAIN/admin-panel/YOUR_ADMIN_ACCESS_KEY`.
4. `/admin-panel` without the private key returns 404. Admin API routes still require the server-side admin session.
5. Use HTTPS in production.

Example key generation (run locally):
```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

## Run locally
```bash
pip install -r requirements.txt
# Set ADMIN_ACCESS_KEY before starting the server
python app.py
```

## Existing data and game integrations
- Existing application data files and engine modules are retained. Back up JSON files and runtime directories before deployment.
- Existing game account creation / game automation routines were not modified. In particular, this build does not claim to change the in-game nickname to `BLACK___###` or set an in-game bio: the source does not expose a verified, supported profile-bio update flow.
- The provided Telegram invite is added as a website/community link only; it is not written into game account profiles.

## Verification
- Python source compilation checked.
- Template edits checked by source inspection.
- External game services and a live hosted deployment were not tested.
