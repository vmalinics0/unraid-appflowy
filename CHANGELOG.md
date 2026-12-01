# Changelog

01/12/2026
- removed pre-filled JWT secret, GoTrue admin email/password, Postgres password and MinIO secret from all templates, fields now empty and required
- Database URLs use a YOUR_POSTGRES_PASSWORD placeholder instead of a real default password
- nginx configs block /gotrue/admin from outside the Docker network
- README security notice with rotation steps for existing installs
- added SECURITY.md pointing to GitHub private vulnerability reporting
- AppFlowy-Worker template sets APPFLOWY_ENVIRONMENT=production to match upstream compose
