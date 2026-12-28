---
name: fgm-skill
description: Apply Figma best practices when building, editing, or reviewing screens, components, variants, and design systems. Use alongside figma-use for component APIs, clear layer names, responsive layout, and consistent content.
---

# Figma Best Practices

Read the project conventions and inspect the current reference. Check the component structure, exposed properties, tokens, and real content before editing. Use the technical Figma skill for tool and API details.

## Names and properties

- **Name the role.** Use names such as `Dialog header`, `Title`, and `Close button`. Use a stable family name for components and describe each layer at its own level.
- **Use one name per meaning.** Match neighboring components when the behavior matches. Use `State` for states, `Size` for scale, `Layout` for arrangement, and specific names such as `Placement` or `Tone` for other choices. Follow the library's casing and value vocabulary.
- **Separate visibility, content, and choice.** Use `Show icon` for a toggle, `Label` for text, and `Leading icon` for a swap. Make values legible in isolation, such as `Layout=Stacked`.
- **Prefer a simple API.** Use properties for text, optional content, and swappable instances. Keep meaningful structural variants when they are easier to use than extra nested components. Do not add a component just to reduce the variant count.
- **Model valid combinations.** The fullest useful component includes only parts that can coexist. Use a variant or one swappable slot for mutually exclusive content, rather than independent visibility toggles.
- **Make every part controllable.** Use Boolean properties for optional layers, text properties for editable copy, and instance swaps with exposed nested properties for reusable children. Keep all layers visible in main components; turn parts off in instances through properties.
- **Show states with instances.** Build state matrices and boards from linked instances. When a state needs a part the component lacks, add it to the main component as a property or variant first; do not keep detached copies.
- **Add parts without changing screens.** Keep a new optional part visible in the main component, turn it off in existing instances in the same change, and confirm their sizes did not change.
- **Model surfaces as variants.** When a component appears on light and dark surfaces with different appearance, add an explicit axis such as `Surface=Dark|Light`. Put a library component on another surface by setting the library's theme mode on that instance, not by recoloring it. Prefer a token that carries the needed transparency to a solid token with paint opacity, and check the result in an instance.
- **Rename in place.** Check usage before changing a component API. Preserve identities and verify selected variants, text, swaps, and visibility on existing instances.

## Component canvas

- **Auto-layout each family.** Use the component set itself as the container; group standalone components in a named Auto Layout frame.
- **Use 20 / 40 spacing.** Default to a 20 px gap and 40 px padding on every side. Wrapped rows also use a 20 px gap. These values belong to the family container; preserve each component's internal layout.
- **Choose the direction by content.** Stack large variants vertically, place a few compact variants horizontally, and wrap larger sets into rows. Keep related options together and preserve a meaningful reading order.
- **Reflow after edits.** Let containers fit their content and constrain width when wrapping needs a row limit. Align neighboring families with consistent gutters and room for titles. Check for overlaps, clipping, out-of-bounds children, and stray components before finishing.

## Scenario canvas

- **Use one horizontal row per direction.** Keep one sport or scenario family on a single row in the main board. In Drafts, use one row per exploration direction, with its alternatives and states ordered left to right.
- **Measure the current reference.** Align screen tops and use a shared left edge for rows. Match the user's actual spacing: the Events example uses 80 px between adjacent screens and larger gaps between scenario groups. Treat those values as a measured reference, not universal UI spacing.
- **Keep related states together.** Place a variant's states next to each other; use a larger, consistent gap before the next variant. Start each new direction below the previous row's tallest content with a clear gutter. Do not wrap a direction merely to fit the board width.
- **Separate selected designs from exploration.** Keep the main board for the user's selected state and Drafts for existing alternatives. Preserve screen sizes, content, component links, and internal layout when organizing the canvas.
- **Stay within the requested work.** Reuse existing headings. Add headings, annotations, wrappers, sections, components, or extra screens only on explicit request. Use meaningful layer names and verify reading order, gaps, board bounds, and absence of overlaps.

## Structure and layout

- **Keep the canvas orderly.** Group related work, align rows, use consistent gaps, and leave room for labels. Check variant and page bounds after changes.

- Reuse components and semantic tokens. Keep instances linked and preserve theme modes. Add a reusable part when the library has a genuine gap.
- **Own layout in the main component.** Instances change content, state, swaps, and intended outer sizing. Keep internal padding, gaps, alignment, and text sizing in the main component. Model a genuine layout difference as an explicit option; do not patch it in each screen.
- **Own colors in the main component.** Select appearance through the component's declared properties and variants. Never recolor text, fills, strokes, or gradients directly in an instance. Add a reusable appearance option when needed; document explicitly approved exceptions in project rules.
- **Let text size itself.** Use Hug height and Hug or Fill width. Fixed text width needs a layout reason; fixed text height is an exceptional choice. Limit lines and apply ellipsis to constrain copy without freezing its height.
- **Let copy wrap.** Text that can grow, such as names, markets, and explanations, fills its parent's width. When switching text from Hug to Fill, set its horizontal alignment explicitly; a hidden center alignment appears once the box widens.
- **Remove single-child wrappers.** A frame needs its own reason: padding, fill, stroke, clipping, effect, or a gap that differs from its parent's. A visibility property is not a reason: it moves to the child. This applies to screens and to the inside of components. Place an instance directly in the content container; when a component takes over padding, delete the frame that used to provide it instead of setting its padding to zero. Before finishing, walk the layer tree of every changed area and remove frames that fail this test: move the child up, transfer the wrapper's visibility property to it, and delete the frame. After moving a layer, reset Fill height to Hug when the new parent hugs, and confirm instance sizes did not change.
- Default to Hug for the height of content and its wrappers. Use Fill when the parent allocates the space, a minimum height when the content may grow, and Fixed only for intentional bounds such as a viewport or icon. Check narrow and wide layouts with long labels, optional content, and relevant states.
- **Build it the way it will be coded.** Put every container with related children in Auto Layout instead of placing siblings by coordinates. A pinned header or footer hugs its content; a scroll area fills the space its parent allocates and clips the overflow.
- **Pin overlays with constraints.** Position a layer absolutely only when it overlays the flow, such as a sheet, backdrop, keyboard, bottom bar, or a button floating over a scrolling row. Set its constraints by meaning: a backdrop stretches with the screen, a sheet stretches from its top offset to the bottom edge, a keyboard or bottom bar sticks to the bottom, a floating button sticks to its edge. Do not leave the default left and top constraints.
- **Verify reflow.** After changing content, a component size, or a variant, check that every parent resized with it. Resize the screen frame once to confirm that pinned layers follow its edges, then restore the size.
- Give equivalent rows, controls, and states the same spacing, typography, and alignment. Keep structure stable when content or state changes.
- Bind typography, UI colors, and effects to the project's approved design system. Use its variables and shared styles, preserve theme modes, and report missing tokens instead of inventing equivalent local values.

## Dev Ready

Read [Component preparation](references/dev-ready.md) before preparing components for development or migrating their structure. Apply the project's Definition of Ready alongside these rules. Do not mark a family ready until its properties, tokens, and dependent screens pass review.

## Content and review

- Use one source for repeated content. Check labels, assets, and values together. For multiple views of the same data, follow [Content consistency](references/content.md).
- Review from the component API down to the screen. Check names, instances, tokens, data, measured dimensions, and overflow. Verify shared changes across representative instances and visually inspect changed states.
- Report what changed, what you verified, and what needs a decision. Keep project-specific rules in project documentation.
