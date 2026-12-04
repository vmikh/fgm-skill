# Component preparation

## Design the API

- Keep the fewest meaningful variants without adding unnecessary nesting. Prefer a clear flat component to an abstraction that only reduces the matrix.
- Use a variant or one swappable slot for mutually exclusive parts. Independent toggles should describe valid combinations.
- Start with the fullest useful component. Keep every layer visible in main components, including nested defaults. Use Boolean properties to hide optional content in instances; remove obsolete layers.
- Expose editable text through text properties. Expose nested instances through swaps and the properties designers actually need.
- Use the same names and values for equivalent components, layers, and properties. Match the project's vocabulary.
- Build the main component as it will be used. Allow content, state, swaps, and intended outer sizing in instances; keep internal layout in the main component. Give genuine layout differences an explicit API.
- Keep colors in main components. Use declared properties or variants for appearance; remove direct text, fill, stroke, and gradient color overrides from screens. Keep approved temporary exceptions in project rules.
- Use Hug text height and Hug or Fill text width. Prefer line limits and ellipsis to fixed text bounds.
- Keep instances linked. Test long content, optional parts, and narrow and wide widths.

## Use the design system

- Bind all typography, UI colors, and effects to the approved design system's variables and shared styles. Verify the source collection and theme mode, not just the resolved value.
- Reuse compatible tokens. Do not disguise a raw value as compliance by creating an unrelated local token.
- If a required token is missing, record the gap and resolve it in the authorized design system before marking the family ready.
- Keep image and illustration pixels intact; apply token rules to their UI containers and treatments.

## Migrate safely

1. Inventory the family, its dependencies, and every affected instance, including hidden and cross-page uses.
2. Save a durable snapshot before structural changes: component identities, selected variants, property values, text and visibility, nested swaps, images, typography, colors, effects, dimensions, and layout overrides.
3. Change one dependent family at a time. Preserve IDs where possible and record an old-to-new map when replacement is necessary.
4. Restore each use from its saved state. Do not reset content to defaults or detach instances to conceal a migration problem.
5. Compare every restored screen with an independent backup. Check visible content, labels, nested library instances, images, icons, visibility, sizing, spacing, and overflow. Explain intentional differences; property counts alone do not establish a match.
   Check color inheritance, including nested and hidden instances. Preserve content and selected states when clearing appearance overrides; do not apply a blanket reset.
6. Remove retired variants and temporary backups from the canvas only after their uses are migrated and verified. Keep the durable snapshot and migration map with the project.

## Finish

Check the component arrangement against the [canvas rules](../SKILL.md#component-canvas), including measured bounds and spacing. Apply the project's Definition of Ready. Report the families changed, verification coverage, and remaining gaps. A partial migration or unresolved token is not Dev Ready.
