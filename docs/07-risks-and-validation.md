# 7. Risks and validation

[Back to README](../README.md) · Previous: [Market and competitive landscape](06-market-and-competition.md) · Next: [Product roadmap](08-roadmap.md)

> **Status:** validation plan. No results are available yet.

## The assumptions that matter most

If any of these is wrong, the product has to change. They are ordered by what should be tested first.

| # | Assumption | How to test it | What would prove us wrong |
|---|---|---|---|
| A1 | Image access during surgery is a problem worth solving | Interviews with surgeons | Surgeons rank other problems clearly higher, or say assistants handle it well |
| A2 | Surgeons would accept gesture control | Interviews, then a clickable demo | They prefer voice, a foot pedal or a sterile-covered device |
| A3 | A standard webcam works in operating-room conditions | Prototype test with gloves and surgical lighting | Recognition fails under realistic conditions |
| A4 | Accidental commands can be kept rare | Prototype test during normal hand movement and conversation | False activations above a limit set in advance |
| A5 | Clinics would pay | Conversations with clinic management | No budget owner, or a price below cost |

## Main risks

| Risk | Type | Possible impact | Proposed response |
|---|---|---|---|
| The problem is not a priority for surgeons | Product | High | Test A1 before writing code |
| Gesture and display errors during use | Safety | High | See [Safety risks](#safety-risks) |
| Image viewer not selected | Technical | High | Resolve [Decision D1](03-technical-architecture.md#d1-the-image-viewer) before building a prototype |
| Gloves, lighting and occlusion reduce accuracy | Technical | High | Early tests in realistic conditions |
| Regulatory classification | Regulatory | High | Specialist advice before any clinical use |
| Exposure of patient data | Privacy | High | Local processing, no stored video, anonymized data in development |
| Existing products and research | Market | Medium | Focus on underserved markets, verify differentiation |
| No technical co-founder | Team | High | Proposed early priority |
| Open-source licence obligations | Legal | Medium | Legal review before commercial release |

Impact ratings are an initial judgement, not measured values.

## Safety risks

> **Every measure below is proposed.** None has been implemented or tested, and none should be read as evidence that the system is safe. AuraMed AI is not ready for use in patient care.

| Risk | How it could happen | Possible consequence | Proposed measure | Proposed test |
|---|---|---|---|---|
| **Accidental commands** | A natural movement or conversation gesture looks like a command | The image changes unexpectedly and distracts the team, or the wrong slice is viewed | Separate on and off gestures, hold time, one command per gesture, neutral hand and cooldown before the next, visible status | Count unwanted commands during normal movement and conversation |
| **Incorrect image orientation** | Orientation data is missing or misread, or markers are not updated after rotation | Left and right, or front and back, could be confused | Markers taken from metadata and updated after each rotation, warning if data is missing | Compare with a reference viewer, using datasets with known orientation |
| **Wrong or missing slice** | Slices are sorted incorrectly, or the series is incomplete | Scrolling gives a misleading picture | Sort by position in the patient, check completeness, show the slice number | Datasets that are shuffled or have slices removed |
| **Tracking loss** | Occlusion, lighting, gloves, fast movement or the hand leaving the view | A command is missed, or a held gesture is read as a new one when tracking returns | Never treat tracking loss as a release, discard unconfirmed gestures, require a new stable neutral hand, switch off after a time limit | Cover, remove and return the hand at each stage, including while a gesture is held |
| **Several people in view** | A colleague's hand enters the camera frame | Another person controls the image without intending to | Send no commands while more than one hand is visible, then require one stable neutral hand | Two or more people in view, including crossing hands |
| **Command interruption** | A camera, software or viewer failure, or the mouse is used mid-command | The team is unsure whether the image changed | No automatic resend, no queue, display of the actual state, mouse priority | Disconnect the camera and stop each component during use |

**Remaining risk.** These measures cannot remove every hazard. For example, one other person's hand could be the *only* hand in view, and the system would not know it is not the surgeon's. A structured risk assessment by qualified specialists would be needed before any clinical use.

The behaviour itself is defined in [Gesture recognition](04-gesture-recognition.md#command-logic) and [DICOM integration](05-dicom-integration.md#points-that-need-care).

## Validation plan

```mermaid
flowchart LR
    I["Interviews<br/>Is the problem real?"] --> L["Lab prototype<br/>Does it work?"]
    L --> S["Simulated OR<br/>Is it usable?"]
    S --> C["Clinical pilot<br/>Only after specialist<br/>and ethics review"]
    I -. "no" .-> R["Rethink the<br/>product direction"]
    L -. "no" .-> R
    S -. "no" .-> R

    classDef step fill:#2878A5,stroke:#102A43,color:#FFFFFF
    classDef last fill:#102A43,stroke:#36B7AE,color:#FFFFFF
    classDef back fill:#F4F8FB,stroke:#2878A5,color:#102A43
    class I,L,S step
    class C last
    class R back
```

A clinical pilot would require a risk assessment, ethics approval, a clinic agreement and regulatory advice. None of these is in place.

## Interview questions for surgeons

Ask about real experience before showing the idea. People tend to be polite about a concept once they have seen it.

1. Tell me about the last time you needed to look at an image during an operation.
2. Who controlled the computer, and how did it go?
3. How often does this happen?
4. What have you tried in order to make it easier?
5. What frustrates you most in the operating room, including things unrelated to images?

## Regulatory position

- AuraMed AI has **no** regulatory approval in any country.
- Requirements in Uzbekistan, Turkey and CIS countries: TBD, requires specialist advice.
- Rules depend on the product's intended use and differ by country. A classification given to another product cannot be assumed to apply here.
