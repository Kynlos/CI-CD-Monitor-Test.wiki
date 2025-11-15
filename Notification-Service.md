# Notification Service

*Last updated: 2025-11-15 21:20:16*

# send-notifications.py

*Auto-generated from `.github/scripts/send-notifications.py`*

# `send-notifications.py`

> **Notification Service** – a lightweight CI/CD helper that posts build‑run summaries to Discord, Slack, and Pushbullet.  
> It parses workflow artifacts, extracts changed files, breaking changes, wiki updates, and optional code‑analysis results, then formats and sends a concise notification to the configured channels.

> **Why use it?**  
> • Keeps your team instantly aware of what changed in a PR or workflow run.  
> • Handles Discord’s 2000‑character limit, Slack’s block size limits, and Pushbullet’s payload size.  
> • Adds a quick “Quality” badge from static analysis (if available).  
> • Works out‑of‑the‑box with GitHub Actions – just drop the script into `.github/scripts/`.

---

## Exports

| Export | Type | Description |
|--------|------|-------------|
| `NotificationService` | Class | Main helper that builds and sends notifications. |
| `load_workflow_data()` | Function | Reads artifacts produced by the CI job and returns a structured dictionary. |
| `main()` | Function | CLI entry point – loads data, prints a summary, and triggers notifications. |

> **Note**: The script is intended to be executed directly (`python send-notifications.py`) or invoked from a GitHub Action step. No explicit `__all__` is defined, so all top‑level names are exported.

---

## Usage Examples

### 1. Running the script from a GitHub Action

```yaml
# .github/workflows/notify.yml
name: Notify

on:
  push:
    branches: [ main ]

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run notification script
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
          PUSHBULLET: ${{ secrets.PUSHBULLET_TOKEN }}
        run: |
          python .github/scripts/send-notifications.py
```

### 2. Using the class in your own Python code

```python
from pathlib import Path
from send_notifications import NotificationService, load_workflow_data

# Load data from artifacts
data = load_workflow_data()

# Create a service instance (environment variables are read automatically)
service = NotificationService()

# Send a Discord notification
service.send_discord(
    changed_files=data['changed_files'],
    breaking_changes=data['breaking_changes'],
    changelog_entries=data['changelog_entries'],
    wiki_pages=data['wiki_pages']
)
```

### 3. Inspecting the analysis summary

```python
summary = data.get('analysis_summary')
if summary:
    print(f"Quality: {summary['avg_quality_score']}/100")
    print(f"Security issues: {summary['total_vulnerabilities']}")
    print(f"Performance issues: {summary['total_performance_issues']}")
```

---

## API Reference

### `NotificationService`

| Method | Parameters | Description | Return Value |
|--------|------------|-------------|--------------|
| `__init__(self)` | – | Reads GitHub environment variables (`GITHUB_REPOSITORY`, `GITHUB_SHA`, `COMMIT_MESSAGE`, `GITHUB_ACTOR`, `GITHUB_RUN_ID`) and stores them for later use. | – |
| `truncate(self, text: str, limit: int) -> str` | `text`: string to truncate.<br>`limit`: maximum allowed length. | Returns `text` if its length ≤ `limit`; otherwise returns the first `limit-3` characters followed by `...`. | `str` |
| `send_discord(self, changed_files: List[str], breaking_changes: List[Dict], changelog_entries: List[Dict], wiki_pages: List[str]) -> bool` | **changed_files** – list of file paths that changed.<br>**breaking_changes** – list of dicts `{symbol, message}`.<br>**changelog_entries** – list of dicts `{file, content}`.<br>**wiki_pages** – list of wiki page names. | Builds a Discord embed with a title, fields for breaking changes, changed files, wiki pages, changelog preview, and action links. Sends the embed to the webhook URL defined by `DISCORD_WEBHOOK_URL`. Handles Discord’s 2000‑character limit and embed field limits. | `True` if the request succeeded (HTTP 204), otherwise `False`. |
| `send_slack(self, changed_files: List[str], breaking_changes: List[Dict], changelog_entries: List[Dict], wiki_pages: List[str]) -> bool` | Same parameters as `send_discord`. | Builds a Slack message using blocks (header, sections, actions). Sends the payload to the webhook URL defined by `SLACK_WEBHOOK_URL`. | `True` if the request succeeded (HTTP 200), otherwise `False`. |
| `send_pushbullet(self, changed_files: List[str], breaking_changes: List[Dict], changelog_entries: List[Dict], wiki_pages: List[str]) -> bool` | Same parameters as `send_discord`. | Builds a Pushbullet link push with a title, body, and URL. Includes an optional “analysis summary” if `analysis_summary` is present in the global `data` dictionary. Sends the push to the token defined by `PUSHBULLET`. | `True` if the request succeeded (HTTP 200/201), otherwise `False`. |

> **Common Parameter Notes**  
> * `changed_files` – only the first 10 (Discord) / 5 (Slack) are shown; the rest are summarized with “+N more”.  
> * `breaking_changes` – only the first 5 are listed; the rest are summarized.  
> * `wiki_pages` – only the first 8 (Discord) / 5 (Slack) are shown.  
> * `changelog_entries` – only the first 3 entries are previewed, each truncated to 200 characters.

---

### `load_workflow_data() -> Dict`

| Key | Type | Description |
|-----|------|-------------|
| `changed_files` | `List[str]` | Paths read from `changed_files.txt`. |
| `breaking_changes` | `List[Dict]` | Either a placeholder (`{'symbol': 'API', 'message': 'Breaking changes detected'}`) or parsed from `doc_output.md`. |
| `changelog_entries` | `List[Dict]` | Currently empty – placeholder for future use. |
| `wiki_pages` | `List[str]` | Extracted from `wiki_summary.md` (lines starting with `### `). |
| `analysis_summary` | `Optional[Dict]` | Summary of static analysis if `analysis_results.json` exists. Includes `files_analyzed`, `avg_quality_score`, `total_vulnerabilities`, `total_performance_issues`, and raw `details`. |

> **Return Value** – A dictionary containing the keys above. All lists default to empty; `analysis_summary` defaults to `None`.

---

### `main() -> None`

* Reads the latest commit message via `git log -1 --pretty=%B` and stores it in `COMMIT_MESSAGE`.  
* Calls `load_workflow_data()` to gather artifacts.  
* Instantiates `NotificationService`.  
* Prints a quick console summary (changed files, breaking changes, wiki pages, and optional analysis).  
* Sends notifications to Discord, Slack, and/or Pushbullet if the corresponding environment variables are set.  
* Prints a final status table.

> **Usage** – Run the script directly: `python .github/scripts/send-notifications.py`.  
> **Side Effects** – Prints to stdout and performs HTTP POST requests to the configured webhooks.

---

## Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `DISCORD_WEBHOOK_URL` | Discord webhook endpoint. | `https://discord.com/api/webhooks/...` |
| `SLACK_WEBHOOK_URL` | Slack incoming webhook URL. | `https://hooks.slack.com/services/...` |
| `PUSHBULLET` | Pushbullet access token. | `o.xxxxxxxxxxxxxxxxxxxxx` |
| `GITHUB_REPOSITORY` | Repository name (`owner/repo`). | `octocat/Hello-World` |
| `GITHUB_SHA` | Commit SHA. | `a1b2c3d4e5f6g7h8i9j0` |
| `COMMIT_MESSAGE` | Commit message (set automatically by the script). | `Add new feature X`