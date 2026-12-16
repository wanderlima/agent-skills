# Componentization

Rules for where UI lives and how screens compose components. Customize paths for your repo (`<UI_ROOT>`, `<COMPONENTS_DIR>`).

## Where UI lives

1. Presentational components live under `<UI_ROOT>/<COMPONENTS_DIR>/`. Route or page files assemble screens and avoid large inline JSX.
2. **Shared primitives** (buttons, inputs, typography wrappers) live in a dedicated folder (for example `components/ui/`). They carry no domain-specific names.
3. **Feature components** live in named groups (for example `components/settings/`, `components/checkout/`). Prefer one folder per component with a single entry file.
4. **Dependency direction:** primitives do not import feature modules. Feature modules may import primitives and shared layout, not sibling features — extract shared pieces to a neutral group instead of cross-importing.
5. **No domain logic in primitives.** Data fetching and side effects belong in hooks or screen containers.

## Rule of two

If the same structural markup appears on two screens, extract a component before merging the second use.

## Thin screens

Keep route or page files focused on wiring:

- Move state, effects, and data access into hooks.
- The screen file composes components and passes props.

Set file-size targets in your engineering docs or linter when the repo enforces them.

## Tokens, not literals

Avoid raw color or spacing literals in feature code. Read semantic tokens from the theme layer. Values reused three or more times become tokens. See [theme and tokens](theme-and-tokens.md).

## Accessibility in components

Primitives own role, accessible name, disabled/selected state, minimum touch target, and focus styling. Screens pass labels and handlers. See [accessibility](accessibility.md).

## Web notes

- Prefer the project’s design system or headless primitives over ad hoc HTML styling.
- Co-locate component tests with presentation helpers when the repo uses unit tests for UI.

## Mobile notes (when applicable)

- Use the navigation and screen libraries documented for `<MOBILE_PACKAGE>`.
- Keep platform-specific widgets isolated; share logic through hooks when web and mobile differ.

## Related documentation

- [Theme and tokens](theme-and-tokens.md)
- [Accessibility](accessibility.md)
- [Design review](../design-review.md)