# Repository Guidelines

## Project Structure & Module Organization

This repository is a curated documentation project rather than an executable application.

Use `uv` for all future Python environment and command work in this project, including ad hoc scripts and dependency installs. Prefer `uv run --no-project` for standalone scripts and `uv venv` when an isolated environment is needed. Do not use bare `python`, `pip`, or `py` commands unless the user explicitly asks for one.

This project is managed through GitHub CLI (`gh`) at `guihuashaoxiang/FreeLLM-API-KeyHub`. Use `gh` for repository, issue, pull request, and release work when authentication is available. The installed executable is at `C:\Users\guihua\AppData\Local\Microsoft\WinGet\Packages\GitHub.cli_Microsoft.Winget.Source_8wekyb3d8bbwe\bin\gh.exe`; it may not be on `PATH`, so invoke it by that absolute path when `gh` is not found.

- `README.md` is the primary, ranked guide to free LLM API resources and coding plans.
- `大模型服务商汇总.md` is the broader provider inventory and should remain consistent with the README where entries overlap.
- `第三方中转站汇总.md` is the standalone full inventory for third-party self-built, aggregation, and relay API providers, similar to `大模型服务商汇总.md`. All new third-party relay entries belong there first, including unverified candidates.
- `第三方中转白嫖.md` is a curated information collection of free third-party relay providers (informational only, not a recommendation list; only `README.md` is the primary verified guide). Promote entries from the full inventory only after screening; keep rejected/not-yet-collected items and reasons at the end, and always preserve strong risk and privacy/data-protection warnings. Do not add third-party relays to README rankings or create provider-specific Markdown files.
- `README.assets/` contains images referenced by the documentation. Use relative paths such as `README.assets/example.jpg`.
- `logs/`, `提示词/`, `_检索缓存/`, and `*.ps1` are ignored local working materials; do not add them to commits.

Place user-facing updates in the existing document instead of creating provider-specific files unless the content has a distinct long-term purpose.

## Git Transport

This project disables SSH authentication for Git operations. Use the GitHub CLI (`gh`) HTTPS credential channel with an HTTPS `origin`:

- `origin` must be `https://github.com/guihuashaoxiang/FreeLLM-API-KeyHub.git`.
- Run `gh auth setup-git` so `credential.https://github.com` uses the gh helper.
- Direct GitHub access is unavailable; set `http.proxy` and `https.proxy` to `socks5h://127.0.0.1:29999` in the local Git config.
- Push with `git push origin main` and fetch with `git fetch origin`. Do not try SSH first, wait for SSH failures, or build temporary token URLs.
- Never print or commit `gh auth token` values. If the connection resets, retry on the same gh/HTTPS/29999 channel.

## Browser Verification

Use only the ChatGPT Codex internal browser (`iab`) for web verification. Keep tabs hidden, do not operate the user's physical browser windows or user-owned tabs, and do not fall back to Edge, Chrome, or any native GUI browser if the internal browser is blocked. Record the internal-browser limitation in the verification note instead. Always capture the source URL and exact verification date.

## Build, Test, and Development Commands

There is no build step or automated test suite. Review changes from the repository root:

```powershell
git diff --check
git diff -- README.md 大模型服务商汇总.md
rg -n '^#{1,4} ' README.md 大模型服务商汇总.md
git status --short
```

These commands detect whitespace errors, show the exact documentation changes, check heading structure, and catch unintended files. Preview modified Markdown in a renderer before submitting, and manually open every new or changed link.

## Coding Style & Naming Conventions

Write UTF-8 Markdown and follow the language and terminology already used in the surrounding section. Keep headings descriptive, numbered provider entries consistent, and table columns aligned with the existing provider template. Use one blank line around headings and tables, avoid trailing whitespace, and prefer concise factual statements over promotional language. Preserve official capitalization for product and model names, for example `SiliconFlow`, `DeepSeek-V4`, and `Coding Plan`.

Name new assets descriptively with lowercase words and hyphens, such as `README.assets/provider-console.jpg`.

## Testing and Content Verification

Treat factual review as testing. Verify quotas, expiration dates, eligibility, pricing, and supported models against an official provider page. Record exact dates when information is time-sensitive. Cross-check overlapping providers in both Markdown files and ensure ranking or summary sections still agree with detailed entries. Never commit API keys, account identifiers, cached research, or private referral data. Public invitation links submitted with a valid issue/PR or owned by the maintainer are governed by the section below.

## Invitation and Referral Links

Treat invitation links by source, not with a blanket ban:

- New issue/PR submissions: after verifying that the resource is not already listed and the submission is valid, keep the contributor's invitation code or referral link in the entry as a thank-you. Do not reject or strip a link merely because it carries an invite, referral, or channel parameter.
- Maintainer-owned invitation links: must be preserved. Do not remove, replace, or normalize them during cleanup, rebuild, or bulk import.
- Bulk capture from third-party listings: clean invitation codes, referral paths, promotion tags, and query strings; keep only scheme, host, and path for those rows.
- Keep secrets out: API keys, account identifiers, cached research, and private account data are never committed.

When this policy changes, re-check existing issue replies and adoption decisions. Replace any earlier reply that declined to keep a contributor link because the repository "avoids referral parameters".

## Commit & Pull Request Guidelines

Recent history favors Conventional Commit-style subjects, usually `docs:` or scoped forms such as `docs(readme):`; use `chore:` for repository maintenance. Keep the subject imperative and identify the affected provider or section.

Pull requests should summarize changed claims, link the verification sources, state the verification date, and identify affected documents. Link related issues. Include screenshots only when changing rendered layout or assets, and keep unrelated provider updates in separate commits.
