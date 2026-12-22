# 4. Gesture recognition

[Back to README](../README.md) · Previous: [Technical architecture](03-technical-architecture.md) · Next: [DICOM integration](05-dicom-integration.md)

> **Status:** proposed design. No model has been trained or tested.

## How it would work

MediaPipe detects **21 landmarks** on each hand: the wrist, the knuckles, the finger joints and the fingertips. Gesture recognition looks at how these points sit relative to each other. A closed fist, for example, brings the fingertips close to the palm.

The recognition step therefore works with a small set of coordinates rather than the full video image.

Recognition only answers "which hand shape is this?", frame by frame. Deciding whether it should become a command is a separate job, described in [Command logic](#command-logic).

## Draft gesture set

The MVP scope calls for seven gestures. This mapping is a **draft for prototyping**. The final set must be chosen with surgeons.

| # | Hand shape | Command |
|---|---|---|
| 1 | Open palm, held | Switch gesture control **on** only |
| 2 | Closed fist, held | Switch gesture control **off** only |
| 3 | Pointing up | Next slice |
| 4 | Victory sign | Previous slice |
| 5 | Thumb up | Zoom in one step |
| 6 | Thumb down | Zoom out one step |
| 7 | Thumb, index and little finger extended | Rotate 90° clockwise |

**Why on and off are different gestures.** If one gesture did both, holding it slightly too long, or a brief recognition error, could switch control on and straight off again, or on when it was meant to be off. With two gestures, repeating either one is harmless: an open palm can never switch control off, and a fist can never switch it on. A fist can also occur naturally, for example when gripping an instrument. If it is misread, control switches off rather than sending a command.

Returning to the original view uses the mouse in this draft.

These shapes match the seven gestures built into the [MediaPipe Gesture Recognizer](https://developers.google.com/edge/mediapipe/solutions/vision/gesture_recognizer), so a first prototype could start without training data. They were not designed for surgery, and several (such as thumb up) also occur in normal conversation.

**Is seven too many?** A 2024 review notes that more gestures increase difficulty and errors, and suggests people can remember about six ([Liu et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC11526558/)). User testing should compare the full set with a smaller one.

## Command logic

> Proposed logic. It has not been implemented or tested, and it cannot guarantee that accidental commands never happen.

Surgeons use their hands constantly, for work and for conversation. Researchers call the resulting problem the "Midas touch": any movement risks becoming a command.

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> On: Neutral hand, then open palm held
    On --> Off: Fist, timeout, long tracking loss or mouse used
    state On {
        [*] --> WaitForNeutral
        WaitForNeutral --> Ready: Stable neutral hand and cooldown over
        Ready --> Confirming: Command gesture seen
        Ready --> WaitForNeutral: Tracking uncertain or several hands
        Confirming --> WaitForNeutral: Stable, send ONE command
        Confirming --> WaitForNeutral: Changed, uncertain or several hands, send NOTHING
    }
```

| State | What the system does |
|---|---|
| **Off** | Reacts only to a held open palm that follows a stable neutral hand |
| **WaitForNeutral** | Ignores all command gestures until a neutral hand has been stable for the required time and any cooldown has passed |
| **Ready** | Waits for a command gesture |
| **Confirming** | Checks that the gesture stays the same and confident for the full hold time |

A held fist switches control off from any state inside **On**, even if several hands are visible. The current state should always be visible on the screen.

### Neutral hand or tracking loss?

These are two different observations and must never be treated as the same thing.

| | Neutral hand | Tracking loss or uncertainty |
|---|---|---|
| **What the system sees** | One hand, detected confidently, relaxed and showing none of the seven gestures | No hand, or a hand or gesture that cannot be recognized confidently |
| **What it proves** | The previous gesture has ended | Nothing. The gesture may still be held |
| **Counts as a release?** | Yes, once it is stable for the neutral time | **Never**, however short or long |

An unrecognized gesture is not automatically a neutral hand. A held gesture can be missed for a few frames because of blur or poor lighting. How to recognize a neutral hand positively, instead of assuming it when no gesture is reported, is TBD and requires validation.

### Rules

1. **Debounce.** A gesture counts only after it has been stable for a minimum hold time. A single video frame never triggers anything.
2. **One command per gesture.** Each confirmed gesture sends exactly one command: one slice, one zoom step or one 90° rotation.
3. **Neutral hand before the next command.** After every command, a stable neutral hand must be seen before any new command is accepted. Lowering the hand out of view is not enough.
4. **Tracking loss resets, it never releases.** If tracking becomes uncertain, any unconfirmed gesture is discarded and the neutral time starts again from zero. A new stable neutral hand is needed before another command.
5. **Cooldown.** A minimum pause follows every command. The neutral hand **and** the cooldown are both required.
6. **No queue.** Gestures made while the system is waiting are discarded, not saved for later.
7. **When in doubt, do nothing.** Uncertain tracking, low confidence, a changing gesture or several visible hands produce no command and cannot switch control on.

| Setting | Value |
|---|---|
| Minimum confidence | TBD |
| Hold time: switch on / switch off / command | TBD |
| Neutral time | TBD |
| Cooldown | TBD |
| Tracking-loss limit | TBD |
| Inactivity timeout | TBD |

### What happens when

| Situation | Proposed behaviour |
|---|---|
| Command gesture held continuously | One command only. Nothing more until a stable neutral hand is seen and the cooldown has passed |
| Same gesture still held after a brief tracking loss | No second command. The loss is not a release, so a stable neutral hand is still needed |
| Open palm still held after switching on | Ignored. Control stays on and waits for a neutral hand |
| Open palm still held after control switches off | Ignored. A neutral hand must come first, so control cannot switch itself back on |
| Fist still held after switching off | Ignored. Only an open palm, after a neutral hand, can switch control on |
| One gesture changes directly into another | No command from the second gesture. A neutral hand is needed in between |
| Tracking lost before the gesture is confirmed | The gesture is discarded. No command, and a neutral hand is needed again |
| Tracking lost while waiting for a neutral hand | The neutral time starts again from zero |
| Tracking lost for longer than the limit | Control switches off |
| Tracking lost just after a command was sent | The command is not repeated or reversed. The viewer shows the current slice and orientation |
| Hand lowered out of view | Treated as tracking loss, because the camera cannot tell the two apart |
| More than one hand visible | No commands. Any unconfirmed gesture is discarded, and one stable neutral hand is needed before the next command |
| Mouse used | The mouse takes priority and gesture control switches off |

**Several hands.** MediaPipe looks for one hand by default. The system should be set to detect at least two, otherwise it would not notice that a second hand is present. MediaPipe reports left or right hand, not *whose* hand it is, so the system cannot identify the surgeon. If another person's hand is the *only* one in view, it could still give commands. Pausing when several hands are visible is the simplest proposed response, but it does not solve this, and it would also react to the surgeon's own second hand. Requires validation.

**The trade-off.** One slice per gesture, with a neutral hand shown in between, is predictable but slow for a series with hundreds of slices. Whether surgeons accept this is an open question. Any faster scrolling method would need its own safety review and is not part of this draft.

## Operating-room constraints

| Constraint | Why it matters | Status |
|---|---|---|
| Sterile zone | Hands should stay in front of the torso, between hips and chest ([O'Hara et al.](https://doi.org/10.1145/2541883.2541899)). Gestures must not require wide or high movements. | Design rule |
| Surgical gloves | Colour and texture differ from bare skin | Requires validation |
| Lighting | Bright lamps and dim rooms can both affect a camera | Requires validation |
| Several people in view | Another person's hand could be read as a command | Requires validation |
| Occlusion | Instruments, drapes or the other hand can hide fingers | Requires validation |
| Hands in use | The surgeon may be holding instruments | Requires validation |

## How it should be evaluated

| Measure | Question it answers |
|---|---|
| Recall per gesture | How often is an intended gesture recognized? |
| Precision per gesture | How often is a recognized gesture the right one? |
| False activations per hour | How often does something happen that nobody asked for? |
| Repeated commands | Does one gesture ever trigger more than one command? |
| Behaviour after tracking loss | Is any command sent before a new neutral hand is seen? |
| Neutral hand detection | How often is a held gesture mistaken for a neutral hand? |
| End-to-end delay | How long from gesture to image change? |
| Task time and errors | Is it better than directing an assistant? |

Accuracy alone is not enough. A system with high accuracy on test images can still be unusable if it reacts to ordinary movement. Test data should come from people who are **not** in the training data.
