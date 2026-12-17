# Files and state

Council keeps all its state in one folder, `~/.council/`. This page lists every file there, the JSON a round prints, and the command-line options of the four scripts.

Source of truth: `skills/council/scripts/ask.py`, `runner.py` and `watch.py`. Update this page in the same change as those files.

## The Council home folder

The home folder is `~/.council/`. Set the environment variable `COUNCIL_HOME` to use a different folder, for example a separate profile. The old name `JURY_HOME` also works.

| Path | Written by | What it holds |
|---|---|---|
| `config.json` | `runner.py setup`, `ask.py --check` | Saved choices and the last connection test. See below. |
| `runs/<YYYYMMDD>/<HHMMSS>-<seat>-<label>-<4 hex>/` | `ask.py` | One folder per guest conversation (default location) |
| `runs/...` | `runner.py` | One artifact folder per plan-bound call (default location, unless `--artifacts PATH`) |
| `rooms/<room-id>/` | `ask.py`, `watch.py` | One folder per room (task) |
| `out/<YYYYMMDD-HHMMSS>-<seat>-<label>-<4 hex>/` | `ask.py --write auto` | The guest's own write folder, outside every project |

> **Warning:** Run folders can hold private code, plans and diffs. Do not commit them.

## `config.json` keys

| Key | Type | Set by | Meaning |
|---|---|---|---|
| `version` | number | `setup` | Always `1` |
| `default_guest` | object, host → seat | `setup --default-guest` | Saved guest per host, for example `{"claude": "gemini"}`. May be the host's own family. |
| `seats` | list | `setup --seats` | Seats that take part. Default: installed and not known to be signed out. |
| `checked` | object, seat → result | `ask.py --check` | Last connection test. A seat with `works: false` is never picked automatically. |
| `build_connectors` | boolean | `setup --build-connectors on\|off` | `true` gives a builder your MCP servers and connectors. It also makes `own` the default setup for `ask.py` write rounds. Default `false`. |
| `windows_claude_login` | boolean | `setup --windows-claude-login on\|off` | Use the Windows user's existing Claude Code sign-in when the CLI reports signed out. `auto` removes the key. |
| `models` | object, seat → `{model, effort}` | No command writes it; edit by hand | Default model and effort per seat for `ask.py` |

An unreadable `config.json` supplies no defaults. `setup` then refuses to run and changes nothing.

## An `ask.py` run folder

| File | Meaning |
|---|---|
| `meta.json` | The run record: `seat`, `host`, `cwd`, `read_dirs`, `write_dirs`, `session_id`, `model`, `effort`, `room`, and one entry per round in `rounds` |
| `r<N>-brief.md` | The brief sent in round N |
| `r<N>-answer.md` | The guest's answer in round N |
| `r<N>-events.jsonl` | The CLI's event stream for round N |
| `r<N>-stderr.log` | The CLI's stderr for round N |
| `round.lock` | Present while a round runs. Only one round runs at a time per folder. |
| `host.pid` | The process id of the running `ask.py`. Removed at the end of the round. |

If `round.lock` stays after a crash, the next round fails with "another round is running ... or an earlier one left round.lock behind". Check for a leftover guest process, then delete the file.

## A `runner.py` artifact folder

Each `review`, `build` or `inspect` call prints its folder before launch. It contains `prompt.txt`, `command.json`, `stdout.txt`, `stderr.txt` and `result.json` (from `references/runtime.md`). Read `result.json` after the call. An exit code of 0 means a valid completed turn, not an approval.

## A room folder

| File | Meaning |
|---|---|
| `room.json` | `name`, `created`, `host` |
| `runs/<run-name>-<6 hex>.txt` | One small file per conversation in the room. It holds the run folder path. One file each, so two guests started together cannot overwrite each other. |
| `host-<YYYYMMDD-HHMMSS>-<4 hex>.md` | A message the host posted with `--say` |
| `inbox/*.md` | Notes you left in the viewer, not yet collected |
| `inbox/seen/*.md` | Notes already handed to the host. Each note is handed over once. |

## The JSON line `ask.py` prints

One line per round. Fields:

| Field | Meaning |
|---|---|
| `ok` | `true`: a real answer is in the file named by `answer`. `false`: the round failed; read `error`. |
| `seat` | The seat that ran |
| `round` | The round number in this run folder |
| `run_dir` | The run folder. Pass it as `--run-dir` for a follow-up. |
| `same_family` | `true` when the guest is the host's own family: a second look, not an outside view |
| `answer` | Path of the answer file, when `ok` is `true` |
| `partial_answer` | Path of any text the guest produced in a failed round. Treat it as unfinished. |
| `verdict` | `APPROVED` or `REVISE` only when the answer's last line is exactly `VERDICT: ...`. Never an approval. |
| `can_continue` | `true` when another round in this conversation is possible |
| `model`, `model_source` | The model the run reports, and where that name came from. Codex reports no model, so for `codex` it is the requested one. |
| `mode` | `read` or `write` |
| `write_dir`, `writable_area` | The write folder asked for, and where the guest's file tools could really write |
| `beyond_write_folder` | Anything that could act outside the write folder: `shell`, `project-writes`, `images`, `own-setup` |
| `guest_setup` | `standard`, `own` or `locked` in a write round |
| `seconds`, `usage` | Wall time and token usage when the CLI reports it |
| `note`, `warning`, `error` | Plain-language notes, things to pass on (such as refused tool calls), and the failure reason |
| `room` | The room id |
| `user_notes` | Notes you left in the viewer since the last collection, or a Challenge result as a JSON string |

Other forms print a shorter line: `--say` prints `ok`, `room`, `message`, `user_notes`. `--notes` prints `ok`, `room`, `user_notes`.

## Script options

### `ask.py` (free-form runner)

```text
python ask.py <seat> --brief <file> [options]       first round
python ask.py --run-dir <folder> --brief <file>     next round, same conversation
python ask.py --room <id> --host <host> --say <file> post a host message
python ask.py --room <id> --notes                    collect notes, call no guest
python ask.py --check --host <host>                  first-use connection test (uses quota)
```

| Option | Meaning |
|---|---|
| `seat` | `codex`, `gemini` or `claude`. Leave out with `--run-dir` or with `--host` for the saved guest. |
| `--brief FILE` | The whole message for this round |
| `--host` | `claude`, `codex` or `gemini`: the agent you talk to |
| `--run-dir DIR` | A new or empty folder, or one to continue |
| `--label TEXT` | Short name used in the default run folder name |
| `--cwd DIR` | Project folder the guest works from. Default: the current folder. |
| `--read DIR` | Another folder the guest may read. Repeatable. |
| `--write DIR\|auto` | The one folder the guest may write in. `auto` makes one under `~/.council/out/`. |
| `--own` | Use your own setup for this write round, connectors included |
| `--locked` | File tools only in this write round |
| `--allow ITEM` | Turn on one extra per seat, such as `shell`, `project-writes`, `images`, `web`. Repeatable. Needs your OK. |
| `--model`, `--effort` | Explicit model and effort |
| `--image FILE` | Attach an image. `codex` only. Repeatable. |
| `--timeout SECONDS` | Default 1500, or 180 for `--check` |
| `--room ID` | The task this conversation belongs to |
| `--back-and-forth` | Label the conversation as a Back and forth in the viewer from round 1 |
| `--standalone` | One fresh read that joins no room |
| `--windows-claude-login` / `--no-windows-claude-login` | Only for a standalone Claude challenge: use or skip the Windows user's Claude sign-in |

### `runner.py` (plan-bound runner)

```text
python runner.py <mode> --host <host> [options]
```

| Mode | What it does |
|---|---|
| `seats` | Checks which CLIs are installed and signed in. No model call. |
| `setup` | Saves `default_guest`, `seats`, `build_connectors`, `windows_claude_login` |
| `roles` | Prints the resolved reviewer, builder and inspector |
| `review` | Structured plan review, bound to the plan's SHA-256 |
| `check` | Confirms an approval still matches the plan on disk |
| `build` | Delegated build in a clean checkout (Claude or Codex) |
| `inspect` | Fresh-session inspection of every change since `--base` |

| Option | Meaning |
|---|---|
| `--host` | Required for every mode but `seats` |
| `--reviewer`, `--builder`, `--inspector`, `--provider` | Role overrides. The inspector is never the builder. |
| `--repo DIR` | Default `.` |
| `--plan FILE` | Default `PLAN.md` |
| `--model`, `--effort` | Effort is one of `low`, `medium`, `high`, `xhigh`, `max` |
| `--resume RESULT` | A prior successful `result.json`. Never a guessed session or `--last`. |
| `--feedback FILE` | Host-written dispositions or fix list |
| `--approval RESULT` | A successful plan-review `result.json` |
| `--unreviewed-spec` | Build without a plan approval, on your explicit choice. Inspection still applies. |
| `--proof CMD` | The agreed proof command, passed as data to the builder |
| `--base COMMIT` | Pre-build commit, for `inspect` |
| `--artifacts DIR` | Keep the artifact folder outside the checkout |
| `--cli PATH` | Absolute path of the CLI, when `PATH` finds an older one |
| `--timeout SECONDS` | Default 600, or 1500 for Gemini |
| `--room ID`, `--message TEXT` | Show the call in a room, with the host's question for this round |
| `--default-guest`, `--seats`, `--build-connectors`, `--windows-claude-login` | `setup` only |

Errors print to stderr with the prefix `claudex-loop:` and exit code 1.

### `watch.py` (Council Live viewer)

```text
python watch.py [--room ID] [--demo] [--root DIR] [--port N] [--no-open]
```

| Option | Meaning |
|---|---|
| `--room ID` | Open one room |
| `--demo` | Play a scripted room. No model calls. |
| `--root DIR` | Folder that holds rooms. Default `~/.council/rooms`. |
| `--port N` | First port to try. Default 5879. |
| `--no-open` | Do not open a browser |
| `--windows-claude-login` / `--no-windows-claude-login` | Override the saved Windows Claude sign-in choice for this viewer |

The server binds to `127.0.0.1` only. Keys in the viewer: **F** camera mode, **Space** pause or play, **← / →** step, **J** note box, **B** cycle backgrounds, **+ / −** text size, **0** reset.

## Environment variables

| Variable | Set by | Effect |
|---|---|---|
| `COUNCIL_HOME` (or `JURY_HOME`) | You | Moves the Council home folder |
| `COUNCIL_GUEST` (and `JURY_GUEST`) | `ask.py` and `runner.py`, in every guest process they start | A guest's copy of `ask.py` refuses to run. A guest's copy of `runner.py` refuses `review`, `build` and `inspect`. This stops a guest from calling guests. |
