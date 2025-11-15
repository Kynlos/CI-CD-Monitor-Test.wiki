# Notification Service

*Last updated: 2025-11-15 18:49:11*

# send-notifications.py

*Auto-generated from `.github/scripts/send-notifications.py`*

Notification Service API Documentation
=====================================

### Overview

This module provides a notification service that sends updates to Discord and Slack. It handles character limits and formats messages beautifully. The service is designed to be used in a GitHub Actions workflow to notify teams about changes to documentation.

### Exports

The following functions and classes are exported by this module:

* `NotificationService`: A class that provides methods for sending notifications to Discord and Slack.
* `load_workflow_data`: A function that loads data from workflow artifacts.
* `main`: The main entry point of the module.

### Usage Examples

#### Creating a Notification Service

```python
service = NotificationService()
```

#### Sending a Discord Notification

```python
changed_files = ['file1.txt', 'file2.txt']
breaking_changes = [{'symbol': 'API', 'message': 'Breaking change'}]
changelog_entries = []
wiki_pages = []

success = service.send_discord(changed_files, breaking_changes, changelog_entries, wiki_pages)
```

#### Sending a Slack Notification

```python
changed_files = ['file1.txt', 'file2.txt']
breaking_changes = [{'symbol': 'API', 'message': 'Breaking change'}]
changelog_entries = []
wiki_pages = []

success = service.send_slack(changed_files, breaking_changes, changelog_entries, wiki_pages)
```

#### Loading Workflow Data

```python
data = load_workflow_data()
print(data['changed_files'])
print(data['breaking_changes'])
print(data['wiki_pages'])
```

### Parameters

#### `NotificationService` Class

* `__init__`: Initializes the notification service.
	+ `self.repo`: The GitHub repository name.
	+ `self.commit_sha`: The commit SHA.
	+ `self.commit_message`: The commit message.
	+ `self.actor`: The GitHub actor.
	+ `self.run_url`: The URL of the workflow run.

#### `send_discord` Method

* `changed_files`: A list of changed files.
* `breaking_changes`: A list of breaking changes.
* `changelog_entries`: A list of changelog entries.
* `wiki_pages`: A list of wiki pages.

#### `send_slack` Method

* `changed_files`: A list of changed files.
* `breaking_changes`: A list of breaking changes.
* `changelog_entries`: A list of changelog entries.
* `wiki_pages`: A list of wiki pages.

#### `load_workflow_data` Function

* No parameters.

#### `main` Function

* No parameters.

### Return Values

#### `send_discord` Method

* `bool`: Whether the notification was sent successfully.

#### `send_slack` Method

* `bool`: Whether the notification was sent successfully.

#### `load_workflow_data` Function

* `dict`: A dictionary containing the loaded data.

#### `main` Function

* No return value.

### Environment Variables

The following environment variables are used by this module:

* `DISCORD_WEBHOOK_URL`: The URL of the Discord webhook.
* `SLACK_WEBHOOK_URL`: The URL of the Slack webhook.
* `GITHUB_REPOSITORY`: The GitHub repository name.
* `GITHUB_SHA`: The commit SHA.
* `GITHUB_ACTOR`: The GitHub actor.
* `GITHUB_RUN_ID`: The ID of the workflow run.
* `COMMIT_MESSAGE`: The commit message.

---

# pr-bump-notify.py

*Auto-generated from `.github/scripts/pr-bump-notify.py`*

PR Bump Notification API
========================
## Overview
The PR Bump Notification module is designed to detect when a pull request (PR) is bumped by a user, typically by leaving a comment containing specific keywords. When a bump is detected, the module sends notifications to Discord and/or Slack using webhooks.

## Exports
The following functions are exported by this module:

* `is_bump_comment(comment: str) -> bool`: Checks if a comment contains bump keywords.
* `truncate(text: str, limit: int) -> str`: Truncates a text to fit within a specified limit.
* `send_discord_notification(comment: str, user: str) -> bool`: Sends a PR bump notification to Discord.
* `send_slack_notification(comment: str, user: str) -> bool`: Sends a PR bump notification to Slack.

## Usage Examples
### Checking for Bump Comments
```python
comment = "Please review this PR"
if is_bump_comment(comment):
    print("Bump comment detected")
```

### Truncating Text
```python
text = "This is a very long text that needs to be truncated"
truncated_text = truncate(text, 20)
print(truncated_text)  # Output: "This is a very..."
```

### Sending Discord Notifications
```python
comment = "Please review this PR"
user = "johnDoe"
if send_discord_notification(comment, user):
    print("Discord notification sent successfully")
```

### Sending Slack Notifications
```python
comment = "Please review this PR"
user = "johnDoe"
if send_slack_notification(comment, user):
    print("Slack notification sent successfully")
```

## Parameters
### `is_bump_comment`
* `comment`: The comment to check for bump keywords (string)

### `truncate`
* `text`: The text to truncate (string)
* `limit`: The maximum length of the truncated text (integer)

### `send_discord_notification`
* `comment`: The comment that triggered the notification (string)
* `user`: The user who made the comment (string)

### `send_slack_notification`
* `comment`: The comment that triggered the notification (string)
* `user`: The user who made the comment (string)

## Return Values
### `is_bump_comment`
* `bool`: True if the comment contains bump keywords, False otherwise

### `truncate`
* `str`: The truncated text

### `send_discord_notification`
* `bool`: True if the notification was sent successfully, False otherwise

### `send_slack_notification`
* `bool`: True if the notification was sent successfully, False otherwise

## Environment Variables
The following environment variables are required for this module to function:

* `DISCORD_WEBHOOK_URL`: The URL of the Discord webhook
* `SLACK_WEBHOOK_URL`: The URL of the Slack webhook
* `COMMENT_BODY`: The body of the comment that triggered the notification
* `COMMENT_USER`: The user who made the comment
* `PR_NUMBER`: The number of the pull request
* `PR_TITLE`: The title of the pull request
* `PR_URL`: The URL of the pull request
* `REPO_NAME`: The name of the repository