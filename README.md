<p align="center">
  <img src="assets/banner.svg" alt="AuraMed AI. Touchless Interaction. Sterile Workflow. Intelligent Technology." width="100%">
</p>

**AuraMed AI aims to redefine how surgeons interact with medical imaging systems through touchless AI-powered interfaces.** A standard webcam reads predefined hand gestures, and the CT or MRI viewer responds. Normal gesture interaction is designed to be touchless and to need no specialized gesture hardware. A mouse stays available as a fallback.

> [!IMPORTANT]
> **Current stage: concept.** There is no working MVP, no clinical validation, no partnerships and no regulatory approval. This repository contains product and technical documentation, not software. Everything described below is proposed unless marked otherwise.

[Problem](#the-problem) · [Solution](#the-solution) · [MVP](#mvp-scope) · [Architecture](#proposed-architecture) · [Roadmap](#roadmap) · [Join the project](#who-we-are-looking-for) · [Documentation](#documentation)

## At a glance

| | |
|---|---|
| **What** | A touchless, gesture-based interface for medical image navigation |
| **For whom** | Surgeons and operating-room teams |
| **First version** | Scroll, zoom and rotate CT/MRI images with seven hand gestures |
| **Approach** | Software-first, standard webcam (720p or higher), local processing |
| **Initial markets** | Uzbekistan, Turkey and CIS countries |
| **Looking for** | A technical co-founder in computer vision and medical imaging |

## The problem

Surgeons may need to consult CT and MRI images during a procedure, but keyboards and mice are not sterile. That leaves three imperfect options:

- **Ask someone else.** Directing an assistant step by step can interrupt the workflow.
- **Leave the sterile field.** Touching the workstation means re-sterilizing before returning.
- **Improvise.** Published research describes surgeons operating a mouse through their gown [[1]](#references).

How often this happens, and how much it matters in our target clinics, **requires validation** with medical professionals.

## The solution

AuraMed AI is designed to turn hand movements into image viewer commands.

```mermaid
flowchart LR
    A["Webcam<br/>captures the hand"] --> B["Hand tracking<br/>finds landmarks"]
    B --> C["Gesture recognition<br/>identifies the gesture"]
    C --> D["Command layer<br/>checks and translates"]
    D --> E["Image viewer<br/>responds"]
    E -. "surgeon sees the result" .-> A

    classDef input fill:#2878A5,stroke:#102A43,color:#FFFFFF
    classDef core fill:#102A43,stroke:#36B7AE,color:#FFFFFF
    classDef output fill:#36B7AE,stroke:#102A43,color:#102A43
    class A input
    class B,C,D core
    class E output
```

The command layer is where the proposed safety logic sits. It is designed to reduce accidental commands through gesture confirmation, neutral-state detection and cooldown rules. See [Gesture recognition](docs/04-gesture-recognition.md#command-logic).

### Interface concept

<p align="center">
  <img src="assets/interface-concept.png" alt="Concept screen of AuraMed AI: a synthetic CT slice in the centre, with panels for gesture control status, webcam hand tracking, position in the series and recent events." width="100%">
</p>

> **Concept mockup, not a working product.** The CT image is synthetic and contains no patient data. The hand tracking shown is illustrative.

## MVP scope

The first version is intentionally narrow: gesture-based DICOM navigation, and nothing else.

| Planned for the MVP | Not in the MVP |
|---|---|
| Seven basic hand gestures | AI medical diagnosis |
| Scrolling through CT/MRI slices | Autonomous clinical decision-making |
| Zoom and image rotation | Robotic surgery control |
| Standard webcam, 720p or higher | Voice interaction |
| DICOM integration | Mobile application |
| Local / edge processing | Ultrasound support (later vision) |
| Russian, Uzbek and Turkish interface | |
| Mouse fallback if the system fails | |

Details: [Product requirements](docs/02-product-requirements.md) · [Gesture recognition](docs/04-gesture-recognition.md)

## Proposed architecture

All processing is planned to run inside the clinic, so imaging data does not need to leave it.

```mermaid
flowchart TB
    CAM["Standard webcam"]

    subgraph CLINIC["Clinic network"]
        direction TB
        subgraph EDGE["Local workstation or edge device"]
            direction LR
            CAP["Video capture<br/>OpenCV"] --> LM["Hand landmarks<br/>MediaPipe"]
            LM --> GR["Gesture<br/>recognition"]
            GR --> CMD["Command layer<br/>and safety checks"]
            CMD --> VIEW["Image viewer<br/>not selected yet"]
            MOUSE["Mouse fallback"] --> VIEW
            LOAD["Image loading<br/>HTTP client + pydicom"] --> VIEW
        end
        PACS[("DICOM server<br/>Orthanc")] -- "DICOM files, read-only" --> LOAD
    end

    CAM --> CAP

    classDef input fill:#2878A5,stroke:#102A43,color:#FFFFFF
    classDef core fill:#102A43,stroke:#36B7AE,color:#FFFFFF
    classDef output fill:#36B7AE,stroke:#102A43,color:#102A43
    class CAM,MOUSE,PACS input
    class CAP,LM,GR,CMD,LOAD core
    class VIEW output
    style CLINIC fill:transparent,stroke:#2878A5
    style EDGE fill:transparent,stroke:#36B7AE
```

> [!WARNING]
> **The image viewer is a critical unresolved decision.** Whether to build, extend or control an existing viewer affects most of the design, including how images are loaded. The diagram shows one possible arrangement. See [Decision D1](docs/03-technical-architecture.md#d1-the-image-viewer).

### Technology stack

| Component | Proposed technology | Status |
|---|---|---|
| Video processing | OpenCV | Proposed |
| Hand tracking | MediaPipe (current Tasks API) | Proposed |
| Gesture recognition | Computer vision on hand landmarks | Proposed |
| Image viewer | TBD | [Unresolved](docs/03-technical-architecture.md#d1-the-image-viewer) |
| DICOM file parsing | pydicom | Proposed |
| DICOM server | Orthanc | Proposed |
| Deployment | Local clinic server or edge device | Proposed |
| Operating system | Windows 10/11 | Proposed, [under review](docs/03-technical-architecture.md#open-decisions) |

Details: [Technical architecture](docs/03-technical-architecture.md) · [DICOM integration](docs/05-dicom-integration.md)

## Market focus

We plan to start with private hospitals, surgical centres, clinics that already use digital imaging, and medical education institutions in Uzbekistan, Turkey and CIS countries. These are target segments, not existing customers.

Touchless image control is **not a new idea**. Commercial products and research prototypes exist, including some that use an ordinary webcam. AuraMed AI is exploring a specific combination: software-first deployment, local processing, and Russian, Uzbek and Turkish localization. Whether that combination is a real advantage requires validation.

Details: [Market and competitive landscape](docs/06-market-and-competition.md)

## Roadmap

```mermaid
flowchart LR
    NOW["<b>First priorities</b><br/>1. Refine the concept<br/>2. Validate the problem<br/>3. Find a technical co-founder"]
    NEXT["<b>Then</b><br/>4. Define the architecture<br/>5. Build a prototype"]
    LATER["<b>Later</b><br/>6. Test in a simulated OR<br/>7. Explore pilots and regulation"]
    NOW --> NEXT --> LATER

    classDef now fill:#36B7AE,stroke:#102A43,color:#102A43
    classDef next fill:#2878A5,stroke:#102A43,color:#FFFFFF
    classDef later fill:#102A43,stroke:#2878A5,color:#FFFFFF
    class NOW now
    class NEXT next
    class LATER later
```

This is a proposed sequence, not a record of progress. Each phase has exit criteria, and dates are TBD: [Product roadmap](docs/08-roadmap.md)

## Who we are looking for

**Founder: Shaxzodaxon Erkinova.** Finance student at Westminster International University in Tashkent. Focus: product vision, research and business strategy.

| Role | What you would bring |
|---|---|
| **Technical co-founder** | Python, computer vision, MediaPipe, OpenCV, software architecture and AI engineering. Medical imaging / DICOM experience is a strong plus. |
| **Medical advisors and practising surgeons** | Honest feedback on whether this problem matters, and on how gestures could fit real operating-room practice. |

The technical co-founder would shape the architecture from the start. The [open technical decisions](docs/03-technical-architecture.md#open-decisions) are a good place to begin.

**Get in touch:** [open an issue](https://github.com/shaxzodawiut/auramed-ai/issues/new) with a short introduction. Please do not post patient data or medical images.

## Documentation

| Document | What it answers |
|---|---|
| [1. Product overview](docs/01-product-overview.md) | What is the problem, the solution and the business concept? |
| [2. Product requirements](docs/02-product-requirements.md) | What must the MVP do, and what is out of scope? |
| [3. Technical architecture](docs/03-technical-architecture.md) | How could the system be built, and what is undecided? |
| [4. Gesture recognition](docs/04-gesture-recognition.md) | Which gestures, and how do we avoid accidental commands? |
| [5. DICOM integration](docs/05-dicom-integration.md) | How would images reach the viewer? |
| [6. Market and competitive landscape](docs/06-market-and-competition.md) | Who is it for, and what already exists? |
| [7. Risks and validation](docs/07-risks-and-validation.md) | What could prove us wrong, and how will we test it? |
| [8. Product roadmap](docs/08-roadmap.md) | What happens next, and when is a phase finished? |

**Status labels used throughout:** `Proposed` = intended design, not built · `Requires validation` = an assumption we have not tested · `TBD` = not decided yet

## References

1. O'Hara K. et al. *Touchless Interaction in Surgery.* Communications of the ACM, 2014. [doi:10.1145/2541883.2541899](https://doi.org/10.1145/2541883.2541899)

More sources are listed in [Market and competitive landscape](docs/06-market-and-competition.md#sources).

---

<sub>AuraMed AI is a concept-stage project. It is not a medical device, is not intended for diagnosis or treatment, and must not be used in patient care.</sub>
