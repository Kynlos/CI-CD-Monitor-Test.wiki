# Notification Service

*Last updated: 2025-11-15 21:24:12*

# send-notifications.py

*Auto-generated from `.github/scripts/send-notifications.py`*

# 📬 `send-notifications.py` – Notification Service

> **TL;DR** – A lightweight Python helper that reads CI artifacts and posts a nicely‑formatted update to Discord, Slack, or Pushbullet.  
> It automatically handles Discord’s 2000‑character limit, builds Slack blocks, and sends a Pushbullet link with a quick quality summary.

---

## 1. Overview

The script is designed to run as part of a GitHub Actions workflow.  
It:

1. **Collects** data from artifacts produced by the CI run (changed files, breaking changes, changelog snippets, wiki updates, and optional code‑analysis results).
2. **Formats** that data into a human‑readable message.
3. **Posts** the message to one or more of the following services:
   * **Discord** – via a webhook URL.
   * **Slack** – via a webhook URL.
   * **Pushbullet** – via an access token.

The script is intentionally minimal – it only depends on the standard library and `requests`.  
All configuration is done via environment variables:

| Variable | Purpose | Example |
|----------|---------|---------|
| `DISCORD_WEBHOOK_URL` | Discord webhook URL | `https://discord.com/api/webhooks/...` |
| `SLACK_WEBHOOK_URL` | Slack webhook URL | `https://hooks.slack.com/services/...` |
| `PUSHBULLET` | Pushbullet access token | `o.xxxxxxxxxxxxxxxxxxxxx` |
| `GITHUB_REPOSITORY` | `owner/repo` | `octocat/Hello-World` |
| `GITHUB_SHA` | Commit SHA | `a1b2c3d` |
| `GITHUB_ACTOR` | User who triggered the run | `octocat` |
| `GITHUB_RUN_ID` | GitHub Actions run ID | `1234567890` |
| `COMMIT_MESSAGE` | Commit message (auto‑filled by the script) | `feat: add new API endpoint` |

> **Tip** – The script automatically fetches the latest commit message via `git log -1 --pretty=%B` if `COMMIT_MESSAGE` is not set.

---

## 2. Exports

| Export | Type | Description |
|--------|------|-------------|
| `NotificationService` | Class | Main helper that builds and sends notifications. |
| `load_workflow_data()` | Function | Reads artifacts from the workflow run and returns a dictionary of data. |
| `main()` | Function | Entry‑point that orchestrates data loading and notification sending. |

> **Note** – The script is intended to be executed directly (`python send-notifications.py`) or imported into another Python module.

---

## 3. Usage Examples

### 3.1. Running the script in a workflow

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

      # Build artifacts (changed_files.txt, etc.) – omitted for brevity

      - name: Send notifications
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
          PUSHBULLET: ${{ secrets.PUSHBULLET_TOKEN }}
          GITHUB_REPOSITORY: ${{ github.repository }}
          GITHUB_SHA: ${{ github.sha }}
          GITHUB_ACTOR: ${{ github.actor }}
          GITHUB_RUN_ID: ${{ github.run_id }}
        run: |
          python .github/scripts/send-notifications.py
```

### 3.2. Using the class programmatically

```python
from send_notifications import NotificationService, load_workflow_data

# Load data from artifacts
data = load_workflow_data()

# Create a service instance
service = NotificationService()

# Send to Discord only
service.send_discord(
    changed_files=data['changed_files'],
    breaking_changes=data['breaking_changes'],
    changelog_entries=data['changelog_entries'],
    wiki_pages=data['wiki_pages'],
    analysis_summary=data.get('analysis_summary')
)
```

---

## 4. API Reference

### 4.1. `NotificationService`

| Method | Parameters | Return Value | Description |
|--------|------------|--------------|-------------|
| `__init__(self)` | – | `None` | Initializes the instance by reading environment variables and preparing commit metadata. |
| `_clean_commit_message(self, message: str) -> str` | `message` – raw commit message | `str` – cleaned message | Removes Amp‑specific lines (`Amp-Thread-ID:` and `Co‑authored‑by: Amp`). |
| `truncate(self, text: str, limit: int) -> str` | `text` – string to truncate, `limit` – max length | `str` – truncated string (adds `…` if needed) | Utility for Discord embed fields. |
| `send_discord(self, changed_files: List[str], breaking_changes: List[Dict], changelog_entries: List[Dict], wiki_pages: List[str], analysis_summary: Optional[Dict] = None) -> bool` | <ul><li>`changed_files` – list of file paths</li><li>`breaking_changes` – list of dicts (`symbol`, `message`)</li><li>`changelog_entries` – list of dicts (`file`, `content`)</li><li>`wiki_pages` – list of wiki page names</li><li>`analysis_summary` – optional dict with quality metrics</li></ul> | `bool` – `True` if the webhook responded with 204, otherwise `False` | Builds a Discord embed with a dynamic title, emoji, and fields for breaking changes, changed files, wiki pages, changelog preview, and links. Sends the embed via the webhook. |
| `send_slack(self, changed_files: List[str], breaking_changes: List[Dict], changelog_entries: List[Dict], wiki_pages: List[str], analysis_summary: Optional[Dict] = None) -> bool` | Same as `send_discord` | `bool` – `True` if the webhook responded with 200, otherwise `False` | Builds Slack blocks (header, sections, actions) and posts them via the webhook. |
| `send_pushbullet(self, changed_files: List[str], breaking_changes: List[Dict], changelog_entries: List[Dict], wiki_pages: List[str], analysis_summary: Optional[Dict] = None) -> bool` | Same as `send_discord` | `bool` – `True` if the API responded with 200/201, otherwise `False` | Sends a Pushbullet link push with a body that includes repo, actor, commit, breaking change count, file list, wiki count, and optional quality metrics. |

> **Return values** – All `send_*` methods return a boolean indicating success. They also print a status message to stdout.

---

### 4.2. `load_workflow_data()`

| Returns | Description |
|---------|-------------|
| `dict` | Keys:<br>`changed_files` – `List[str]` of file paths.<br>`breaking_changes` – `List[Dict]` (symbol, message).<br>`changelog_entries` – `List[Dict]` (file, content).<br>`wiki_pages` – `List[str]` of page names.<br>`analysis_summary` – `Optional[Dict]` with quality metrics (see below). |

**How it works**

1. **Changed files** – Reads `changed_files.txt` (one file per line).  
2. **Breaking changes** – If `breaking_changes.txt` exists, it sets a generic breaking‑change flag.  
3. **Wiki updates** – Parses `wiki_summary.md` for the “Updates Made” section and extracts page names.  
4. **Detailed breaking changes** – If `doc_output.md` contains a `⚠️ BREAKING CHANGES` section, it parses each bullet into a `symbol`/`message` pair.  
5. **Code analysis** – If `analysis_results.json` exists, it aggregates quality scores, security vulnerabilities, and performance issues into a summary dict:

```json
{
  "files_analyzed": 42,
  "avg_quality_score": 87.3,
  "total_vulnerabilities": 3,
  "total_performance_issues": 5,
  "details": [ ... ]   // raw analysis data
}
```

---

### 4.3. `main()`

| Returns | Description |
|---------|-------------|
| `None` | Orchestrates the workflow: prints status, loads data, creates a `NotificationService`, prints a quick analysis summary, and sends notifications to any configured platform. |

> **Typical usage** – Run the script directly (`python