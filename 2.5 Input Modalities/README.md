# 2.5 Input Modalities

Make it easier for users to operate functionality through various inputs beyond keyboard.

## Key Points
- **Pointer Gestures**: All functionality that uses multipoint or path-based gestures for operation can be operated with a single pointer without a path-based gesture (unless essential).
- **Pointer Cancellation**: For functionality that can be operated using a single pointer, at least one of the following is true:
    - **No Down-Event**: The down-event of the pointer is not used to execute any part of the function.
    - **Abort or Undo**: Completion of the function is on the up-event, and a mechanism is available to abort or undo.
- **Label in Name**: For user interface components with labels that include text or images of text, the Accessible Name contains the text that is presented visually.
- **Motion Actuation**: Functionality that can be operated by device motion or user motion can also be operated by user interface components and responding to the motion can be disabled.
- **Target Size (Minimum)**: Targets for pointer inputs must be at least 24 by 24 CSS pixels (WCAG 2.2).
- **Dragging Movements**: Any functionality that uses a dragging movement can also be achieved by a single pointer without dragging (WCAG 2.2).

## Tips from Notes
- **Dragging**: Provide alternatives to drag-and-drop.
- **Click Actions**: Trigger actions on `mouseup` rather than `mousedown` to allow cancellation.
- **Target Size**: Buttons should be large enough to be easily clicked on touch devices.
