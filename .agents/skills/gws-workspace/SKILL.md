---
name: gws-workspace
description: Use the Google Workspace CLI for Drive, Gmail, Calendar, Docs, Sheets, Slides, or Tasks. The person signs in on their own machine. Never store a login, token, or account name in the project.
---

# Google Workspace

Use this when the task needs that person's Google Drive, Gmail, Calendar, Docs, Sheets, Slides, or Tasks.

Install the current `gws` command-line tool. The person signs in on their own machine with `gws auth login`. Do not copy a credentials file into the project. Do not write an account address, a machine path, or a token into this skill or the repo.

Run `gws <service> --help` before guessing flags. Commands return JSON. If sign-in fails, ask the person to sign in again. Do not send mail, delete files, or change a calendar unless the task asked for that action. Do not read a mailbox or drive the task did not name. Do not print tokens.
