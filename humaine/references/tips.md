# Craft tips

Optional moves. Skip any that fight the strict rules above; the rules win.

## Copy

- **Ban AI vocabulary:** delve, elevate, streamline, seamless, unlock, empower, supercharge, cutting-edge, next-gen, revolutionize, unleash. Say what the thing does.
- **Write like a person talks:** contractions, short sentences, direct verbs. "Set up your account." not "Initiate your onboarding journey."

## Layout

- **Break the grid once:** one overlapping badge, an offset quote, a 35/65 split. Everything else stays on the grid.

## Type

- **Pair a display face with a neutral body face.** Two families max, and still 3 sizes and 2 weights per screen.
- **Tighten display type:** −0.03em tracking, ~1.05 leading on large headings.
- **Monospace for metadata only:** timestamps, versions, tags, IDs.

## Motion

- **No default `ease` or `linear` for interactive motion:** use a spring or `cubic-bezier(0.22, 1, 0.36, 1)`. Linear is still right for constant motion like spinners and marquees, never for an entrance.
