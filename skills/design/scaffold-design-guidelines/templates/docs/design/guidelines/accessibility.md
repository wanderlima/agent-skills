# Accessibility

## Interactive elements

- Use roles and native elements that match behavior (button, link, checkbox, and so on).
- Give every interactive control an accessible name. Icon-only controls need a name that describes the action.
- Expose state that affects interaction (`disabled`, `selected`, `expanded`) to assistive APIs.

## Touch and pointer targets

- Touch targets should meet or exceed the platform minimum (commonly 44×44 pt on mobile) via sizing or hit slop.
- Keyboard users need a visible focus indicator on web.

## Motion and feedback

- Haptics and motion are supplementary; do not rely on vibration or animation alone to convey required information.
- Respect reduced-motion preferences when the platform exposes them.

## Verification

When reviewing a changed flow, use VoiceOver, TalkBack, or keyboard navigation to confirm:

- Controls are reachable in a sensible order.
- Names and states are announced correctly.
- Activation performs the expected action.

## Related documentation

- [Theme and tokens](theme-and-tokens.md)
- [Design review](../design-review.md)