# Theme and tokens

Use semantic design tokens for colors, spacing, typography, and radii. Support light and dark palettes when the product offers theme switching.

## Semantic color roles

Define tokens for roles, not one-off hex values in screens:

| Role | Typical tokens |
| ---- | -------------- |
| Canvas and surfaces | `background`, `surface`, `elevated` |
| Text | `text`, `textMuted` |
| Primary actions | `accent`, `onAccent` |
| Destructive actions | `danger`, `onDanger` |
| Borders and dividers | `border` |

Verify contrast for text on surfaces (4.5:1 or better for body text).

## Appearance modes

- Read colors from the theme provider or CSS variables — not hardcoded literals in feature components.
- Test changed screens in both modes when the product ships dark mode.
- Native splash and system chrome should match canvas tokens when the app controls them; token changes that affect native assets may require a new native build (see [change closeout](../../getting-started/change-closeout.md#native-build-notice)).

## Spacing and typography

- Use the shared spacing scale for layout gaps and padding.
- Use type styles (heading, body, caption) from tokens or typography components.

## Related documentation

- [Accessibility](accessibility.md)
- [Componentization](componentization.md)
- [Design guide](../index.md)