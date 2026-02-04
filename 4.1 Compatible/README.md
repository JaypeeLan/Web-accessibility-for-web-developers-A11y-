# 4.1 Compatible

Maximize compatibility with current and future user agents, including assistive technologies.

## Key Points
- **Parsing**: In content implemented using markup languages, elements have complete start and end tags, elements are nested according to their specifications, elements do not contain duplicate attributes, and any IDs are unique. (Note: Deprecated in WCAG 2.2 for HTML, but still good practice).
- **Name, Role, Value**: For all user interface components, the name and role can be programmatically determined; states, properties, and values that can be set by the user can be programmatically set; and notification of changes to these items is available to user agents, including assistive technologies.
- **Status Messages**: In content implemented using markup languages, status messages can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus.

## Tips from Notes
- **Semantic Structure**: Ensure start and end tags are correct and nesting is logical.
- **ARIA Roles**: Use appropriate roles (e.g., `role="status"`, `role="alert"`).
- **Status Messages**: Use ARIA live regions for notifications like "Item added to cart".
