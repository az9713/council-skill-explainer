# How Council works

Council is a set of written instructions (`skills/council/SKILL.md`) plus four Python scripts. The instructions tell the agent you talk to when and how to call a second agent from a different model family. The scripts start that second agent through its own command-line tool, lock down what it can touch, and save everything it says.

Council does not call a model API. It starts the CLIs you already have and are signed in to: Claude Code (`claude`), OpenAI Codex (`codex`) and Gemini through Google Antigravity (`agy`). It needs Python 3.10+ and no pip packages.

## The mental model

Think of a meeting with one chair and one or more invited experts.

- The **host** is the chair: the agent you are talking to. It writes the brief, reads the answers, checks the claims, and makes the decision. Only the host writes shared files such as the plan, the log, and anything merged into your project.
- A **guest** is an invited expert from another model family. It sees only the brief the host wrote. It does not see your conversation, the host's own answer, or another guest's answer.
- A **seat** is one of the three families a guest can come from: `claude`, `codex` or `gemini`.

The reason for a different family: a model that reviews its own plan tends to agree with itself. A model trained differently misses different things. The README states three rules that follow from this:

1. **No shared blind spots.** The outside view comes from a family other than the host's.
2. **Whoever built it never grades it.** The check after a build goes to a family that did not write the code.
3. **The council advises. You decide.** Nothing is settled by vote. The host checks guest claims against the real files. Questions of taste or scope go to you.

## The four levels

The host picks the lowest level that does the job. Each level can grow into the next in the same guest conversation, with no new briefing.

| Level | You say something like | What happens | You are asked |
|---|---|---|---|
| **Ask** (default) | "get a second opinion from Codex", "have Gemini do one too" | One guest, one round. The guest works blind while the host does its own answer. Then the host compares the two and checks each checkable claim. | Nothing |
| **Back and forth** | "push back on its second point", "go back and forth until you agree" | More rounds in the same guest conversation, up to a cap: 3 rounds for an open discussion, 5 for a review. A disagreement that does not settle is reported as one. | At the end, if it leads to code |
| **Hand-off** | "have Codex build this while you do the docs" | The guest builds in a folder of its own. The host reads every file it made and runs the checks. Up to 2 fix rounds. | Before the guest writes into the project itself, and before its work is copied into the project |
| **Loop** | "council this feature", "/council loop", "claudex this" | Recon, the questions that change the outcome, a locked plan, review by a guest, an optional build, and a cold check by a family that did not build. | At 4 points: assumptions, questions, plan sign-off, final result |

Typed commands are few on purpose. `/council` alone asks the host to recommend a guest and a level and wait for your yes. `/council <seat>` is an Ask of that seat. `/council loop` starts the Loop. `/council live` opens the viewer. `rounds=N` sets a cap.

### Ask, step by step

1. The host says in one line what it is doing, for example "Asking Gemini for its own read, no files".
2. The host decides the kind of Ask. An **opinion** reads and answers and writes nothing. An **own version** makes its own design, script or copy in a folder of its own (`--write auto`), so the two versions can be compared. Your wording wins over the task type: "take a look" is an opinion, "do one too" is an own version.
3. The host writes the brief to a file. The brief holds the question, who asks and why, which files to read (full paths), what is already settled, and the shape of answer wanted. The first-round brief stays **blind**: it holds no host answer and no other guest's answer, because an agent shown a conclusion tends to agree with it.
4. The host runs `ask.py` in the background and does its own answer meanwhile. It finishes its own answer before it reads the guest's.
5. The host checks each checkable claim (a named bug, a file and line, a flag, a number) against the real files. A guest states a guess in the same voice as a fact.
6. The host reports: who was asked and which model ran, where the two agree, where they differ, what it checked and what held, its recommendation, and the path to the guest's full answer.

### The Loop, phase by phase

The Loop is for work that is expensive to get wrong, such as auth, data models, concurrency, migrations and payments. For small work the host should offer an Ask instead.

| Phase | Who | What happens |
|---|---|---|
| 0. Recon | Host alone | Reads the code and docs, or researches a new project. Ends with one assumptions ledger, with sources, shown once as a batch. |
| 1. Requirements | Host and you | Asks only the decisions that change the outcome, each with a recommendation and the cost of guessing wrong. Writes `PLAN.md` with acceptance criteria and exact proof commands. Starts `PLAN-REVIEW-LOG.md`. |
| 2. Plan review | Host and a guest | The guest returns a structured review. The host accepts or rejects each finding with a reason and revises. The same reviewer reads again. Stops at `APPROVED` or at the cap of 5 rounds. |
| 3. Build and inspect (optional) | One seat builds, another inspects | The builder works from the approved plan. The host runs the proof commands itself. A family that did not build inspects every changed file in a fresh session. Caps: 2 fix rounds, 2 inspections. |

Default line-ups (from `levels/loop.md`):

| Set up | Host | Plan reviewer | Default builder | Final inspector |
|---|---|---|---|---|
| Claude and Codex | Claude Code | Codex | Claude | Fresh Codex session |
| Claude and Codex | Codex | Claude | Codex | Fresh Claude session |
| All three, default guest Gemini | Claude Code | Gemini | Claude | Fresh Codex session |
| All three, default guest Gemini | Claude Code, `builder=codex` | Gemini | Codex | Fresh Gemini session |

The inspector is never the builder. With three seats, it is the seat that neither planned nor reviewed, so its read is cold. A delegated builder through `runner.py` is Claude or Codex only. Gemini builds through the Hand-off level, because Antigravity can write anywhere inside a checkout.

## Who gets called

1. **The guest you name, always.** The host does not swap it for a better fit. If you name the host's own family, the host calls it and says it shares the host's blind spots.
2. **Nobody named.** The host uses your saved default guest. With no saved default, it uses the automatic guest: the first working seat in the order **gemini, codex, claude**, with the host's own family left out (`GUEST_PREFERENCE` in `runner.py`).
3. **Only the host's tool works.** The guest is a fresh session of the host's own CLI, with none of the conversation. The result then has `same_family: true`, and the host must say that this is a second look, not an outside view.
4. **One guest by default.** A second guest only when you ask ("ask both"). Two guests never hand work to each other. Each answers the host.

On first use, `runner.py seats --host <host>` checks which CLIs are installed and signed in. If it reports `needs_setup: true`, the host runs `ask.py --check --host <host>` once. That sends each available CLI a small test prompt with no project material. It can use model quota. The result goes to `~/.council/config.json`.

If a saved guest stops working (signed out, plan lapsed), the round fails with the CLI's own error. The host tells you and offers to re-check or to use another seat. It never switches guests silently.

## Two runners, two jobs

| Runner | Used for | Its verdict |
|---|---|---|
| `scripts/ask.py` | Anything free-form: an Ask, a Back and forth, an own version, a Hand-off into a folder of the guest's own | An optional last line `VERDICT: APPROVED` or `VERDICT: REVISE`. A convenience only. Never called an approval. |
| `scripts/runner.py` | Anything bound to a plan file: the formal plan review, a delegated build in a clean checkout, the final inspection | A validated structured review: `verdict` (`APPROVED`, `REVISE` or `BLOCKED`), `summary`, `findings` (id, severity high/medium/low, path, evidence, fix), `coverage`, `limitations` |

The other two scripts serve the viewer: `watch.py` (the local web viewer) and `challenge.py` (the "Challenge this" button).

### What `ask.py` does in one round

1. Resolves the seat: named seat, then saved guest, then the automatic guest.
2. Makes a run folder, by default `~/.council/runs/<YYYYMMDD>/<HHMMSS>-<seat>-<label>-<4 hex>/`, and takes a lock file so that only one round runs at a time per conversation.
3. Runs every refusal check before it creates anything. Examples: the run folder and the write folder must not overlap; `--own` and `--locked` cannot go together; `--image` works only for `codex`; a project with its own `.codex/config.toml` is refused for the `codex` seat.
4. Starts the guest CLI with flags that set its limits, and sets `COUNCIL_GUEST=1` in its environment. If a guest's own copy of Council sees that variable, it refuses to call further guests.
5. Saves the brief, the answer, the event stream and stderr as `r<N>-brief.md`, `r<N>-answer.md`, `r<N>-events.jsonl`, `r<N>-stderr.log`, and adds a round entry to `meta.json`.
6. Prints one line of JSON. `ok: true` means a real answer is in the file named by `answer`. Nothing is retried.

A follow-up round passes `--run-dir <that folder>`. The guest CLI resumes the same session, so the next brief holds only the new message. If the CLI reports a different session id, the result carries a warning, gives no verdict, and the folder cannot be continued.

### What `runner.py` adds

- **Approval bound to the plan text.** An approval records the plan path and its SHA-256. If the plan changes, the approval no longer applies, and `runner.py check` refuses it.
- **Inspection bound to the code.** An inspection records the pre-build commit and a fingerprint of the changes, staged and untracked files included. Later code changes need a new inspection.
- **Resumed session checked.** `--resume` accepts only a successful result from the same provider, mode, repo, plan path, model and effort, and checks that the returned session id matches.
- **Strict validation.** Empty or malformed output, duplicate finding ids, an unknown severity, material findings with `APPROVED`, or missing coverage all make the round fail. An exit code of 0 means a valid completed turn, not approval: the verdict can still be `REVISE` or `BLOCKED`.
- **Clean checkout for delegated builds.** The first delegated build needs a clean git checkout and a pre-build commit.

Default timeouts: `ask.py` 1,500 s per round (180 s for `--check`). `runner.py` 600 s, or 1,500 s for Gemini.

## What a guest can and cannot do

Limits are set with each CLI's own switches, never by asking the guest to behave.

**Read round** (no `--write`): the guest can read the project and search the web. It cannot write. Your connectors and MCP servers are off. Your hooks are off for `codex` and `claude`. Antigravity has no per-run switch for plugin hooks, so the `gemini` seat is not hook-free.

**Write round** (`--write <folder>` or `--write auto`): the guest's file tools write only in that one folder. The result reports one of three setups as `guest_setup`:

| Setup | How you get it | What the guest has |
|---|---|---|
| `standard` | Default | What a build needs, with none of your connectors. For `codex`: a sandboxed shell with network and temp folders. For `claude` and `gemini`: file tools, no shell. |
| `own` | A saved opt-in at setup, or `--own` for one round you authorized | Your own setup for that CLI, connectors and MCP servers included. Connectors act wherever they act, so the folder limit does not cover them. |
| `locked` | `--locked` | File tools only. `codex` keeps its sandboxed shell, with no network and no temp folders. |

`--write auto` makes a new folder under `~/.council/out/`, outside every project. For `gemini` it is the only confined choice, because Antigravity can write anywhere inside a trusted workspace or git repository.

Per-seat strength of the folder boundary, as the seat cards report it (verified live on Windows 11; other platforms by fake-CLI tests only):

| Seat | Read round | Write round, `standard` |
|---|---|---|
| `codex` | Read-only sandbox on every round. Can run read-only commands such as `git log` and `git diff`. | Shell and file tools sandboxed to the folder. Can install, build and test. The strongest boundary. |
| `claude` | Only `Read`, `Glob`, `Grep` and the two web tools. No shell. | `Edit` and `Write` allowed only in the folder. No shell, so no builds or tests. |
| `gemini` | Writes, commands, MCP tools and URL fetches denied by per-run deny rules. Can only open files by full path. Web search stays on. | File tools only, and only when the folder is outside every project. |

In every round, a guest never commits, pushes, posts, sends or deletes. Those stay with the host and with what you authorized. Copying a guest's work into your project is a separate step that needs your yes, unless you already said to put it in.

`--allow <item>` turns on one extra that is off by default, such as `shell`, `project-writes`, `images` or `web`. Each needs your OK in the conversation. The seat cards say what each one opens up.

## How the three CLIs communicate

The three CLIs never talk to each other directly. Every message goes from the host, through a runner script, to one guest CLI, and back to the host. Two guests never exchange messages. If guest B must see guest A's objection, the host copies that objection into B's next brief.

![The host CLI sends a brief to ask.py or runner.py, which starts one guest CLI per round. The three guest CLIs have no channel between them.](img/cli-hub.svg)

The host is itself one of the three CLIs (for example Claude Code). It calls the runner with its shell tool, the same way it runs any other command.

### The path of one round

1. The host writes the brief to a file.
2. The runner starts the guest CLI as a child process, in headless (non-interactive) mode, with limits set by flags.
3. The runner sends the brief. Each CLI takes it in a different way, shown in the table below.
4. The guest CLI writes an event stream. The runner saves it as `r<N>-events.jsonl`, and saves the final answer as `r<N>-answer.md`.
5. The runner prints one JSON line to the host. The line names the answer file and gives `ok`, `can_continue`, `warning` and `user_notes`.
6. The host reads the answer file and checks the claims.

### How each CLI is called (from `ask.py`)

![How the brief goes in and the answer comes back for each of the three CLIs](img/cli-transport.svg)

| Seat | Command `ask.py` starts | How the brief goes in | How the answer comes back | How a follow-up resumes |
|---|---|---|---|---|
| `codex` | `codex exec ... --json -o <r<N>-answer.md> -` | Standard input (the final `-`) | Codex writes the last message to the answer file (`-o`). The `--json` events go to `r<N>-events.jsonl`. | `codex exec resume <session id>` |
| `claude` | `claude -p --output-format json --settings <per-round file> ...` | Standard input | One JSON object. `ask.py` takes its `result` field and writes it to the answer file. | `--resume <session id>` |
| `gemini` | `agy -p <pointer> --output-format stream-json --settings <per-round file> ...` | `agy` takes no prompt on standard input, and a long command line breaks on Windows at about 32,000 characters. So `-p` holds a short instruction that points to the brief file, and the guest reads that file. | A stream of JSON events. `ask.py` collects the final text and writes it to the answer file. | `--conversation <session id>` |

The session id comes from the guest CLI's own output in round 1. `ask.py` stores it in `meta.json`. If the CLI reports a different session id on a follow-up, the round gives no verdict and the run folder cannot continue.

`runner.py` uses the same pattern for the Loop, with different flags. Its artifact folder holds `prompt.txt` (what was sent), `command.json` (the exact command), `stdout.txt`, `stderr.txt` and `result.json`.

### The four channels, and what each one carries

![One Loop as swimlanes: every message starts or ends at the host; the reviewer and the inspector never exchange a message](img/loop-lanes.svg)

The diagram shows one Loop with the line-up "Claude Code hosts, Gemini reviews, Codex inspects". Every arrow starts or ends at the host.

| Channel | From → to | What it carries |
|---|---|---|
| Brief file and CLI process | Host → one guest | The only way a guest receives anything |
| Answer file, event stream, JSON line | One guest → host | The only way a guest's output comes back |
| Plan, feedback and log files (`PLAN.md`, `--feedback`, `PLAN-REVIEW-LOG.md`) | Host → reviewer, builder or inspector in the Loop | The plan text, the host's dispositions of earlier findings, and the fix list. Only the host writes these files. |
| Room folder (`~/.council/rooms/<id>/`) | Runners and host → viewer; viewer → host | What you see in Council Live, and the notes you leave. Guests never read the room. |

### Why no guest-to-guest channel

- **Blind opinions.** A guest that sees another guest's answer tends to agree with it. The host decides what each guest sees.
- **One decision maker.** The host checks every claim against the files. A direct exchange between guests would skip that check.
- **No chains.** Each runner sets `COUNCIL_GUEST=1` in every guest process. A guest's own copy of `ask.py` then refuses to run, and its copy of `runner.py` refuses `review`, `build` and `inspect`. So a guest cannot start a guest of its own.

## The room and Council Live

A **room** is one task: every guest conversation for it, the host's own messages, and the notes you leave. The host adds `--room <id>` to each call. `watch.py` shows the room as one chat in your browser, on `127.0.0.1`, first trying port 5879.

- The host posts its own messages with `ask.py --room <id> --host <host> --say <file>`. No guest is called.
- You can leave a note. It goes to the room's inbox. The host collects it in the `user_notes` field of the next result, or with `ask.py --room <id> --notes`. Each note is handed over once. A note never starts a model or interrupts a running round.
- **Challenge this** asks one more reviewer for a single read-only assessment of a message. It prefers a family that has not taken part. The reviewer sees the selected message (up to 4,000 characters) and up to 10 earlier public messages (12,000 characters total). Host-only notes, tool logs and raw Loop plans and diffs are left out. The answer is advice only: it never approves a plan or replaces an inspection.
- `python skills/council/scripts/watch.py --demo` plays a scripted room with no model calls.

The room is a view for you. It is never a channel between guests.

## How it all fits together

Here is one Ask from start to end, with Claude Code as host and Gemini saved as the default guest.

1. You type "have Gemini take a look at this migration plan".
2. Claude Code loads `SKILL.md`, reads `seats/gemini.md`, and writes a blind brief that lists the full path of every file Gemini must read. Gemini cannot search, so the brief also contains any diff it needs.
3. Claude Code runs `ask.py gemini --brief <file> --cwd <project> --host claude` in the background. `ask.py` writes a per-run permission file that denies writes, commands, MCP tools and URL fetches, then starts `agy`.
4. While Gemini reads, Claude Code writes its own review of the plan.
5. `ask.py` prints one JSON line with `ok: true` and the path of `r1-answer.md`.
6. Claude Code reads the answer, checks each file-and-line claim against the real files, and reports agreements, differences, what held, and its recommendation.
7. You say "push back on point two". Claude Code writes only the new message and runs `ask.py --run-dir <same folder> --brief <next file>`. Gemini resumes with its memory of round 1. That is now a Back and forth, capped at 3 rounds.

## Key decisions

- **CLIs, not APIs.** Council reuses the accounts you already have, so it needs no API key. The cost: each CLI version changes flags, so the seat cards record the versions tested live.
- **Limits by flags, not by prompt.** A guest asked politely to stay read-only can still write. So each runner sets the limit with the CLI's own sandbox, tool list or deny rules, and refuses to start when it cannot (for example, when it cannot list Codex MCP servers to switch them off).
- **Blind first round.** A guest that sees the host's answer tends to agree with it, which makes the second opinion worth little.
- **The host decides.** Guests advise. Taking every finding defeats the check as much as ignoring every finding.
- **Approval bound to bytes.** An approval holds only for the exact plan text and the exact code snapshot it saw, so a later edit cannot ride on an old approval.
- **Old names kept.** The plugin is still named `claudex-loop`, and the aliases `claudex-loop`, `codex-review`, `codex-build` and `jury` still work, so existing installs keep updating. `runner.py` errors still start with `claudex-loop:`.
