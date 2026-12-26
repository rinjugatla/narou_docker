# narou_docker core

Runs Narou.rb (whiteleaf7/narou, web novel → ebook converter) in Docker with community patches merged at build time. No app source code here; repo = build/infra only.

## Source map
- `Dockerfile`: builds narou from git (pinned commit + merged patch branches), installs AozoraEpub3 + kindlegen + OpenJDK.
- `init.sh`: ENTRYPOINT; first-run init of `/opt/narou` (narou init, device=kindle, server-bind=*, moves `.narousetting`, writes `already-server-boot: true` to skip interactive confirm).
- `docker-compose.yml`: service `narou`, ports 8200 (web UI) / 8201 (WebSocket), bind mount `./novel_data:/opt/narou`.
- `README.md` (Japanese): setup, migration, applied patch list.

## Invariants
- `novel_data/`, `AozoraEpub3*.zip`, `kindlegen_linux*.tar.gz` are gitignored; the two archives must be placed manually beside Dockerfile (names must match Dockerfile ENVs).
- `/opt/narou` is both the git clone dir at build time and the volume mount at runtime: the mount hides the clone; installed gem lives in `/usr/local/bundle/gems/narou-${NAROU_VERSION}`.
- `NAROU_VERSION` must match the version in narou.gemspec of the checked-out commit (gem filename).
- Migration: start container once before copying old data into `novel_data`, else `narou web` crashes with Errno::ENOTTY (confirm_of_first).
- Patch workflow and README sync: `mem:conventions`.

Other memories: `mem:tech_stack`, `mem:suggested_commands`, `mem:task_completion`.
