# Task completion
No tests/linters. Verify by:
1. `docker compose build` (use `--no-cache` if patch branches changed) — merge conflicts or gem build failures surface here.
2. `docker compose up -d`, then open http://localhost:8200/ and check `docker compose logs narou`.
3. If patches/versions changed, confirm README patch list matches Dockerfile (`mem:conventions`).
