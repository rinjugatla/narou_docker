# Commands (Windows host; Git Bash or PowerShell)
- Build + start: `docker compose up -d --build`
- Start / stop: `docker compose up -d` / `docker compose down`
- Logs: `docker compose logs -f narou`; startup crash traces also in `novel_data/trace_dump.txt`.
- Shell in container: `docker exec -it narou bash`
- Web UI: http://localhost:8200/
- Force patch refetch: `docker compose build --no-cache` (git clone/fetch layer is cached otherwise, so updated upstream branches are NOT picked up).
- PowerShell 5.1: no `&&`; use `;` / `if ($?) {}`.
