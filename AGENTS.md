# Base44 Setup Notes

## Project Type
Single-file static HTML game ("Neon Void Shooter"). No backend, no build step, no package manager, no external dependencies.

## Running
- Served via `nginx:alpine` in `docker-compose.base44.yml`, bind-mounting `index.html` to port 3000.
- No dev server / live reload — edits to `index.html` require a `reload_preview` to be visible.
- No secrets or external credentials required.

## Verification
- `curl http://localhost:3000/` should return the HTML page containing `<title>Neon Void Shooter</title>`.
