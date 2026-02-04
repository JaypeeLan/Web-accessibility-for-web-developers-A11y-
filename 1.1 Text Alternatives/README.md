# 1.1 Text Alternatives

Provide text alternatives for any non-text content so that it can be changed into other forms people need, such as large print, braille, speech, symbols or simpler language.

## Key Points
- **Context is everything**: Screen readers will read "graphic" if no alt is provided.
- **Alt Text Best Practices**:
    - Describe the *context* or *information* conveyed, not just the image itself.
    - Avoid words like "image" or "picture".
    - Use an empty `alt=""` for decorative images or if adjacent text already describes the image.
- **ARIA**: Use `aria-labelledby` to link an image to nearby descriptive text.
- **Inputs**: Always add labels to image buttons.
- **CAPTCHA**: Provide alternatives (e.g., audio CAPTCHA) or a way to contact a human.

## Exceptions
- **Controls/Input**: Text alternative identifies its purpose.
- **Media**: Text alternative provides descriptive identification.
- **Test**: Text alternative provides descriptive identification.
- **Sensory**: Text alternative provides descriptive identification.
- **Decoration**: Use empty `alt` or implement via CSS.
