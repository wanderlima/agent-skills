# Design review

Apply this review to changes that affect UI, copy, layout, states, or interaction. Part of [change closeout](../getting-started/change-closeout.md). Skill `design-review` runs this page as a checklist.

## Read before building

For each item you design, implement, or review:

1. Read [design guide](index.md), then the guideline pages that apply (`guidelines/`).
2. Include [accessibility](guidelines/accessibility.md) and [theme and tokens](guidelines/theme-and-tokens.md) when the change touches controls, colors, or appearance.
3. Read the product or feature doc for the area when your repo documents features under `docs/product/`.

Document the user-visible copy locale in your project README or here when decided (for example American English UI copy vs localized strings).

## Verify each applicable requirement

Before closing the item, verify with evidence from code, tests, or a browser or device check:

- Light and dark appearance when the product supports both — semantic tokens, no hardcoded colors outside the theme layer.
- Text and control contrast at 4.5:1 or better for normal text.
- Loading, empty, and error states for changed screens.
- Accessible names, roles, and sufficient touch target size on touch surfaces.
- Reuse shared components before adding a new visual pattern.

### Mobile (when `<MOBILE_PACKAGE>` exists)

- Verify changed flows on a device or emulator when possible.
- Keep Maestro selectors aligned with visible text and accessibility names.

### Web (when a web app exists)

- Verify keyboard focus order and visible focus rings on interactive controls.
- Check responsive layout at least at narrow and wide breakpoints when layout changed.

## Close the item

Mark **OK** only after applicable requirements pass. Cite design pages consulted and what you verified. If no requirement applies, record **Not applicable**. Report gaps as **Needs changes** and blocked checks as **Not verified**. Format: [change closeout](../getting-started/change-closeout.md#report-format).

## Related documentation

- [Design guide](index.md)
- [Componentization](guidelines/componentization.md)
- [Change closeout](../getting-started/change-closeout.md)