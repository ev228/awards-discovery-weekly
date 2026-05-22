# Routine fix — push to `main`, not to ephemeral branches

## Symptom

For the first month of operation the cron fired daily at 23:00 GMT+1 as
expected, but the corpus on `origin/HEAD` stayed at its 21-Apr scaffold
(32 records) while four weeks of harvest sat isolated on 30 short-lived
branches named `claude/eager-darwin-<id>`. Every session deduplicated only
against the original 32-record baseline, so:

- daily runs never saw each other's records,
- Sunday consolidations dropped false positives that the next Monday
  silently re-added,
- the downstream proposal-drafting agent was reading a corpus four weeks
  out of date.

A one-shot reconciliation commit on `main` united the 30 branches and
brought the canonical corpus to 634 unique awards. **This fix only holds
if the trigger configuration is changed so future runs land on `main`
directly.**

## Root cause

The trigger that launches each daily session injects an "Important
Instructions" block at the top of the system prompt:

> 1. **DEVELOP** all your changes on the designated branch above
> 2. **PUSH** to the specified branch when your changes are complete
> 5. **NEVER** push to a different branch without explicit permission

The branch designated for each session is freshly generated
(`claude/eager-darwin-<random>`), so the agent obediently pushed there
instead of to `main`. The routine prompt's own instruction
("escritura directa a main") was outranked by the system block.

## Fix — apply to the trigger configuration on claude.ai/code

In the project's Triggers panel, edit the recurring daily trigger
("awards-discovery-daily, Runs daily at 11:00 p.m. GMT+1") and change the
branch policy as follows.

1. **Set the working branch to `main`** (not a fresh `claude/...` branch).
   Most trigger UIs expose this as a single field — "Branch" or "Target
   branch". If yours generates the branch name dynamically, replace the
   template with the literal string `main`.

2. **Enable "Allow pushes to default branch"** (or the equivalent option
   named "Allow unrestricted branch pushes" / "Push to base branch").
   Without this, the orchestrator silently rewrites the target to a
   `claude/...` branch.

3. **Prepend the session prompt with the explicit reconciliation lines**
   below. They turn each session into a true continuation rather than a
   branch-from-scaffold:

   ```text
   Before doing anything, run:
     git fetch origin main
     git checkout main
     git pull --ff-only origin main
   At the end of the session, push back with:
     git push origin main
   Do NOT create or push to any claude/... branch. If push to main is
   rejected, stop and report the rejection; do not work around it by
   creating a new branch.
   ```

4. **Once steps 1-3 are in place**, the 30 stale `claude/eager-darwin-*`
   branches can be safely deleted from the remote. Until you delete them,
   they are harmless but cluttered. Keep them at least 7 days as backup
   in case the consolidation in commit `eaf2858` missed something.

## Verifying the fix

The morning after the next scheduled run, `git log --oneline origin/main`
should show the daily-discovery commit on top of `eaf2858`, **not** a new
`claude/eager-darwin-<id>` branch. `git branch -r` should not list a new
`claude/eager-darwin-*` ref. If a new one appears, step 1 or 2 above is
still misconfigured.

## What this document is not

This is not a CI hook or an automated check — it is a one-page operator
runbook. The change has to be made by hand in the trigger settings; no
code in this repository can enforce it from the inside.
