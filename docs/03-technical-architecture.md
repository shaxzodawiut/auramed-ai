# 3. Technical architecture

[Back to README](../README.md) · Previous: [Product requirements](02-product-requirements.md) · Next: [Gesture recognition](04-gesture-recognition.md)

> **Status:** proposed architecture. No component has been implemented. The [system diagram](../README.md#proposed-architecture) is in the README.

## Components

| Component | Responsibility | Proposed technology |
|---|---|---|
| Video capture | Read frames from the webcam | OpenCV |
| Hand tracking | Locate hands and their landmarks | MediaPipe Tasks (Hand Landmarker or Gesture Recognizer) |
| Gesture recognition | Turn landmarks into a named gesture | Rules or a trained classifier (TBD) |
| Command layer | Apply the [command logic](04-gesture-recognition.md#command-logic), then issue a command | Python, custom logic |
| Image viewer | Display the images and execute commands | **Unresolved**, see [D1](#d1-the-image-viewer) |
| Image retrieval | Request DICOM files from the server over HTTP | HTTP or DICOMweb client, library TBD |
| DICOM parsing | Read metadata and pixel data from retrieved files | pydicom |
| Image storage | Hold studies and serve them on request | Orthanc |

Retrieval and parsing are separate steps. pydicom reads DICOM files; it does not fetch them from a server. See [DICOM integration](05-dicom-integration.md).

## From gesture to command

```mermaid
sequenceDiagram
    actor S as Surgeon
    participant R as Webcam and recognition
    participant M as Command layer
    participant V as Viewer

    S->>R: Neutral hand, then open palm held
    R->>M: Gesture and confidence
    M->>V: Show "control on"
    S->>R: Relaxes hand, still in view
    R->>M: Neutral hand, confident and stable
    Note over M: Ready for a command
    S->>R: "Next slice" gesture
    R->>M: Gesture and confidence
    alt Confident, stable, one hand visible
        M->>V: Next slice, once
        V-->>S: Image changes
        Note over M: Wait for neutral hand and cooldown
    else Uncertain, lost or several hands
        Note over M: No command, wait for neutral hand
    end
```

Keeping recognition and the command layer separate has a practical benefit: the recognition model can be replaced without touching the safety rules.

## Failure behaviour

All behaviour below is proposed and has not been implemented or tested.

| Situation | Proposed behaviour |
|---|---|
| Uncertain tracking, lost hand or several hands | No command. A new stable neutral hand is needed before the next one. Tracking loss longer than the limit switches gesture control off. Details in [Gesture recognition](04-gesture-recognition.md#what-happens-when) |
| Camera disconnected | Switch gesture control off and show a message |
| Recognition process stops | Switch gesture control off. Viewer and mouse should keep working, which requires them to run independently of recognition |
| Command sent but not confirmed by the viewer | Do not resend automatically. Show that the command was not confirmed |
| Mouse used while gesture control is on | The mouse takes priority and gesture control switches off |
| Image server unavailable | Show an error. Never present an incomplete series as complete |

How far the last three can be achieved depends on the viewer. With an external viewer, AuraMed AI may not be able to confirm that a command worked.

## Data protection

- Imaging data and video are intended to stay on the clinic's own equipment.
- A camera in an operating room can capture staff and patients. Frames should be processed in memory and not stored by default.
- Access control, audit logging and encryption: TBD.
- Applicable data protection law in each target country: requires legal review.

## Open decisions

These are the first questions for a technical co-founder.

| # | Decision | Options | What it affects |
|---|---|---|---|
| **D1** | **How to provide the viewer (critical)** | Build, extend or control an existing viewer | Most of the design, see below |
| D2 | Which MediaPipe task | Hand Landmarker with our own rules, or Gesture Recognizer with built-in or custom gestures | Accuracy, training data |
| D3 | Operating system | Windows 11 only, or Windows 10 as well | Security, clinic hardware |
| D4 | Hardware | Existing workstation, or a dedicated edge device | Cost, performance |
| D5 | Licensing | How Orthanc and other open-source parts are used and distributed | Commercial model |

### D1. The image viewer

**This is unresolved, and it should be decided first.** Until it is, the image-loading design is provisional.

| | A. Build a simple viewer | B. Extend an open-source viewer | C. Control the clinic's existing viewer |
|---|---|---|---|
| **Who retrieves images** | AuraMed AI | Usually the viewer itself | The clinic's viewer |
| **Role of pydicom** | Parses files for display | May not be needed | Not needed for display |
| **Role of Orthanc** | Image source | Possible image source | Possibly none |
| **How commands arrive** | Direct function calls | Viewer's extension interface | An interface offered by the vendor, or simulated mouse and keyboard input |
| **Can a command be confirmed?** | Yes, by design | Depends on the viewer | Often limited |
| **Orientation and slice order** | AuraMed AI is responsible | Mostly the viewer | The viewer |
| **Main drawback** | Most display and safety work | Tied to the viewer's technology and licence | Different integration for each viewer |

These are expected trade-offs, not test results.

**Decisions that depend on D1**

- Programming language and user interface framework
- Whether images are loaded through Orthanc's REST API, DICOMweb or not by us at all
- Whether pydicom is part of the product or only a development tool
- How commands are sent, confirmed and undone
- How mouse fallback works
- How orientation and slice order are checked
- Where the Russian, Uzbek and Turkish interface is implemented
- Licensing, and the questions for a regulatory specialist

The diagrams in this repository show **option A**, because it makes every step visible. That is an illustration, not a choice.

### Notes on the other decisions

- **D2.** The original concept names *MediaPipe Hands*. Google lists it as a [legacy solution](https://github.com/google-ai-edge/mediapipe/blob/master/docs/solutions/hands.md) that was upgraded in March 2023. Current options are the [Hand Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker) and the [Gesture Recognizer](https://developers.google.com/edge/mediapipe/solutions/vision/gesture_recognizer). The Python package (version 1.5.0, checked in December 2026) no longer contains the old `mp.solutions` interface, so older tutorials will not work with it.
- **D3.** Microsoft ended support for Windows 10 on [14 October 2025](https://support.microsoft.com/en-us/windows/windows-10-support-ends-on-october-14-2025-2ca8b313-1946-43d3-b55c-2b95b107f281), including regular security updates. Clinics may still use it, but new deployments would need a clear security plan.
- **D5.** Orthanc is released under the GPLv3, and some of its plugins under the AGPL. The project publishes a [licensing guide](https://orthanc.uclouvain.be/book/faq/licensing.html). Requires legal review before any commercial release.
