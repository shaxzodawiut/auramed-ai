# 1. Product overview

[Back to README](../README.md) · Next: [Product requirements](02-product-requirements.md)

> **Status:** concept stage. No working MVP, clinical validation, partnerships or regulatory approval.

## Vision

Making surgical interaction with medical technology touchless, intuitive and accessible.

## Problem

During a procedure a surgeon may need to look through CT or MRI images. The usual controls, a keyboard and a mouse, are outside the sterile field.

```mermaid
flowchart TD
    N["Surgeon needs another image or view"] --> Q{"How to control the viewer?"}
    Q --> A["Ask an assistant"]
    Q --> B["Leave the sterile field"]
    Q --> C["Improvised workaround"]
    A --> A1["Workflow may be interrupted"]
    B --> B1["Must re-sterilize to return"]
    C --> C1["Possible sterility risk"]

    classDef need fill:#102A43,stroke:#36B7AE,color:#FFFFFF
    classDef option fill:#2878A5,stroke:#102A43,color:#FFFFFF
    classDef effect fill:#F4F8FB,stroke:#2878A5,color:#102A43
    class N,Q need
    class A,B,C option
    class A1,B1,C1 effect
```

**What published research supports.** Reviews describe surgeons relying on staff outside the sterile field to operate imaging systems, or leaving the sterile area themselves ([Liu et al., 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11526558/)).

**What we do not know yet.** How often this happens in our target clinics, how much time it costs, and how it ranks against other problems surgeons have. All three require validation. See [Risks and validation](07-risks-and-validation.md).

## Solution

A software layer between the surgeon and the medical image viewer:

1. A standard webcam captures the surgeon's hand movements.
2. Computer vision detects hand landmarks.
3. A recognition system interprets predefined gestures.
4. The interface translates gestures into commands.
5. The viewer responds: it scrolls, zooms or rotates the image.

AuraMed AI is designed to control how images are *displayed*. It does not interpret them, suggest diagnoses or make clinical decisions.

## Who it is for

| Group | Interest in the product |
|---|---|
| Surgeons | Direct control of images without touching a device |
| Operating-room staff | Fewer requests to operate the workstation |
| Clinic management | Deployment on ordinary hardware |
| Clinic IT | Data that stays inside the clinic network |
| Medical education institutions | Teaching and simulation use |

These are expected interests, not confirmed needs. All require validation.

## Design principles

- **Software first.** Use a standard webcam rather than specialized gesture hardware.
- **Local by default.** Reduce the need to send sensitive imaging data outside the clinic.
- **Local languages.** Russian, Uzbek and Turkish from the first version.
- **Plan for failure.** Mouse control should stay available if gesture control stops.
- **Narrow scope.** Do image navigation well before adding anything else.

## Business concept

> These are preliminary working assumptions. They are not validated prices or commercial offers.

| Revenue stream | Working assumption |
|---|---|
| SaaS subscription | $200-400 per operating room per month |
| Implementation and calibration | $500-1,000, one-time |
| Technical support and maintenance | TBD |

Open questions: who holds the budget in a private clinic, whether clinics prefer a subscription or a one-time licence, and whether the price is acceptable in each target market.
