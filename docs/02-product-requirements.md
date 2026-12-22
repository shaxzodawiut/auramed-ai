# 2. Product requirements

[Back to README](../README.md) · Previous: [Product overview](01-product-overview.md) · Next: [Technical architecture](03-technical-architecture.md)

> **Status:** proposed requirements for the initial MVP. Nothing here is implemented.

## Goal of the MVP

Show that a person can navigate a CT or MRI series using hand gestures and a standard webcam, reliably enough to justify testing in a simulated operating room.

## Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | Recognize seven predefined hand gestures from live video | Must |
| F2 | Scroll forward and backward through image slices | Must |
| F3 | Zoom in and out | Must |
| F4 | Rotate the image | Must |
| F5 | Load CT and MRI series in DICOM format | Must |
| F6 | Switch gesture control on and off with two different deliberate gestures | Must |
| F7 | Show whether gesture control is active and which command was recognized | Must |
| F8 | Keep mouse control available at all times | Must |
| F9 | Provide the interface in Russian, Uzbek and Turkish | Must |
| F10 | Send at most one command per gesture, and require a stable neutral hand before the next one | Must |
| F11 | Send no command when tracking is uncertain or more than one hand is visible, and never treat tracking loss as a release | Must |

F6, F7, F10 and F11 add no features. They limit how the navigation commands behave, because published studies report that ordinary movements can be mistaken for commands. The proposed logic is in [Gesture recognition](04-gesture-recognition.md#command-logic).

F5 depends on the [image viewer decision](03-technical-architecture.md#d1-the-image-viewer), which is not yet made.

## Non-functional requirements

| ID | Area | Requirement | Target |
|---|---|---|---|
| N1 | Camera | Standard webcam | 720p or higher |
| N2 | Responsiveness | Delay from gesture to image change | TBD |
| N3 | Accuracy | Share of intended gestures recognized correctly | TBD |
| N4 | Safety | Unintended commands per hour of use | TBD |
| N5 | Conditions | Works with surgical gloves and operating-room lighting | Requires validation |
| N6 | Privacy | Video and imaging data processed locally | Required by design |
| N7 | Privacy | Webcam frames are not stored by default | Proposed |
| N8 | Failure | On error, gesture control stops and the mouse still works | Required by design |
| N9 | Data integrity | Access to stored images is read-only | Required by design |

"Required by design" means the design must include it. It does not mean it has been built or tested.

Targets stay TBD until they are agreed with a technical co-founder and medical advisors. They must be fixed **before** testing, so that results cannot redefine success.

## Out of scope

- AI medical diagnosis
- Autonomous clinical decision-making
- Robotic surgery control
- Voice interaction
- Mobile application
- Ultrasound support, which is part of the wider vision but not the first version

## Example user story

> As a surgeon wearing sterile gloves, I want to move to the next slice of a CT series with a hand gesture, so that I can find the view I need without touching the workstation or directing an assistant.

Acceptance criteria:

- [ ] No command is sent until gesture control is deliberately switched on.
- [ ] The screen shows that control is active.
- [ ] One gesture moves the series by one slice.
- [ ] Holding the gesture does not move it further.
- [ ] Holding the activation gesture does not switch control off again.
- [ ] If tracking is lost, no command is sent, and the next command needs a new stable neutral hand.
- [ ] A gesture held through a brief tracking loss does not send a second command.
- [ ] The mouse works before, during and after gesture control.
