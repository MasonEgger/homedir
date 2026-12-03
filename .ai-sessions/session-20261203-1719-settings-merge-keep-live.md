# Session Summary: Keep Claude Code's Own settings.json Keys Across Deploys

**Date**: 2026-12-03
**Duration**: ~20 minutes
**Conversation Turns**: 2
**Estimated Cost**: ~$2
**Model**: claude-opus-5-5

## Key Actions

- Compared the repo `.claude/settings.json` against live `~/.claude/settings.json`: `agentPushNotifEnabled`, `idleCompaction`, and `modelSettings` existed only live and would be deleted on the next `--tags claude` apply.
- Checked the Ansible `.bak` files in `~/.claude/`: `agentPushNotifEnabled` was deleted by every apply since 2026-09-20 and re-added by Claude Code; `feedbackDrafts: "off"` was deleted on 2026-09-20 and never came back.
- Added all four keys to the repo `.claude/settings.json`.
- Changed the merge in `ansible/tasks/claude.yml` to three layers: live keys (minus a `claude_settings_removed_keys` list), then the repo copy, then the machine-local keys from live. Unknown keys Claude Code adds now survive a deploy.
- Verified with `ansible-playbook ansible/setup.yml --tags claude --check --diff` plus a Python simulation of the merge: nothing removed or changed, only `feedbackDrafts` added.

## Prompt Inventory

| Prompt/Command | Action Taken | Outcome |
|---|---|---|
| Look at global settings.json; Claude Code adds keys we'd blow away | Diffed repo vs live, read backups | Found 3 live-only keys plus a lost `feedbackDrafts` |
| "Yes, add all the necessary things" | Pulled keys into repo, changed merge to keep unknown live keys, dry-run verified | Apply is now lossless; committed on `claude-settings-sync` |

## Efficiency Insights

**What went well:**
- The Ansible `backup: true` files gave a history of what each apply removed, which found the `feedbackDrafts` loss.
- Simulating the merge in Python gave a key-level answer; the `--diff` output is noisy because `to_nice_json` sorts keys.

**What could improve:**
- Nothing notable.

**Course corrections:**
- None.

## Process Improvements

- When a deploy rewrites a config file the app also writes, diff the `.bak` files before assuming the current live file shows everything that was lost.

## Observations

- Retiring a settings key now takes two edits: delete it from the repo copy and add it to `claude_settings_removed_keys`.

## Suggested Skills for Next Session

- None needed for follow-up; this was a self-contained Ansible change.
