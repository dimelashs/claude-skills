---
name: "cs-cli-anything"
description: "/cs:cli-anything — Build a stateful agent-native CLI harness for a GUI application or repository using the CLI-Anything 7-phase methodology."
---

# /cs:cli-anything

**Command:** `/cs:cli-anything <software-path-or-repo>`

Build a complete CLI harness for the target software.

## Arguments

- `<software-path-or-repo>` is required. Use a local source path or a GitHub repository URL.

## Procedure

1. If the argument is missing, ask for it and stop.
2. Load the `cli-anything` skill and read `references/HARNESS.md` in full before any other step.
3. Check whether the CLI-Hub registry already has a harness for the target (`cli-hub search`). If one exists, offer to install it instead of building a new one.
4. Run the 7 phases from HARNESS.md in order. Load guides from `references/guides/` only when their topic applies.
5. Finish with a short digest listing the harness path, test results, and any step that was skipped and why.

## Related

Upstream also ships `refine`, `test`, and `validate` commands. Their methodology is covered by HARNESS.md phases 5 to 7.
