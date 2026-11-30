---
name: lgpd-github-guard
description: >-
  Mandatory pre-commit security, LGPD privacy, and corporate isolation gate.
  Always use before git init, git add, git commit, git push, gh repo create, or deployment.
  Do NOT use for CSS/UI styling tasks.
triggers: [git, commit, push, github, repo, deploy, lgpd, publish, save]
---

# LGPD & Corporate Clean-Room Gate (`lgpd-github-guard`)

Mandatory pre-publication security, privacy (LGPD — Lei nº 13.709/2018), and corporate isolation gate. Execute every check below **before** running `git init`, `git add`, `git commit`, `git push`, `gh repo create`, or any external cloud deployment.

## 1. Git Identity Isolation Gate (Mandatory)
1. Inspect repository-local Git identity:
   ```bash
   git config --local user.name
   git config --local user.email
   ```
2. **Hard Block**: Abort immediately if `user.email` or `user.name` is unset locally or contains any corporate domain or identifier (`vibra`, `vibraenergia`, `brdistribuidora`, `petrobras`, corporate employee keys such as `xt9f`).
3. **Required Personal Identity**: Enforce the user's personal GitHub identity and GitHub privacy noreply address (`<ID>+<GITHUB_USER>@users.noreply.github.com` or `<GITHUB_USER>@users.noreply.github.com`) strictly via `git config --local`.

## 2. Case-Insensitive Source & Metadata Scan
Run a case-insensitive search (`rg -i` / `grep -Rni` or Python scanner) across **all trackable files** (including `.py`, `.js`, `.ts`, `.html`, `.css`, `.md`, `.toml`, `.json`, `.bat`, `.sh`, `Dockerfile`, SVGs, `<title>`, `<meta>`, and file/folder names) and **block** if any match is found for:
- **Corporate Brands, Units & Internal Acronyms**: `vibra`, `lubrax`, `smart center`, `smartcenter`, `dataflix`, `cpcvm`, `caape`, `caacu`, `calim`, `canop`, `caamar`, `cacaj`, `cacub`, `caratu`, `casan`, `@vibraenergia`, `brdistribuidora`.
- **Corporate Cloud & Infrastructure IDs**: GCP project IDs (`vibra-dtan-*`), internal URLs/portals, internal SAP customer/plant codes, employee keys (`XT9F`), or Windows OneDrive corporate paths.
- **Secrets & Tokens**: `AIza`, `sk-`, `ghp_`, `github_pat_`, `glpat-`, `xoxb-`, `Bearer `, private keys (`BEGIN PRIVATE KEY`, `BEGIN RSA PRIVATE KEY`).
- **LGPD Personal & Third-Party Data**: Real CPFs, real customer/partner CNPJs, personal names/emails/phones of third parties, contract numbers, or internal operational coordinates.

## 3. Raw Data & Sensitive File Blocker (`.gitignore` Enforcement)
1. Never stage, commit, or upload raw databases, spreadsheets, or credential files:
   - `.env*`, `*.csv`, `*.xlsx`, `*.xls`, `*.xlsb`, `*.parquet`, `*.db`, `*.sqlite*`, `*.pem`, `*.key`, `credentials*.json`, `*secret*`, `*token*`, `*.bak`, `*.log`.
2. Verify `git status --ignored` and `git ls-files` to guarantee zero binary dumps or spreadsheets are tracked.
3. **Portfolio / Standalone Execution**: Whenever an application needs data to run on GitHub or cloud demos, ship **100% synthetic/mock data (`mock_data`)** generated programmatically with fictitious names, synthetic IDs, and neutral terminology.

## 4. Git History Clean-Room Verification
- If a `.git` folder already exists, inspect full commit history before pushing:
  ```bash
  git log --all --full-history --format="%h | %ae | %an | %s"
  ```
- Also scan historical diffs (`git log -S "<term>" -p`) if prior commits exist. If **any** past commit used a corporate email or touched corporate/LGPD data, **stop**, alert the user, and propose re-initializing a clean zero-history repository (`rm -rf .git && git init`) upon user confirmation.

## Safety
- Never execute `git push --force` (or `--force-with-lease`) without explicit user approval.
- Never echo or expose sensitive values, tokens, CPFs/CNPJs, or corporate secrets in external logs or commit messages; report **only the file path and line number** so local sanitization can be performed safely.
