# Troubleshooting

## Start with `doctor`

```bash
lothal-ledger doctor
```

`doctor` checks this machine and the repository you run it in, and changes nothing. Its first line is the overall state:

- `Doctor: ok`: nothing needs you. A `tip:` line under it is something worth knowing that needs nothing either.
- `Doctor: warning`: something records less than it could (an agent's version unverified, a git hook slot held by another hook, the store nearly full or recording stopped at its cap); each such check is listed under the first line. The ledger keeps working.
- `Doctor: error`: something is broken, for example the local store cannot be opened. Fix it before relying on what is recorded.

`lothal-ledger doctor --json` gives each check with its `status` and details, for a bug report or a script.

## The round trip

A plain `doctor` is about setup: it reads none of the agents' own records the ledger keeps, and prints `Round trip: not run (doctor --verify checks the stored records against their sources)`. `lothal-ledger doctor --verify` reads them back and compares each with the agent's file or database, at the place it came from. It checks the most recent 256 records (at most 16 MiB); `lothal-ledger doctor --all` checks every one, and `lothal-ledger doctor --session <session>` lists each record of one session (both imply `--verify`). Its `Round trip:` line is followed by one line per agent file, counting its records:

- `identical`: the record is the agent's, byte for byte.
- `identical apart from declared omissions`: the same, except where the ledger declared it left something out (opaque thinking, content an ignore rule excluded, an item over the item cap). With `--session`, each omission is listed with its place and, for an excluded one, its rule. Nothing to do.
- `source changed` or `missing`: the agent rewrote or deleted its own file after the ledger read it. The ledger keeps what it read, and the check stays `ok`. Nothing to do.
- `records of an earlier generation not yet re-read`: the agent rewrote its file (omp does on a resume) and the ledger is still reading the new one. Each such record reads `identical` or `source changed` once the file is read to its end. Nothing to do.
- `stored bytes corrupt`: this machine's copy no longer hashes to the bytes the ledger stored (a disk fault or a hand edit), not the agent's source. The check is `error`.

Without `--verify`, `doctor` detects neither damaged stored bytes nor a new field an agent's update added: run `lothal-ledger doctor --verify` for a bug report about what was recorded.

Two things are not right and worth a report ([Feedback](feedback.md)), with `doctor --verify`'s output:

- `a new high-entropy field` in a round trip warning: an agent's update added a field no reader of the ledger classifies yet. The ledger keeps only its presence and size.
- `transcript records neither stored nor skipped with a reason` under `transcripts`: the ledger read records it neither kept nor left out for a named reason, a gap it should not have.

## Coverage

`doctor --verify` also checks the other direction: what the agents' transcripts hold that the ledger did not record. A plain `doctor` prints `Coverage: not run (…)`. The check covers the sessions the store saw and the transcripts on disk of Claude Code, Codex, omp, pi, Droid and Copilot CLI (its `checks …` line says so); another agent's transcript that no hook, `import` or `backfill` named is not checked, and its `not swept` line names those agents. It reads the most recent 200,000 indexed records, frames at most 64 MiB of the agents' files and lists at most 50,000 files per agent within 30 seconds; `doctor --all` reads everything. Its lines:

- `holes`: lines of an agent's file before the point the ledger read to that it never recorded, by reason. `skipped:structural`, `skipped:opted_out`, `skipped:capture_off`, `skipped:copied_history`: left out on purpose (a line the reader skips by rule, an incognito session or a repository that was off, a fork's copied history). `blank`, `oversized`, `parse_error`: lines that are no record the reader can keep. `not_yet_read`: a record the ledger reads on a later pass. `before_enable`: written before you enabled the repository. `skipped:admission_denied`: no capture decision admitted it when read. Nothing to do for any of them, except that `before_enable` and `admission_denied` lines can be recorded with the `backfill` line it prints.
- `without a copy`: records the ledger indexed but holds no copy of. `content:none`: the repository's content mode is `none`, or the content was withheld when it was captured; `retention`: its content expired; `stored_elsewhere`: another copy holds the same bytes; `budget_stop`: recording was stopped; `deleted`. A backfill does not add these.
- `never picked up`: sessions the store saw that no transcript reader reads. `placeholder`: only another session named it; `no_transcript_reader`: an agent the ledger reads through hooks alone.
- `never seen`: transcripts on disk, inside an enabled repository, that the ledger never read and whose session it does not hold. It reads only the start of each file, to find the directory the session worked in, and prints its path, size and time, never what it holds. `excluded`: an ignore rule covers it; `incognito`; `capture_off`: capture was off when its hook ran; `before_enable`: last written before you enabled the repository; `before_store`: last written before this store was created, when an older store was set aside; `read_elsewhere`: a copy of a session the ledger reads from another file; `parent_read`: a subagent whose parent session the ledger holds. Files outside an enabled repository are counted, not listed. `a backfill records a transcript never seen: …` is the command that records one; it is printed for `before_enable`, `before_store`, `parent_read` and unexplained files.
- `not framed`: parts of a file it did not read. `source_changed` or `source_missing`: the agent rewrote or deleted its file. `not_framed`: past the bound; run `doctor --all`.
- `a backfill records N of them: lothal-ledger backfill <path> --agent <slug>`: the command that records those holes. It is printed only where it would work.

A count under `unexplained` is a miss nothing the ledger holds explains: the check is a `warning`. Run the backfill it prints, and report what is left ([Feedback](feedback.md)) with `doctor --verify --json`'s `checks.coverage`, which holds counts, offsets, record types and stream names, never what an agent wrote.

## Common problems

**`lothal-ledger: command not found` after installing.** Open a new shell, or run `source "$HOME/.config/lothal-ledger/env.sh"`.

**Nothing is recorded in a repository.** Run `lothal-ledger enable` in it; nothing is recorded until you do. `lothal-ledger status` then says `This repository (…): local` (or its other mode) instead of `not captured`.

**Nothing is recorded from Codex.** Trust the hooks in Codex (see [Enable and modes](enable-and-modes.md#enable)); `doctor`'s `Codex` line names what is missing.

### An agent is newer than the ledger was tested with

The sessions of most agents report the agent's version, and the ledger knows, for each agent, the newest version it has a recorded session from. When this store's recent sessions of an agent report a newer version, `doctor` prints a tip under its first line:

```text
  tip: Claude Code 2.2.0 is newer than this ledger was tested with; recording looks complete
```

A tip is not a warning: `Doctor: ok` stays `ok`, and most agent updates change nothing the ledger reads. The section `Agent versions in this store's sessions` at the end of `doctor`'s output lists each agent with its version beside the newest tested. An agent whose sessions report no version (omp and pi) is listed as `version not reported`, and a version the ledger cannot order against the newest tested (a dated Cursor CLI build beside a numbered release) as `not comparable`; neither gives a tip. A version older than the oldest supported is the one `enable` refuses (`unsupported_version`).

### An agent's hooks are switched off

An agent's own settings can turn its hooks off, and with them everything the ledger records from it. `doctor` reads these settings on every run and, for each one that is off, prints `agents.<slug>: hooks_off` under its first line and `hooks off:` under the agent's line, naming the setting, the file that holds it, its default, and that nothing is recorded for that agent until it is changed back. `enable` warns with the same sentence. Neither ever changes the setting: you may have turned it off on purpose. A setting in a file an administrator owns (a managed or system file) is named as one; ask whoever manages the machine.

Where an agent reads the setting in several files, the one with the highest precedence that sets it decides, as the agent itself reads it:

| Agent | Setting | Off at | Files, highest precedence first |
|---|---|---|---|
| Claude Code | `disableAllHooks` | `true` | managed `managed-settings.json`; `.claude/settings.local.json`; `.claude/settings.json`; `~/.claude/settings.json` |
| Claude Code | `allowManagedHooksOnly` | `true` | managed `managed-settings.json` |
| Codex | `features.hooks`; its old name `features.codex_hooks` only where no file sets `features.hooks` | `false` | `.codex/config.toml`; `~/.codex/config.toml` |
| Gemini CLI | `hooksConfig.enabled` | `false` | system `settings.json`; `.gemini/settings.json`; `~/.gemini/settings.json`; system `system-defaults.json` |
| Droid | `hooksDisabled` (inside `hooks` of a settings file, at the top of a `hooks.json`) | `true` | `.factory/settings.local.json`, `hooks.json`, `settings.json`; then the same in `~/.factory/` |
| Antigravity | `enabled` of the `lothal-ledger` hook entry | `false` | `.agents/hooks.json` and `~/.gemini/config/hooks.json`, each on its own |
| Copilot CLI | `disableAllHooks` | `true` | `.github/copilot/settings.local.json`; `.github/copilot/settings.json`; and, for its own hooks, `.github/hooks/lothal-ledger.json` |

Claude Code's managed `managed-settings.d/` files, MDM profiles and server-managed settings, and Droid's organization settings, are not read. For omp, pi, OpenCode, Amp, Cursor and Windsurf no such setting is known.

**An agent shows `not_found` or is not listed by `enable`.** Its program was not on your `PATH` when you ran `enable`. Install it, then run `lothal-ledger enable --agent <slug>` again (`claude-code`, `codex`, `omp`). The repository keeps its mode and its ignore rules.

**The agent cannot use the ledger's tools.** `doctor`'s `MCP` rows show `absent` or `outdated` for it: run `lothal-ledger enable` in the repository, then start a new agent session. This repairs the integrations without changing the repository's mode or its ignore rules.

**After an upgrade, a ledger tool answers `MCP server retired after an upgrade`.** The agent session still runs the tool server of the release before. Reconnect the server (in omp, `/mcp reload`) or restart the session ([Install](install.md#upgrade)).

**After an upgrade or a downgrade, `status` and `doctor` say `Set-aside store: the store of another build`.** The store was in another build's schema: the first command or agent hook set it aside, unchanged, and started a fresh store, which records from then on ([A store of another build](storage.md#a-store-of-another-build)). Nothing reads it, so what only that store held has no record here. Deleting the `set-aside/` directory is safe.

**`doctor` says `withheld <n> records in <file>: first_hook_fence`.** The agent wrote those records before its session's first hook saw the file, and capture starts at that hook: a resumed session's earlier part, a subagent whose start hook arrived after its first records. Nothing is wrong and the check stays `ok`. To record them, run the `record them:` command the line ends with (`lothal-ledger backfill <file> --agent <slug>`).

**`doctor` warns `<n> transcript records skipped without capture policy in <stream>`.** The ledger read records it could not admit and cannot say why. When a `record them:` command follows the line, run it to record them; either way, report it ([Feedback](feedback.md)) with `doctor --json`'s `checks.transcripts`.

**`doctor --verify` names an omp session the ledger never saw.** Run the `backfill` remedy it prints for that file: `lothal-ledger backfill <path> --agent omp`. Review its preview and confirm to record the missed history. The flusher searches live sessions' children on its own schedule, including nested task children; it does not require another hook. A parent's end does not immediately stop that search: it stays live for ten minutes after its last hook or file growth. Once that window has passed, a child still being written under that parent needs the explicit backfill too. Upgrading does not automatically record historical sessions that are no longer live.

**`status` says `content none`, or content reads `Not recorded: an ignore rule excludes it.`** An ignore rule excludes it ([Keep content out](enable-and-modes.md#keep-content-out)): `status` lists the ignore files in force and how many rules each holds. A repository excluded whole has a `**` line in `.lothal-ledger/ignore`, in `.git/lothal/ignore` or in `~/.config/lothal-ledger/ignore`. Delete that line to record content from then on; what was recorded while it was there keeps no content.

**A git hook is `skipped`.** Another hook or a hook manager (husky, lefthook, pre-commit, `core.hooksPath`) holds that slot. Nothing of yours is changed. Commits are still linked, when the next agent hook or `lothal-ledger` command runs, as long as git's own records prove which commit each was made on.

**A line reads `unknown`.** This machine has no record of the commit that line came from: it was made on another machine, before you enabled the repository, or in a way git's records cannot tie to its sessions. `unknown` never means a person wrote it, and it is never shown as `unattributed`. Signed in, `why` asks the team platform for such lines.

**A line reads `pending`.** The commit's attribution is still being worked out in the background. Commands wait up to 2 seconds for it; run the command again a moment later.

**A command prints `lothal-ledger: team platform: …; local answer only`.** Signed in, an explicit CLI command (`why`, including `--all-users`, `--remote` and remote `--context`; `sessions`; `search`; `trace`) gives its team platform reads one budget of up to 10 seconds, even when an agent runs the command in its shell. MCP tools, hooks and dossier injection keep a 150-millisecond fail-open budget so they do not hold up the agent's turn. On a slow or flaky connection, or when the team platform is down, the reader answers from this machine alone and says so in that one line on its error output. Nothing is lost; ask again later, or use the CLI when a deliberate read needs more time than MCP allows.

**The session line says `sign-in expired`, or uploads stopped.** Run `lothal-ledger login` again ([Sign in and sync](login-and-sync.md#sign-in)); what was recorded meanwhile uploads afterwards.

**`sync --backfill-local` refuses.** It uploads under your sign-in, so it needs one:

```console exit=1
$ lothal-ledger sync --backfill-local
lothal-ledger: sign in first (`lothal-ledger login`): the backfill queues captures under the current login
```

**The store is full: `not recording: budget`.** The store reached its capture allowance (the cap less its maintenance reserve), so recording stopped whole: nothing new is recorded or attributed until there is room. Raise `storage.cap`, delete sessions you do not need with `lothal-ledger delete-session`, shorten retention, or free disk space when the disk is short; recording resumes on its own once 1 % of the cap is free. See [Storage](storage.md#when-the-store-is-full).

**A dossier card is missing after a read.** Hooks skip optional context rather than hold up the agent. In `~/.local/state/lothal-ledger/logs/hook.log`, `self_deadline` means the watchdog ended the hook; `inject_deadline` means the hook skipped its card because too little injection time remained or its injection deadline passed. Both are local, best-effort diagnostic lines, with no card content or store access and nothing on the agent's output. A missing card alone does not mean recording failed.

`doctor --json` includes `hook_diagnostics.retained_log_counts.inject_deadline`: the number of those skipped-card diagnostics retained in the log, not a lifetime total.

**Anything else.** Run `lothal-ledger doctor` and report what it says ([Feedback](feedback.md)). The hooks' own diagnostics are in `~/.local/state/lothal-ledger/logs/hook.log`; they never contain prompt or response text.

`LOTHAL_LEDGER_DISABLE=1` in an agent's environment does not pause recording: it makes each session it reaches incognito for good ([Keep a session out: incognito](enable-and-modes.md#keep-a-session-out-incognito)). To stop recording a repository, run `lothal-ledger disable` in it.

## Remove everything

Turn recording off in every repository you enabled, then remove the agents' hooks and tool entries from outside any repository:

```bash
cd ~/src/your-project
lothal-ledger disable
cd ~
lothal-ledger disable
```

What was recorded stays until you delete it. The first line also removes the stores set aside (`set-aside/`); the second, the repository's shared `.git/lothal/ignore`:

```bash
rm -rf ~/.local/state/lothal-ledger
rm -rf ~/src/your-project/.git/lothal
```

A repository's `.lothal-ledger/` directory (its settings and ignore rules) is part of the repository; remove it there if nobody needs it.

Then the programs and the installer's files (keep `~/.config/lothal-ledger/settings.json` and `~/.config/lothal-ledger/ignore` if you want your settings and ignore rules back on a later install):

```bash
rm -rf ~/.lothal-ledger
rm -f ~/.config/lothal-ledger/lothal-ledger-receipt.json ~/.config/lothal-ledger/env.sh ~/.config/lothal-ledger/env.fish
```

Last, delete the line `. "$HOME/.config/lothal-ledger/env.sh"` the installer added to `~/.profile`, `~/.bashrc` and `~/.zshrc`.

Next: [Feedback](feedback.md).
