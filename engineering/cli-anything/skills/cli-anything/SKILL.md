---
name: cli-anything
description: "Build a stateful, agent-native CLI harness for any GUI application or software repository using the CLI-Anything 7-phase methodology. Use when the user asks to 'make this software agent-ready', 'generate a CLI for <app>', 'wrap <app> in a command line harness', 'cli-anything', or wants to refine, test, or validate an existing CLI-Anything harness."
license: Apache-2.0
metadata:
  derived_from: "https://github.com/HKUDS/CLI-Anything/tree/main/cli-anything-plugin"
  original_author: "HKUDS and CLI-Anything contributors"
  original_license: Apache-2.0
  upstream_commit: "34f519533bc175d2fe287ab8316b0dd99bb9cc43"
---

# CLI-Anything

Turns a GUI application or source repository into a structured, scriptable CLI that an AI agent can drive. The methodology and reference material come from the upstream CLI-Anything project (HKUDS, Apache-2.0) and are bundled here unmodified.

## Required first step

Read `references/HARNESS.md` before doing anything else. It defines the architecture standards, the 7 phases, and the rules every harness must follow. Do not improvise outside it.

## Workflow

1. Confirm the target. Accept a local source path or a GitHub repository URL.
2. Read `references/HARNESS.md` in full.
3. Run the 7 phases in order as the harness specifies (analyze, design, implement, plan tests, write tests, document, publish).
4. Load a guide from `references/guides/` only when its topic applies.

| Topic | Guide |
|-------|-------|
| Session CLIs with auto-save and `--dry-run` | `references/guides/auto-save-dry-run.md` |
| Filter translation between formats | `references/guides/filter-translation.md` |
| MCP backend harnesses | `references/guides/mcp-backend.md` |
| Preview and trajectory loops | `references/guides/preview-methodology.md` |
| Publishing to PyPI | `references/guides/pypi-publishing.md` |
| Concurrent session safety | `references/guides/session-locking.md` |
| Generating a harness SKILL.md | `references/guides/skill-generation.md` |
| Timecode precision for media tools | `references/guides/timecode-precision.md` |

## Bundled tools

- `scripts/skill_generator.py` extracts CLI metadata from a harness and renders a SKILL.md. Run `python3 scripts/skill_generator.py --help`. It uses only the standard library and takes `assets/SKILL.md.template` as its default template.
- `assets/repl_skin.py` is the unified REPL skin that harnesses copy into their own package. It is a template asset and is not run directly.

## Using existing CLIs instead of building one

Upstream hosts a registry of ready-made harnesses. Check it before building a new one.

```bash
pip install cli-anything-hub
cli-hub search "<keyword>"
cli-hub install <name>
```

## Boundaries

- This skill builds harnesses. It does not contain the generated CLIs for the 70 plus applications in the upstream repository. Install those through the hub.
- Generated harnesses may need the target application installed locally. State that requirement to the user before the test phase.
- Upstream guides mention `preview_bundle.py`. It is not bundled here. Fetch it from the upstream repository if the preview phase needs it.

## Attribution

Derived from HKUDS/CLI-Anything under the Apache License 2.0. See `LICENSE` and `NOTICE` in the plugin root.
