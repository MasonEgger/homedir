# Lessons Learned

## Recent
<!-- 10 most recent lessons, newest first -->

- `claude.yml` used to build `~/.claude/settings.json` from the repo copy plus a machine-local allowlist, so every key Claude Code writes itself (`agentPushNotifEnabled`, `modelSettings`, `feedbackDrafts`) was deleted on apply. The merge now starts from the live file; to retire a key, delete it from the repo copy AND list it in `claude_settings_removed_keys`. The `settings.json.*~` backups in `~/.claude/` show what past applies removed (2026-12-03)
- A Homebrew cask task with `state: latest` tries to install over an App Store copy of the same app (and needs sudo for pkg-based casks, which fails with no TTY). Check `/Applications/<App>.app/Contents/_MASReceipt` and skip the cask when it exists (2026-09-28)
- On macOS a plain `ssh-add` ignores the Keychain and prompts for a passphrase even when one is stored; pass `--apple-use-keychain` (no file argument loads the default keys). For a throwaway test agent use `ssh-agent -s` with its default socket: `-a` under the long session scratchpad path exceeds the 104-byte Unix socket limit (2026-09-28)
- This repo's `.claude/settings.json` is both the ansible baseline and the live project settings when Claude runs from `~/homedir`, so a `model` key there overrides `/model` on restart in this repo even though claude.yml preserves `model` as machine-local on deploy (2026-09-28)
- A rule file meant to be cold-start-applicable (an always-on generation-shaping tier, not a reference) cannot point at a scanner in place of stating its content; the scanner only runs after text already exists. When a short banned-vocabulary list must ship inline in such a rule AND stay enforced by `prose-scrub.py`, quote the list in the rule and add the rule file's path to the scanner's vocabulary allowlist, the same pattern already used for the voice-profile files and `ai-tells.md` (2026-09-15)
- `scripts/prose-scrub.py`'s dash and curly-quote codepoint rules have no escape mechanism, not even inside backticks or fenced code blocks (`applies_in_code_fences=True`). A rule's own documentation cannot show the banned glyph as a literal example; name the character by word only ("em-dash", not the glyph itself) (2026-09-15)
- Provisioning order: create the user account + SSH as early as dependencies allow, and run flaky network installs (tailscale `curl|sh`, obsidian) AFTER, so their failure can't leave a box with no login. `curl|sh` daemons are order-independent from user creation; put them last (2026-08-30)
- `systemctl --user` / `loginctl enable-linger` only work cleanly when run AS the logged-in user; automating them for a not-yet-logged-in account via become is fragile (needs linger-first + XDG_RUNTIME_DIR everywhere). For per-user interactive services (obsidian headless), make it a self-service post-login step, not part of root provisioning (2026-08-30)
- Never disable `PasswordAuthentication` without asserting the account has >=1 authorized_key; best-effort key sources (root copy, sshid.io) can both miss and lock you out. Gate the hardening on a `grep -c '^ssh-' authorized_keys` count (2026-08-30)
- Obsidian's GitHub `releases/latest` is often mobile-only (APK, no AppImage); the reliable desktop version pointer is `desktop-releases.json`'s `latestVersion` (its `downloadUrl` is the .asar.gz, not the AppImage). And `ansible.builtin.git` defaults `recursive: yes` — cloning nvm pulls an SSH-only test submodule that fails on keyless boxes; set `recursive: false` (2026-08-30)
## Categories

### Vale / Prose Linting
- A rule file meant to be cold-start-applicable (an always-on generation-shaping tier, not a reference) cannot point at a scanner in place of stating its content; the scanner only runs after text already exists. When a short banned-vocabulary list must ship inline in such a rule AND stay enforced by `prose-scrub.py`, quote the list in the rule and add the rule file's path to the scanner's vocabulary allowlist, the same pattern already used for the voice-profile files and `ai-tells.md` (2026-09-15)
- `scripts/prose-scrub.py`'s dash and curly-quote codepoint rules have no escape mechanism, not even inside backticks or fenced code blocks (`applies_in_code_fences=True`). A rule's own documentation cannot show the banned glyph as a literal example; name the character by word only ("em-dash", not the glyph itself) (2026-09-15)
- Vale `existence` rules: `raw:` is a single concatenated regex; for multiple distinct patterns use `tokens:` instead. Multi-item `raw:` lists silently fail to load (no parse error, just no fires) (2026-06-16)
- For Unicode character regex in Vale (em-dashes, smart quotes), use explicit Go code points like `\x{2014}` and `[\x{2018}\x{2019}...]` instead of literal characters. Literal curly quotes are editor-rendering-ambiguous (U+2018 vs U+201B look identical) (2026-06-16)
- When adding a Vale rule family to MasonBase, also add `tests/fixtures/<family>-{bad,good}.md` plus matching assertions in `tests/run.sh`. The fixture system IS the eval harness; bare smoke-testing misses too-tight regexes that catch the obvious cases but miss realistic-bad ones (2026-06-16)
- For LLM-derived banned-phrase Vale rules, prefer `level: warning` over `level: error` until the rule has been run against a corpus of Mason's own writing. Errors block CI; false positives on publishing-tone rules are common (e.g. "in this section, we configure X" is honest signposting, not a tell) (2026-06-16)

### Tooling
- `claude.yml` used to build `~/.claude/settings.json` from the repo copy plus a machine-local allowlist, so every key Claude Code writes itself (`agentPushNotifEnabled`, `modelSettings`, `feedbackDrafts`) was deleted on apply. The merge now starts from the live file; to retire a key, delete it from the repo copy AND list it in `claude_settings_removed_keys`. The `settings.json.*~` backups in `~/.claude/` show what past applies removed (2026-12-03)
- A Homebrew cask task with `state: latest` tries to install over an App Store copy of the same app (and needs sudo for pkg-based casks, which fails with no TTY). Check `/Applications/<App>.app/Contents/_MASReceipt` and skip the cask when it exists (2026-09-28)
- On macOS a plain `ssh-add` ignores the Keychain and prompts for a passphrase even when one is stored; pass `--apple-use-keychain` (no file argument loads the default keys). For a throwaway test agent use `ssh-agent -s` with its default socket: `-a` under the long session scratchpad path exceeds the 104-byte Unix socket limit (2026-09-28)
- `ansible-playbook --syntax-check` does not parse files pulled in via include_tasks, so YAML errors there slip through; ansible-lint on the task file catches them. A Jinja expression containing `': '` (colon-space) must be quoted or folded (`>-`) or the plain scalar breaks (2026-08-23)
- `nvm which --lts` is invalid in nvm 0.40.x; the installed-LTS check is `nvm which "lts/*"`. And the Claude Code installer symlinks `~/.local/bin/claude`, not `~/.claude/local/bin/claude`; guard on the former (2026-08-23)
- Test Ansible provisioning on a throwaway droplet immediately, not after `--check`: `doctl compute droplet create NAME --image ubuntu-24-04-x64 --size s-2vcpu-2gb --region nyc3 --ssh-keys ID --wait`, then clone the branch there and run. Snap `doctl` cannot read `~/.ssh`, so copy the pubkey to `~/key.pub` for `ssh-key import` (2026-08-23)
- `ansible-lint name[template]` only allows Jinja at the END of a task name. Write `Create user {{ x }}`, not `Create {{ x }} user`. To lint only your new findings, stash, lint the baseline, pop, and compare (2026-08-22)
- `claude plugin list` reports each plugin as `❯ name@marketplace` then `Version: X`. Snapshot it into a `{name@marketplace: version}` map before running updates to report OLD -> NEW. Versions can be `unknown` or a git short-SHA, so compare as strings (2026-06-29)
- For Electron-based desktop apps on a headless server, try `--ozone-platform=headless --disable-gpu --disable-software-rasterizer` before reaching for Xvfb (2026-05-10)
- Reading asar/binary strings (`strings file | grep`) is a useful pattern for reverse-engineering JSON config keys in Electron apps (2026-05-10)
- nvm install: prefer `git clone https://github.com/nvm-sh/nvm.git ~/.nvm` over `curl … | bash` — the classifier blocks the latter (2026-05-10)
- Auto-mode classifier blocks `curl … | bash` for installer scripts. Use `git clone` from the upstream repo instead — same result, no piped script execution (2026-05-10)

### Workflow / Sync
- Provisioning order: create the user account + SSH as early as dependencies allow, and run flaky network installs (tailscale `curl|sh`, obsidian) AFTER, so their failure can't leave a box with no login. `curl|sh` daemons are order-independent from user creation; put them last (2026-08-30)
- Ansible `creates:` skips the command but `changed_when: true` still reports changed. Drop the override and let `creates` decide, or print a marker to stdout and key `changed_when` on it (2026-08-23)
- Guarding a one-shot task on `register.changed` of an earlier task breaks when a run dies in between (the next run sees `changed: false` forever). Use a marker file in the target home instead (2026-08-23)
- Tasks inside an `include_tasks` file reached only via `tags: [never, X]` includes need their own `tags: X` (or `apply: tags`) to run under `--tags X`; to share one file between two entry points, tag every task with both, e.g. `[mmegger, new-user]` (2026-08-22)
- When initializing sync between an authoritative source and a fresh/empty target, always start in `pull-only` mode to prevent the empty side from overwriting the source (2026-05-10)
- For interactive sub-steps in setup flows, use `! <command>` to hand control to the user instead of trying to automate around them (2026-05-10)
- Two-pass Ansible flow for interactive tools: pass 1 = install + services, user does interactive setup, pass 2 = finish wiring with `-e` vars (2026-05-10)
- For dotfiles in `~/Code/MasonEgger/homedir/`: edit `.claude/` and `.homedir/` sources, not the synced live copies at `~/.claude/`/`~/.homedir/`. Let `ansible --tags claude,homedir` propagate (2026-05-24)

### Documentation
- tmux *session* helpers (`ta`/`tn`/`td`/`tl`/`ts`) live in `.zshrc` and are documented in the README "Shell Configuration (`.zshrc`)" alias table, not the "Terminal Multiplexer Configuration (`.tmux.conf`)" section (in-session keybindings only) (2026-06-11)

### Git
- Never disable `PasswordAuthentication` without asserting the account has >=1 authorized_key; best-effort key sources (root copy, sshid.io) can both miss and lock you out. Gate the hardening on a `grep -c '^ssh-' authorized_keys` count (2026-08-30)
- Before rebasing a months-old branch, diff its *capabilities* against `main`, not its files. `git merge-tree $(git merge-base A B) A B` shows conflicts without touching the tree; if only a couple of features are new, re-implement on a fresh branch and close the old PR (2026-08-22)
- This repo's pre-commit hook refuses commits when no fresh AI session summary is present (even with `-S` and on `main`). Run `/bpe:session-summary` **before** `git commit`, not after the hook errors; never reach for `--no-verify` (2026-06-23)
- Ansible `git:` tasks cloning a private repo over `https://github.com/...` prompt for GitHub username/password (API password auth died in 2021, so it never succeeds). Use the SSH remote `git@github.com:owner/repo.git`. Caveat: SSH needs a registered key, so it fails on fresh `mmegger` users who have none (2026-06-29)

### Claude Code Behavior
- This repo's `.claude/settings.json` is both the ansible baseline and the live project settings when Claude runs from `~/homedir`, so a `model` key there overrides `/model` on restart in this repo even though claude.yml preserves `model` as machine-local on deploy (2026-09-28)
- Auto-mode classifier hard-blocks edits to `.claude/rules/*` and similar agent-config files as "self-modification" even on explicit user request. Surface via AskUserQuestion instead of silently retrying (2026-05-24)

### Plugin Development
- To list plugins a Claude Code marketplace repo exposes: `gh api repos/OWNER/REPO/contents/.claude-plugin/marketplace.json --jq '.content' | base64 -d`. Authoritative source — directory listings can mislead (2026-05-24)
- `claude plugin update <name>@<marketplace>` no-op output: `✔ <name> is already at the latest version (X.Y.Z).` Parse the version with `\(([^()]*\d[^()]*)\)` — tolerates semver and commit SHAs. Several official plugins omit the version, so handle the empty case (2026-05-31)

### Obsidian
- Obsidian's GitHub `releases/latest` is often mobile-only (APK, no AppImage); the reliable desktop version pointer is `desktop-releases.json`'s `latestVersion` (its `downloadUrl` is the .asar.gz, not the AppImage). And `ansible.builtin.git` defaults `recursive: yes` — cloning nvm pulls an SSH-only test submodule that fails on keyless boxes; set `recursive: false` (2026-08-30)
- The CLI toggle in Settings → General is just `"cli": true` at the top of `~/.config/obsidian/obsidian.json` (2026-05-10)
- Headless mode skips the "Trust author" prompt; plugins won't load until you call `app.plugins.setEnable(true)` once (2026-05-10)
- `obsidian create … template=…` uses core Templates plugin only. For Templater, use `templater.create_new_note_from_template(...)` via `obsidian eval` (2026-05-10)
- `obsidian-headless` (`ob` command) is sync/publish-only — for full vault interaction you need the desktop app running (use `--ozone-platform=headless`) (2026-05-10)

### Linux / systemd
- `systemctl --user` / `loginctl enable-linger` only work cleanly when run AS the logged-in user; automating them for a not-yet-logged-in account via become is fragile (needs linger-first + XDG_RUNTIME_DIR everywhere). For per-user interactive services (obsidian headless), make it a self-service post-login step, not part of root provisioning (2026-08-30)
- After `chage -d 0`, `su - USER -c` fails from scripts ("Authentication token manipulation error") because `/etc/pam.d/su` enforces password expiry. `runuser -l USER -s /bin/bash -c` has no PAM account stack and works; use it for all target-user shell tasks (2026-08-23)
- `su - USER -c CMD` with a zsh login shell is non-interactive and skips `.zshrc`, so `~/.local/bin` (uv, claude) is off PATH. Use `su - USER -s /bin/bash -c 'PATH=$HOME/.local/bin:$PATH CMD'`. And after `chage -d 0`, never verify with `su -`; it blocks on the password prompt. Use `runuser -u USER -- bash -lc` (2026-08-23)
- systemd `--user` services need `sudo loginctl enable-linger <user>` for 24/7 persistence across logout and reboot (2026-05-10)
- Verify server timezone (`timedatectl`) at start of time-sensitive setups; default cloud servers are usually UTC (2026-05-10)

### Debugging
- sshid.io serves an HTML SPA index to a default request (CloudFront); to fetch raw keys the request MUST send `Accept: text/plain` (curl works only by luck of its Accept). Ansible's `uri` module got HTML and matched zero `^ssh-` lines while still reporting ok. Assert on parsed result (key count), not task success, for content-negotiated endpoints (2026-08-30)
- Use `obsidian eval code="..."` for runtime introspection of the Obsidian app — `app.plugins.plugins`, `app.commands.commands`, `localStorage` (2026-05-10)
