# Tech stack
- Base image `ruby:latest` (unpinned); locale ja_JP.UTF-8.
- Java: `openjdk-25-jre-headless` (replaced Oracle JDK) — needed by AozoraEpub3.
- AozoraEpub3 `1.1.1b30Q` zip → `/opt/AozoraEpub3`; kindlegen 2.9 linux → `/opt/kindlegen`, symlinked into AozoraEpub3 dir.
- Narou.rb built via `gem build narou.gemspec` from whiteleaf7/narou commit `NAROU_COMMIT_HASH`; extra gem `erubi 1.13` (Erubis→Erubi patch).
- narou's `preset/custom_chuki_tag.txt` is appended to AozoraEpub3 `chuki_tag.txt`.
- Docker Compose (file uses legacy `version: "3"`).
