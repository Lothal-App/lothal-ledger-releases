# Install the nightly beside 0.5.8

Lothal Ledger records how coding agents write your code. Ask it about any line, and it says which agent wrote it, in which session and turn, and what that was asked, thought and said. This page is about its nightly, the program `lothal-ledger-nightly`. The released version, `lothal-ledger` 0.5.8, has [its own guide](https://github.com/Lothal-App/lothal-ledger-releases/blob/main/docs/guide/README.md).

You need Ubuntu 22.04 or 24.04 on x86_64, `git`, `curl`, and Claude Code, Codex, omp or pi. No account is needed. The released `lothal-ledger` may be on the machine or not: neither program touches what is the other's.

## Install

```bash
newest=$(curl -LsSf "https://api.github.com/repos/Lothal-App/lothal-ledger-releases/releases?per_page=100" |
  grep -o 'https://[^"]*/lothal-ledger-nightly-installer.sh' | sort -V | tail -n 1)
curl --proto '=https' --tlsv1.2 -LsSf "$newest" | sh
```

This takes the newest nightly. Each one's own command stands in the [list of releases](https://github.com/Lothal-App/lothal-ledger-releases/releases) under `lothal-ledger-nightly`. The installer puts the program and its updater in `~/.lothal-ledger-nightly/bin` and adds one line to the files that your shell reads when it starts, such as `.profile`, `.bashrc` and `.zshrc`. Open a new shell, then:

```bash
lothal-ledger-nightly --version
```

## Record a repository

```bash
cd ~/src/your-project
lothal-ledger-nightly enable
```

This starts recording in this repository and all its worktrees, has git call the ledger here, and connects the agents that this machine has: each gets hooks, by which it tells the ledger what it does, and a server that it can [ask](#ask-an-agent). The agents' settings are yours, not the repository's: they are written once and serve every repository, and nothing is recorded where you did not say `enable`. To choose the agents, name them (`--agent codex`) or leave them out (`--no-agents`); `connect` and `disconnect` change that later. An agent that you took out by name (`disconnect codex`) stays out, also with the next `enable`, until you name it again (`connect codex`).

- **Start your agents anew.** One that runs already has the hooks and the servers that it was started with.
- **Codex runs a hook only when you trust it.** Until you say so it skips the new ones without a word, and none of its work is recorded. The next part shows how to say it.
- `enable --past` also takes in what running sessions said before your first `enable` here, but never what they said in a pause or after `disable`. A session that has ended is not taken in.

`lothal-ledger-nightly status` says whether this repository is recorded and how each agent stands. `lothal-ledger-nightly doctor` also checks that what is recorded is not damaged, and says what to do about each thing it finds. An agent that you disconnected is none of these as long as another one is connected.

A killed hook, a full disk or a bad disk can cost some rows of the record, and nothing brings them back. For a day `doctor` counts that as wrong, so that you can check the disk when it goes on. After that it says "Nothing is wrong." and tells of it in a note: how many rows of how many are lost, in which file, and between which two times they were written. A file of the record that cannot be read at all stays wrong. `doctor --json` has the same in `findings` and `notes`, and `doctor` ends with exit code 0 when `findings` is empty.

### Trust the hooks in Codex

```bash
lothal-ledger-nightly connect codex --trust-codex-hooks
```

The option tells Codex, in its `config.toml`, that you trust the nightly's own hooks, just as Codex writes it when you say so there. `enable` has it too. Without the option both leave alone what that file says of hooks. You can also start `codex` and choose "Trust all and continue". A program that has Codex inside it may never ask, and then only the command helps.

- What you said of other hooks stays, those of 0.5.8 and of a repository among them. So does one of the nightly's that you switched off in Codex's `/hooks`.
- Codex keeps your word for a place. When Codex's folder or this program moves, or the nightly's hooks move up in `hooks.json`, give the command again. `doctor` says when.
- When you start Codex with `CODEX_HOME`, give the command with it too.
- Where `/etc/codex/requirements.toml` has `allow_managed_hooks_only`, Codex runs an administrator's hooks only, whatever you trust.
- When `config.toml` cannot be written, the command says so and leaves it as it was. The hooks are in `hooks.json` then, and Codex skips them until you trust them.

## The first question

Work and commit as usual, then ask about any line, committed or not:

```bash
claude
lothal-ledger-nightly why src/http.py:11
```

```text
written by    Claude Code in s_2e4afaac35bc33 turn 2, 2026-12-25 20:57
asked         Do issue #212 on GitHub as ~/notes/retries.md says, as short as it goes. Change
              src/http.py only, commit nothing, and say in one short sentence what you did.
had read      #212, its writer is not known
              ~/notes/retries.md, 19 lines by omp in s_d292d3ec15deae turn 1
model         claude-haiku-5-5
line          WAITS = (1, 2, 4)  # seconds before retry 1, 2, 3; retries = len(WAITS)
thought       Now I'm implementing the retry logic in src/http.py, which lives at
              src/shop/src/http.py since the working directory is src/shop. I'm planning to retry on
              connection failures and timeouts, including socket timeouts, and on some HTTP errors.
              Now I'm weighing which failures to retry: connection errors, timeouts, and 5xx …
call          Write: src/http.py
answered      I added retries with 1, 2 and 4 second backoff, one idempotency key per payment, and
              no retries for refusals or 4xx, all in `src/shop/src/http.py`, with nothing committed.
              I checked only that the file parses; I did not run it or post anything on issue #212.
commit        f476ce2b219d, Ann, 2026-12-25 20:58: Retry lost calls to the payment service
earlier turns 1 of this session: lothal-ledger-nightly trace s_2e4afaac35bc33
whole turn    lothal-ledger-nightly trace s_2e4afaac35bc33 --turn 2
```

`had read` names the tickets, plans and pages that the session had read before it wrote the line, and who had written how many of their lines, as far as the ledger saw that. It does not say that the line was written because of them: the record only shows what came first. Three are named, and `--json` has all.

`thought` is what the agent thought last before it wrote the line. Of a long thought it shows four rows, from the part that has the most names of the line, or from the beginning where none has one. `…` stands where something is left out, and `--json` has all of it.

For a subagent's line, `told` is the task that the subagent was started with, and `asked` below it what you asked. When the agent formatted its own text in the same turn, or copied it to where the line is, the row below `written by` names that program. `call` has the agent's own words for what the call was for, where it gave any.

| To see | Ask |
|---|---|
| who wrote a line, and why | `why src/http.py:39` |
| who wrote each line of a file, or of some | `blame src/http.py`, `blame src/http.py -L 40,60` |
| the same in an older commit | `why src/http.py:39 --at main~3` |
| what was done here lately | `sessions` |
| one session, or one turn of it | `trace SESSION`, `trace SESSION --turn 3` |

`why`, `sessions` and `blame` name the session to put for `SESSION`; its first letters are enough. `trace` also takes a turn as `blame` names it, `SESSION/TURN`. Of what the model was given beside the prompt, `trace` says the names and sizes; `--json` has the texts. With `--json` every command answers in JSON.

A line that nobody is known to have written says why, and below its commit stands how the message of that begins: the committer's words, not the writer's. Where a call wrote the same in another file, or on a branch that a server squashed, `why` and `blame` name that call, its session and its turn as `a likeness`: it is not known to have written this line.

## Ask an agent

An agent asks the ledger by itself when you want to know such a thing:

```text
Who wrote line 39 of src/http.py, and why?
```

For this `enable` and `connect` enter an MCP server called `lothal-ledger-nightly` where each agent has your servers. The agent starts it with `lothal-ledger-nightly mcp` and has the tools `nightly_why`, `nightly_blame`, `nightly_sessions` and `nightly_trace` then. They only read. An answer has at most 16,000 bytes, some 5,000 tokens, and says how to ask for the rest.

| Agent | Where the entry is |
|---|---|
| Claude Code | under `mcpServers` in `~/.claude.json` |
| Codex | under `mcp_servers` in `~/.codex/config.toml` |
| omp | under `mcpServers` in `~/.omp/agent/mcp.json` |
| pi | under `mcpServers` in `~/.pi/agent/mcp.json` |

When a variable of the agent's leads it to another folder (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `PI_CODING_AGENT_DIR`), run `connect` and `disconnect` with it too. A profile of omp has a folder of its own as well: for `omp --profile work` it is `PI_CODING_AGENT_DIR=~/.omp/profiles/work/agent`. All else in these files stays as it is, your comments and the server of 0.5.8 among it: an agent can have both.

- **What an agent reads goes to the provider of its model.** With `nightly_trace` that can be, part by part, a whole conversation that you had with another provider's agent.
- An agent reaches the repository that it was started in, and another one only when it names a file or a folder there, or a session by its whole name. Of a page that a session of another repository wrote it learns only that.
- `nightly_why` and `nightly_blame` tell no agent the lines of a file that git ignores, or that you keep out. `nightly_trace` tells a session as it was recorded, also what a call printed there of a file that git ignores.
- `status` and `doctor` say for each agent whether the server is there, and `doctor` says what to do when it is not. One that you switched off in the agent stays off, and they say so. In Claude Code `/mcp` switches it for one repository.
- **Hooks without the server:** `lothal-ledger-nightly connect --no-mcp`, or `enable --no-mcp`. This also takes out an entry that is there, and none comes back until you say `disconnect` and then `connect`.
- Claude Code starts a server only in a folder that you trust, which it asks about when you first start `claude` there.

## Leave something out

| To | Do |
|---|---|
| record nothing here for a while | `lothal-ledger-nightly pause`, and `enable` to go on |
| hide one session | start the agent with `LOTHAL_LEDGER_DISABLE=1`, as in `LOTHAL_LEDGER_DISABLE=1 claude`; for Codex `LOTHAL_LEDGER_DISABLE=1 codex --no-daemon`, as its windows otherwise share a background server that keeps the variables it was started with; in omp say `/ledger-nightly-incognito` |
| keep a file out | a line in `.lothal-ledger/ignore`, in the form of `.gitignore` |
| keep it out without telling others | the same line in `.git/lothal/ignore`, or in `~/.config/lothal-ledger/ignore` for all repositories |
| delete a session | `lothal-ledger-nightly delete-session SESSION`, and type `yes` when it [asks](#what-you-are-asked) |
| have no agent [ask](#ask-an-agent) | `lothal-ledger-nightly connect --no-mcp` |

What was done during a pause is not recorded later either, not even with `enable --past`. What goes on from a hidden session with `/branch` or `--fork-session` is hidden too. What goes on in Claude Code from a session that ran during a pause keeps none of its prompts, answers and calls, but still its name, its pull request and what your hooks printed into it. A rule counts from the moment it is written: what was recorded before stays until you delete the session. When Codex was started with the variable but without `--no-daemon`, its later sessions may be hidden too: `status` and `doctor` say so, and which command ends that.

With a session go the subagents that it started. When you delete a subagent of Claude Code or Codex by itself, those that it started stay: delete them too, or the main session.

Of a deleted session stays where its lines stood in files that others changed too, and how many there were: without that, lines of other sessions would lose their writers. No text of them stays, but for a line that a commit of yours or another session's record of the same file has as well.

**A command in another repository** goes by the rules of that one too, and nothing that it prints of it is kept while that one is paused or off. This holds as long as the command's text says where it works, as in `git -C ../other diff`, `cd ../other && git diff` or `D=../other; git -C $D diff`. With `cd $(…)`, `eval "…"`, an array or a script it does not, and what it prints of that repository may be kept.

**A search in a folder above** goes by the rules of each recorded repository that lies there. When one of them has a rule that keeps a file out, nothing is kept of what `grep -r KEY ..` prints, and nothing either while one of them is paused or off. The same holds for `cat ../*/.env`, if it reads such a file. It holds as long as the command's text says where it reads: what `find .. | xargs cat` or `cat ../$NAME/.env` prints of another repository may be kept. So may what a search or a pattern reaches through a link, and what it finds in a repository whose git directory lies elsewhere: a submodule, or one made with `git init --separate-git-dir`.

### What you are asked

`delete-session` and `disable --delete` first say which sessions go, how many turns they have so far and from when, and which ones stay. They go on only when you type `yes`, in a terminal. There is no option to say it beforehand, so no agent deletes your record in passing: it gets the command that you can run yourself, and nothing of your record has changed.

You can take your time, and your agents can work on. What the sessions of the list do until they are deleted goes too. When another session would go by the time you answer, nothing is deleted yet, and you are asked again with the new list.

What you said already is not asked again: when a deletion was stopped, the same command does the rest of it, and what you chose to delete in omp's own question goes at once.

### Keys and other secrets

A key is kept like any other text. Prompts, answers, commands and what they print are recorded word for word, and nothing masks a key in them.

**`.gitignore` is only half of it.** Of a file that git ignores and does not track, like `.env`, the ledger keeps who wrote each line, but not what stands in it. What an agent writes into the file is still kept, and so is what it prints of it. To keep that out too, name the file in the ledger's own list:

```bash
mkdir -p .lothal-ledger && echo .env >> .lothal-ledger/ignore
```

| A key | `.env` in `.gitignore` | `.env` in `.lothal-ledger/ignore` |
|---|---|---|
| in `.env`, which a command loads or changes | not kept | not kept |
| in a copy that a command makes and that git does not track, as with `cp .env x.txt` | not kept | not kept |
| that an agent read from `.env`, as with `cat .env` | kept | not kept |
| that an agent wrote into `.env`, with a tool or a command | kept | not kept |
| in a prompt, or in a command that does not name the file | kept | kept |

`.lothal-ledger/ignore` comes with the commit. On an older branch that does not have it yet, its rules do not hold. A line in `.git/lothal/ignore`, for this repository on your machine, or in `~/.config/lothal-ledger/ignore`, for all your repositories, holds on every branch.

**The instructions that an agent gives its model are kept,** also those in a file that git ignores, like `CLAUDE.local.md`. A line for that file in one of the ledger's own ignore files keeps them out; `.git/lothal/ignore` tells nobody else of it.

A command that names `.env` may put a key into any file that it writes, also later, when it goes on in the background. So of those files only a hash of each line is kept too, until git tracks them. Their text is kept only where the command says all of it, as with `cat > x.txt <<E`, or copies it from another file whose text is kept. Where the ledger's own list names `.env`, what the command says is left out with the command, and so is the text of such a file. It is the same when there is no `.env`, or when the command only writes it or removes it: a command can make it, copy it and remove it, and nobody sees that afterwards. What an agent then prints of such a file is kept, also under a rule.

**The ledger does not see every way to a key.** What code prints of `.env` is kept, also under a rule: `python3 -c "print(open('.env').read())"`, or the same with `node`, `ruby` or an agent's own tool that runs code. So is what a program prints that opens `.env` by itself, and what a command in the background prints, when the agent reads it later. And whichever list names `.env`, a key in another file is kept:

- when git tracks that file;
- when the command does not name `.env`: a search through a folder can find the key, as `grep -r KEY . > x.txt` does where only `.gitignore` names `.env`, an archive of the whole folder holds it, and a program can open `.env` by itself;
- when a whole folder is copied, as with `rsync -a conf/ copied/`, and the list names the file only at its old place, like `conf/key`: an ordinary recursive copy, as `cp -r conf copied` or `cp -r conf/. copied`, is seen;
- when only `.gitignore` names the file, by the whole folder that it was in, like `target/`, the command removes or moves it, and its text names it only for that, as in `python3 pack.py > x.txt; rm target/key` or `mv target/key docs/; python3 pack.py > x.txt`, or not at all, as in a loop over the names that `ls target` prints;
- when it comes into a folder that the command does not name, or names only from another folder that it went to in between, as the folder `own` in `(cd src && install -m 600 ../target/key own)`, with Codex, omp and pi also without the brackets;
- when a program that goes on after its command writes it into a file that was there before, or that the command does not name;
- when the copy was made while nothing was recorded: before `enable`, in a pause, or by a hidden session;
- when someone wrote the key into a file of an installed package or environment, like `.venv/bin/activate`: naming such a file does not count, as its text is public otherwise.

**`enable --past` can bring in an older copy.** In its modes "auto" and "bypass permissions" Claude Code notes the lines that each command changed. Those of a copy of `.env` are left out, as the ledger saw how the copy was made. It did not see what a session copied before you recorded the repository. So `enable --past` keeps the lines of such a copy when only `.gitignore` names `.env`, and leaves them out when the ledger's own list does.

A file that git tracks is kept whole, whatever `.gitignore` says.

## Beside 0.5.8

Both record the same work at the same time, each for itself.

| | `lothal-ledger-nightly` | `lothal-ledger` 0.5.8 |
|---|---|---|
| program | `~/.lothal-ledger-nightly/bin` | `~/.lothal-ledger/bin` |
| what is recorded | `~/.local/state/lothal-ledger-nightly` | `~/.local/state/lothal-ledger` |
| Claude Code | its own entries in `~/.claude/settings.json` | other entries in the same file |
| Codex | its own entries in `~/.codex/hooks.json`, and your trust in them in `~/.codex/config.toml` | other entries in the same files |
| omp | `~/.omp/agent/hooks/pre/lothal-ledger-nightly.ts` | `~/.omp/agent/hooks/pre/lothal-ledger.ts` |
| pi | `~/.pi/agent/extensions/lothal-ledger-nightly/` | `~/.pi/agent/extensions/lothal-ledger/` |
| the server that agents ask | the entry `lothal-ledger-nightly` in the [list of each agent](#ask-an-agent) | the entry `lothal-ledger` in the same files |
| the repository | the section `hook "lothal-ledger-nightly"` of `.git/config`, or `.git/hooks/reference-transaction` with git before 2.54; and `.git/lothal-ledger-nightly/id` | other files in `.git/hooks`, and `.git/lothal/` |

**Shared on purpose:** the three ignore files, and `LOTHAL_LEDGER_DISABLE=1`, which hides a session from both.

**Not shared:** what you tell one program about a repository or a session. `pause`, `disable` and `delete-session` count for that program alone. In omp, `/ledger-incognito` hides the session from 0.5.8 and `/ledger-nightly-incognito` from the nightly; say both to hide it from both.

**Two things to know:**

- `lothal-ledger disable` outside a repository changes Codex's file so that Codex skips the nightly's hooks until you [trust them](#trust-the-hooks-in-codex) again.
- Git before 2.54 runs one program per hook. There `enable` writes one hook file, `reference-transaction`, which 0.5.8 does not use. It writes none when another tool has that file, or when your hooks are in another folder (`core.hooksPath`). The nightly finds new commits without it too, at the agent's next step or your next question, but more lines have no writer after a squash, a pick or a rebase.

## Update

```bash
lothal-ledger-nightly-update --prerelease
lothal-ledger-nightly connect
```

`connect` brings the plugins of omp and pi to the same version, and enters the server that agents ask where an older nightly had none. Without a name it connects every agent on this machine but those that you took out by name: name them if you want only some. Then start your agents anew. The option `--prerelease` is needed: every nightly is a pre-release, and without it the updater finds none. The updater of 0.5.8 never takes a nightly.

`lothal-ledger-nightly update` changes nothing: it tells you these two commands.

To go back to an older one, name it. Then start your agents anew here too:

```bash
lothal-ledger-nightly-update --version 0.6.0-nightly.5
lothal-ledger-nightly connect
```

- Without `connect`, omp and pi keep the newer version's plugins. An older version does not understand all that these send, and what it does not understand is not recorded.
- An older version goes on recording, but it gives no answer about what a newer one wrote in a format of its own: it names the version that does.
- 0.6.0-nightly.4 and older ones leave something behind when you delete the session of a subagent with them: the names of the pages that it wrote, without their text. A newer version takes that out when `why` next looks who wrote a page.
- Do not go back to 0.6.0-nightly.2 or an older one once you deleted a session with a newer version. They say of the deleted session's lines that an agent without a name wrote them, and give a few lines to another session. Nothing in the record is lost by that: a newer version tells it right again.
- 0.6.0-nightly.2 and older ones have no server that agents ask, and an agent would try to start it each time. Say `lothal-ledger-nightly connect --no-mcp` before you go back to one of them. When you come forward again, say `disconnect` and then `connect`.

## Room on the disk

```bash
lothal-ledger-nightly storage
lothal-ledger-nightly storage --pack
lothal-ledger-nightly storage --limit 20GB
```

The first shows how much the record takes. The second packs it: it takes less room, and all of it can be read as before. The third allows more room.

By itself the record is held to 5.4 GB: when it takes more, the oldest sessions are packed. Nothing that was recorded is deleted for that, and recording goes on, also when all is packed and still takes more. `status`, `doctor` and `storage` tell you before it comes to that. Then you can allow more room, or let the long outputs of tools in the oldest sessions go:

```bash
lothal-ledger-nightly storage --drop-outputs
```

It says first how many outputs of how many sessions would go at most, from which days, and about how much room that makes. They go only after you type `yes` in a terminal, so no agent does it in passing: the oldest first, and no more than are needed. Nothing brings them back. What was asked, thought, answered and changed stays, and so does who wrote each line.

`LOTHAL_LEDGER_NIGHTLY_LIMIT`, a number of bytes, wins over the limit that you set. It counts only for what was started with it: an agent that runs already does not know of it, and neither do its hooks.

## Remove it without a trace

In each repository that you enabled, stop recording and delete its record:

```bash
lothal-ledger-nightly disable --delete &&
  rm -r "$(git rev-parse --git-common-dir)/lothal-ledger-nightly"
```

It [asks](#what-you-are-asked) before it deletes. Without a `yes` nothing goes: then leave out what follows, too. A session that worked in another repository too stays, with what it did in this one, until you delete the record of that one as well. `lothal-ledger-nightly delete-session SESSION` deletes it at once.

Then take it out of the agents, and delete the store and the program:

```bash
lothal-ledger-nightly disconnect
rm -r ~/.local/state/lothal-ledger-nightly ~/.lothal-ledger-nightly ~/.config/lothal-ledger-nightly
rm -f ~/.config/fish/conf.d/lothal-ledger-nightly.env.fish
for file in ~/.profile ~/.bashrc ~/.bash_profile ~/.bash_login ~/.zshrc ~/.zshenv; do
  [ ! -f "$file" ] || sed -i --follow-symlinks '/lothal-ledger-nightly\/env.sh/d' "$file"
done
```

These are the usual places. If you set `LOTHAL_LEDGER_NIGHTLY_HOME`, the store is there, and so is the program if you installed it with that. With `XDG_CONFIG_HOME` the folder `lothal-ledger-nightly` is in that one, and with `ZDOTDIR` so are `.zshrc` and `.zshenv`. Look into such a folder first, and delete only what is the nightly's.

`disconnect` also takes back that you trust the nightly's hooks in Codex. In `~/.codex/hooks.json` an empty group stays where each entry was: Codex trusts a hook by its place in the list, and without these groups it would ask about 0.5.8's hooks again. When no other tool has hooks in that file, delete it. The nightly's name stays in what others keep: in the agents' own files of your sessions, in old copies of Claude Code's settings in `~/.claude/backups`, in its logs of the server in `~/.cache/claude-cli-nodejs`, and with omp in `~/.omp/agent/agent.db`, in `~/.omp/run`, and in the cache of bun in `~/.bun/install/cache`. None of it calls the nightly.
