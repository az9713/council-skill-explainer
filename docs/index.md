# Council documentation

Council is a skill that lets the agent you talk to (the **host**) call an agent from a different model family (a **guest**) through that guest's command-line tool. The guest gives a second opinion, argues a point over several rounds, builds something in a folder of its own, or reviews a plan and inspects the finished code.

| Read this | When you want to |
|---|---|
| [How Council works](concepts/how-council-works.md) | Understand the whole system: host and guest, the four levels, the two runners, the limits on a guest, and what an approval means |
| [Quickstart](getting-started/quickstart.md) | Install the skill and run a first Ask |
| [Files and state](reference/files-and-state.md) | Find where Council keeps its config, run folders and rooms, and read the JSON a round prints |
| [Project README](https://github.com/chaseai-yt/council/blob/main/README.md) | Read the author's overview, install commands and controls table |
| [Skill instructions](https://github.com/chaseai-yt/council/blob/main/skills/council/SKILL.md) | Read the exact instructions the host agent follows |
| [Levels](https://github.com/chaseai-yt/council/blob/main/skills/council/levels/loop.md) | Read the step rules for [Back and forth](https://github.com/chaseai-yt/council/blob/main/skills/council/levels/back-and-forth.md), [Hand-off](https://github.com/chaseai-yt/council/blob/main/skills/council/levels/hand-off.md) and [the Loop](https://github.com/chaseai-yt/council/blob/main/skills/council/levels/loop.md) |
| [Seat cards](https://github.com/chaseai-yt/council/blob/main/skills/council/seats/codex.md) | Read what each guest can and cannot do: [Claude](https://github.com/chaseai-yt/council/blob/main/skills/council/seats/claude.md), [Codex](https://github.com/chaseai-yt/council/blob/main/skills/council/seats/codex.md), [Gemini](https://github.com/chaseai-yt/council/blob/main/skills/council/seats/gemini.md) |
| [Plan-bound runner reference](https://github.com/chaseai-yt/council/blob/main/skills/council/references/runtime.md) | Read `runner.py` commands, review limits and compatibility notes, and [build and inspection](https://github.com/chaseai-yt/council/blob/main/skills/council/references/build.md) |
| [Validation record](https://github.com/chaseai-yt/council/blob/main/VALIDATION.md) | See which CLI versions were tested live |

## Keep these docs true

- **Same-change rule.** Change a doc in the same commit as the behavior it describes.
- **What each doc tracks.**
  - `concepts/how-council-works.md` tracks `skills/council/SKILL.md`, `skills/council/levels/*.md` and `skills/council/seats/*.md`.
  - `reference/files-and-state.md` tracks `skills/council/scripts/ask.py` (`work()`, `main()`), `skills/council/scripts/runner.py` (`council_home()`, `join_room()`, `take_notes()`, `seats_report()`, `main()`) and `skills/council/scripts/watch.py` (`--port`).
  - `getting-started/quickstart.md` tracks the "Install" section of `README.md`.
- **Staleness.** CLI versions and "verified live" claims are copied from the seat cards as of 2026-12-16. Check `VALIDATION.md` for newer results.
- **HTML is generated.** Each `.html` file in `docs/` is built from the `.md` file beside it with a Markdown-to-HTML converter. After you change a `.md` file, build the `.html` file again. Do not edit a `.html` file by hand.
