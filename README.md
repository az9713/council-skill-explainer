# Council skill explainer

Plain-language docs that explain how the **Council** skill works. Council lets the agent you talk to (Claude Code, Codex or Antigravity) call an agent from a different model family for a second opinion, a back and forth, a build, or a full plan, review, build and inspection loop.

These are unofficial docs. They were written by reading the source of the Council repository.

- **Council repository:** [github.com/chaseai-yt/council](https://github.com/chaseai-yt/council)
- **Video:** [Stop Using One AI at a Time (Do This Instead)](https://www.youtube.com/watch?v=40fRFV6Yu4A&t=5s), Chase AI

## Read the docs as a live web page

**[az9713.github.io/council-skill-explainer](https://az9713.github.io/council-skill-explainer/)**

[![The docs home page](assets/index-preview.png)](https://az9713.github.io/council-skill-explainer/)

| Page | Live page | Markdown source |
|---|---|---|
| Docs home | [index.html](https://az9713.github.io/council-skill-explainer/) | [docs/index.md](docs/index.md) |
| How Council works | [how-council-works.html](https://az9713.github.io/council-skill-explainer/concepts/how-council-works.html) | [docs/concepts/how-council-works.md](docs/concepts/how-council-works.md) |
| Quickstart | [quickstart.html](https://az9713.github.io/council-skill-explainer/getting-started/quickstart.html) | [docs/getting-started/quickstart.md](docs/getting-started/quickstart.md) |
| Files and state | [files-and-state.html](https://az9713.github.io/council-skill-explainer/reference/files-and-state.html) | [docs/reference/files-and-state.md](docs/reference/files-and-state.md) |

## What the docs cover

- **How Council works:** host and guest, the four levels (Ask, Back and forth, Hand-off, Loop), how a guest is picked, the two runners (`ask.py` and `runner.py`), the limits on a guest, Council Live, and how the three CLIs communicate (they never talk directly; every message goes through the host), and what an approval is tied to.
- **Quickstart:** install, check which guests you have with a command that sends no prompt, and run a first Ask.
- **Files and state:** the `~/.council/` folder, run and room folders, every `config.json` key, every field of the JSON line `ask.py` prints, and the options of `ask.py`, `runner.py` and `watch.py`.

## How this site is built

The `.md` files in `docs/` are the source. Each `.html` file beside them is generated from the `.md` file. GitHub Pages serves the `docs/` folder of the `main` branch. `docs/.nojekyll` stops Jekyll from building the `.md` files a second time.

Facts about the Council code are as of 2026-12-16. Council changes often, so check the Council repository for newer behavior.
