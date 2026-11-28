<!-- PORTFOLIO_STATE:START company=Wicked Sick hash=795900a0 last_sync=2026-11-28T20:53Z -->
## Portfolio context (auto-generated — do not edit between the markers)

Repo company: **Wicked Sick**. Full inventory at `wicked-repo-inventory/PORTFOLIO_STATE.md` (canonical in Notion → Engineering Inventory).

**Secrets:** API credentials live in 1Password (Wicked Sick account), never in committed files. Map env vars to `op://vault/item/field` references in a committed `.env.op` (paths only, no secret values) and run via `op run --env-file=.env.op -- <cmd>` so secrets exist only for that process. Don't hardcode keys or commit real values.

Portfolio lists are omitted because this repo is public. See the inventory for related repos.
<!-- PORTFOLIO_STATE:END -->


# Repository Guidelines

## Project Structure

A Python tool to crawl a Google Shared Drive, output a folder tree with sizes, file counts, and export a CSV and tree view.

- Key files: `shared_drive_analysis.py`.

## Development and Validation

Use Python (see requirements and CI for the supported version). Run commands from the repository root unless the component documentation says otherwise. Configure local dependencies and test services before application tests.

- `python3 -m venv .venv` — create an isolated environment.
- `.venv/bin/python -m pip install -r requirements.txt` — install Python dependencies.

## Cloud agent environment

Cursor Cloud Agents install with `bash .cursor/install.sh`, configured in `.cursor/environment.json`. The script is idempotent and non-interactive. It warns and continues when `SERVICE_ACCOUNT_FILE` (path to a Google service account JSON file) is unset or the file is missing. Never commit that JSON or `.env`. There is no automated test or lint suite. The entry scripts import `python-dotenv`, which is not in `requirements.txt`.

## Coding and Testing

Match the indentation and naming of neighboring files; avoid unrelated reformatting. Use the checks documented in the README and component directories; do not claim an automated suite exists without verifying it. Keep changes focused and follow existing test filenames. Add regression coverage for behavior changes, using isolated fixtures instead of live customer data. For documentation-only edits, verify commands, local links, and `git diff --check`.

## Working Agreement

Read `CONTRIBUTING.md` and `SECURITY.md` before contributing. Honor directory-specific agent instructions. Preserve existing local changes and use a separate branch or worktree when other work is in progress. Keep credentials, private datasets, and generated artifacts out of commits. Deployment, publishing, and live service changes require authorization for that environment.

Use concise commit subjects consistent with recent history (for example, `docs: clarify setup`). Pull requests should explain the change, link relevant issues, and record validation results and any skipped checks. Include screenshots when user-visible behavior changes.

## Licensing

MIT licensed; see [LICENSE](LICENSE). Preserve third-party notices.
