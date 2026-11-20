# Figma Best Practices

A short design guide for Codex when working in Figma. It covers the decisions that make a file easier for the next designer to use.

- Name layers by what they do, and give equivalent component properties the same names.
- Keep the component API simple, with useful variants, properties, and one slot for mutually exclusive content.
- Show complete main components without hidden layers and use the project's design system for typography, colors, and effects.
- Build layouts that respond to width, longer text, and optional content, and keep the canvas orderly.
- Keep shared data consistent and check the result on real screens.
- Save and restore existing screens when component structures change, then verify them before marking the work Dev Ready.

The rules are in [SKILL.md](SKILL.md). [Content consistency](references/content.md) covers repeated content and demo data. [Component preparation](references/dev-ready.md) is the checklist for preparing components for development without losing existing screen content.

## Use it

Place the repository in your user skills directory as `fgm-skill`. Invoke it with `$fgm-skill` or let Codex select it automatically. For a team-wide default, add an instruction to your project guidance to apply `fgm-skill` alongside `figma-use`. The technical Figma skill covers how to use the tools.
