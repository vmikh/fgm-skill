# Figma Best Practices

A short design guide for Codex when working in Figma. It covers the decisions that make a file easier for the next designer to use.

- Name layers by what they do, and give equivalent component properties the same names.
- Keep the component API simple, with useful variants, properties, and one slot for mutually exclusive content.
- Show complete main components without hidden layers and use the project's design system for typography, colors, and effects.
- Own layout in main components, let text size itself, and use instances without internal layout overrides.
- Own colors in main components too. Choose a component option instead of recoloring an instance; keep approved exceptions in project guidance.
- Build layouts that respond to width, longer text, and optional content, and keep the canvas orderly.
- Lay out screens the way they will be coded: Auto Layout containers, Hug by default, Fill for allocated space, and constraints that pin overlays to the right edges.
- Arrange component families in Auto Layout with 20 px gaps and 40 px padding. Choose columns, rows, or wrapping to suit the content, then keep neighboring families aligned as they grow.
- Keep shared data consistent and check the result on real screens.
- Save and restore existing screens when component structures change, then compare every screen with an independent backup before marking the work Dev Ready.

The rules are in [SKILL.md](SKILL.md). [Content consistency](references/content.md) covers repeated content and demo data. [Component preparation](references/dev-ready.md) is the checklist for preparing components for development without losing existing screen content.

## Use it

Place the repository in your user skills directory as `fgm-skill`. Invoke it with `$fgm-skill` or let Codex select it automatically. For a team-wide default, add an instruction to your project guidance to apply `fgm-skill` alongside `figma-use`. The technical Figma skill covers how to use the tools.
