# 3.2 Predictable

Make web pages appear and operate in predictable ways.

## Key Points
- **On Focus**: When any user interface component receives focus, it does not initiate a change of context.
- **On Input**: Changing the setting of any user interface component does not automatically cause a change of context unless the user has been advised of the behavior.
- **Consistent Navigation**: Navigational mechanisms that are repeated on multiple web pages within a set of web pages occur in the same relative order.
- **Consistent Identification**: Components that have the same functionality within a set of web pages are identified consistently.
- **Change on Request**: Changes of context are initiated only by user request or a mechanism is available to turn off such changes.
- **Consistent Help**: Help mechanisms occur in the same relative order (WCAG 2.2).

## Tips from Notes
- **Context changes**: Avoid auto-triggering events on focus or input.
- **Navigation**: Keep header/footer consistent across pages.
- **Identification**: Use the same labels/icons for the same actions.
- **External Links**: Warn users if a link opens in a new tab (e.g., using an icon).
