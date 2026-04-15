# PR Auto-Reviewer

A Claude Code Routine that leaves a first-pass review on every new PR opened in a target repo.

## What this does

Triggered by the `pull_request.opened` GitHub webhook. Claude reads the PR diff, posts inline
comments through `gh pr review`, and applies one of two labels so humans know where to look first.

## Setup

1. Clone this repo (this is the *config* repo — it doesn't need to be the same repo you're reviewing).
2. At [claude.ai/code/routines](https://claude.ai/code/routines), create a new routine:
   - **Trigger:** GitHub event → `pull_request.opened`
   - **Source repos:** the repos you want reviewed (you can list more than one)
   - **Prompt:** paste [`ROUTINE.md`](./ROUTINE.md)
3. Ensure the Claude GitHub app has write access to the reviewed repos (labels + review comments).
4. Save.

> Webhook + API triggers can only be configured through the web UI, not the CLI.

## Folder structure

- `ROUTINE.md` — the review prompt
- `inputs/rules.md` — the house rules Claude checks against
- `inputs/ignore.md` — paths + patterns to skip
- `.claude/CLAUDE.md` — tone rules

## Kill date: **2026-05-15**
