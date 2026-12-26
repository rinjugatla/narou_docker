# Conventions
- Commit messages: Japanese, prefixed `feat:` / `fix:` / `update:` / `docs:`.
- Docs (README) in Japanese.
- Adding/removing a narou patch = edit Dockerfile clone RUN step: `git remote add <owner>` + `git fetch <owner>` + `git merge --no-ff <owner>/<branch>`; keep merge order (later patches may depend on earlier ones, e.g. etg-lt/patch-3 after patch-2). Then update README "適用するパッチ" list (PR link + branch name) to match.
- Changing base narou commit: update `NAROU_COMMIT_HASH` (and `NAROU_VERSION` if gemspec version changes) and the commit/date mentioned in README.
- Remote `rinjugatla` is the user's own narou fork.
