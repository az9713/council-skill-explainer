# Quickstart

Install Council in Claude Code, check which guests you have, and run a first Ask. Time: about 10 minutes, plus the guest's answer time.

## Prerequisites

| Need | Check it with |
|---|---|
| Python 3.10 or later | `python --version` |
| At least one signed-in CLI: `claude`, `codex` or `agy` | `claude --version`, `codex --version`, `agy --version` |
| Two CLIs from different families, for a real outside view | With one CLI only, the guest is a fresh session of the same family |

Council uses the accounts of those CLIs. It needs no API key and no pip packages.

## 1. Install the skill

In Claude Code, add the plugin:

```text
/plugin marketplace add chaseai-yt/council
/plugin install claudex-loop@claudex-loop
```

Keep the name `claudex-loop@claudex-loop`. The plugin kept its old name so that existing installs still update.

For Codex, Antigravity or a manual install, copy the `skills/council` folder into `~/.agents/skills/` (Codex, Antigravity) or `~/.claude/skills/` (Claude Code). On Windows PowerShell, from a clone of the repository:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills", "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force skills\* "$env:USERPROFILE\.agents\skills\"
Copy-Item -Recurse -Force skills\* "$env:USERPROFILE\.claude\skills\"
```

Start a new session so the host loads the skill.

## 2. See which guests you have

This command runs only each CLI's `--version` and its sign-in check (`claude auth status`, `codex login status`, `agy models`). It sends no prompt.

```bash
python skills/council/scripts/runner.py seats --host claude
```

Expected output (a real run on Windows 11, 2026-12-16, with all three CLIs installed and no saved config; trimmed):

```json
{
  "seats": {
    "claude": {"installed": true, "version": "2.1.351 (Claude Code)", "signed_in": true, "works": null},
    "codex":  {"installed": true, "version": "codex-cli 0.162.1", "signed_in": true, "works": null},
    "gemini": {"installed": true, "version": "1.0.0", "signed_in": null, "works": null}
  },
  "default_guest": null,
  "needs_setup": true,
  "suggested_default_guest": "gemini",
  "usable_guests": ["gemini", "codex"],
  "same_family_fallback": false
}
```

How to read it:

- `works: null` means the live connection test has not run yet.
- `signed_in: null` means the sign-in check could not tell. Council still treats the seat as usable.
- `usable_guests` lists seats in the order gemini, codex, claude, without the host's own family.
- `needs_setup: true` means the host will run the connection test once before it picks a guest itself.

## 3. Run the connection test (uses quota)

> **Warning:** This sends a small test prompt to each available CLI. It can use model quota. It sends no project material.

```bash
python skills/council/scripts/ask.py --check --host claude
```

The result goes to `~/.council/config.json`. You can skip this step: when you name a guest ("ask Codex"), Council calls that guest directly.

## 4. Ask for a second opinion

In your Claude Code session, type a plain request:

```text
get Codex's take on why this test is flaky, read-only
```

The host then:

1. Says in one line what it is doing.
2. Writes a blind brief to a file.
3. Runs `ask.py codex --brief <file> --cwd <project> --host claude` in the background.
4. Writes its own answer while Codex works.
5. Checks Codex's claims against the files, and reports agreements, differences, what held, and a recommendation.

## 5. Verify it worked

The report names the guest's answer file. Open the run folder it is in:

```bash
ls ~/.council/runs/
```

Each run folder holds `meta.json`, `r1-brief.md`, `r1-answer.md`, `r1-events.jsonl` and `r1-stderr.log`. See [Files and state](../reference/files-and-state.md) for what each file holds.

## 6. Optional: watch a demo room

```bash
python skills/council/scripts/watch.py --demo
```

This plays a scripted room in your browser on `127.0.0.1`. It makes no model calls.

## If something fails

| Symptom | Cause | Fix |
|---|---|---|
| `ok: false` with the CLI's own sign-in error | The guest CLI is signed out or its plan lapsed | Sign in to that CLI again, then run step 3 again |
| `--host is required` | `runner.py` needs to know which agent you talk to | Pass `--host claude`, `--host codex` or `--host gemini` |
| `.codex/config.toml ... Use another seat for this project` | The project has its own Codex config, which can start MCP servers Council cannot switch off | Use the `claude` or `gemini` seat for this project |
| `this agent was itself called as a council guest` | A guest tried to call another guest (`COUNCIL_GUEST` is set) | Expected. A guest answers its brief itself |
| A Codex error about an unknown flag such as `--disable hooks` | The Codex CLI is older than the one Council expects (0.169.0 was tested) | Upgrade the Codex CLI |

Next: [How Council works](../concepts/how-council-works.md).
