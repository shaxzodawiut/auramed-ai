# 5. DICOM integration

[Back to README](../README.md) · Previous: [Gesture recognition](04-gesture-recognition.md) · Next: [Market and competitive landscape](06-market-and-competition.md)

> **Status:** proposed design. No integration has been built.

## Key terms

| Term | Meaning |
|---|---|
| **DICOM** | The international standard for storing and exchanging medical images |
| **PACS** | The system a clinic uses to store and share those images |
| **Study → Series → Instance** | How DICOM organizes data: one examination → one scan sequence → usually one slice |
| **Orthanc** | An open-source DICOM server that can act as a small PACS |
| **DICOMweb** | The part of the DICOM standard for searching and retrieving images over HTTP |
| **pydicom** | A Python library for reading and writing DICOM files |

## Who does what

| Component | Responsible for | Not responsible for |
|---|---|---|
| **Orthanc** | Receives, stores and serves DICOM files | Gestures, or the AuraMed AI display |
| **Orthanc REST API** | Orthanc's own built-in HTTP interface. Lists studies and series, and returns the original file of an instance | Being a cross-vendor standard |
| **DICOMweb plugin** | An official plugin, separate from the Orthanc core. Adds standard search (QIDO-RS) and retrieval (WADO-RS) | Storage, which stays with the Orthanc core |
| **Retrieval client** | Sends the HTTP requests and receives the files. Part of AuraMed AI, library TBD | Interpreting the images |
| **pydicom** | Parses a file that has **already been retrieved**: metadata and pixel data | Network access. It is not a DICOMweb client, a server or a viewer |
| **Image viewer** ([not selected yet](03-technical-architecture.md#d1-the-image-viewer)) | Displays the images and carries out scroll, zoom and rotate | Deciding whether a gesture becomes a command |

The REST API and DICOMweb are two alternative routes to the same images. Only one is needed. DICOMweb would make it easier to work with servers other than Orthanc.

## Proposed data flow

This flow applies if AuraMed AI provides its own viewer (option A in [Decision D1](03-technical-architecture.md#d1-the-image-viewer)). With another viewer, that viewer may retrieve and parse the images itself, and the retrieval client and pydicom may not be needed for display.

```mermaid
sequenceDiagram
    participant P as Clinic PACS or scanner
    participant O as Orthanc
    participant C as Retrieval client
    participant D as pydicom
    participant V as Viewer

    P->>O: Send copy of a study (DICOM)
    C->>O: Which instances are in this series?
    O-->>C: List of instances
    loop Each instance
        C->>O: Request DICOM file (HTTP GET)
        O-->>C: DICOM file
        C->>D: File contents
        D-->>C: Metadata and pixel data
    end
    Note over C: Sort slices, check orientation and completeness
    C->>V: Ordered images and display metadata
    Note over V: Gestures and mouse change the display only
```

| Step | With the Orthanc REST API | With DICOMweb |
|---|---|---|
| Find instances | `GET /series/{id}` | QIDO-RS search |
| Retrieve a file | `GET /instances/{id}/file` | WADO-RS retrieve |
| Parse | `pydicom.dcmread(...)` | `pydicom.dcmread(...)` on each DICOM part of the response |

pydicom needs NumPy to provide pixel data as an array. The viewer, or a step before it, must also convert stored values into visible brightness.

## Read-only access

The integration is planned as **read-only**. AuraMed AI would never change, delete or send back images.

- Only read requests are used. The DICOMweb upload service (STOW-RS) is not needed.
- Orthanc's REST API can also modify and delete data. Read-only access therefore has to be **enforced** in the server's access settings, not just assumed because the application sends only `GET` requests. The method is TBD.
- Orthanc holds a local **copy**, so the clinic's original PACS is not modified. How long copies are kept and how they are removed is TBD.

## How gestures map to images

| Command | What the viewer does |
|---|---|
| Next / previous slice | Moves by one image in the ordered series |
| Zoom in / out | Changes the display scale by one step |
| Rotate | Rotates the displayed image by 90° clockwise |

All of these change the **display only**, never the stored image.

## Points that need care

- **Slice order.** Slices should be sorted by their position in the patient, calculated from *Image Position (Patient)* and *Image Orientation (Patient)* ([DICOM PS3.3, Image Plane Module](https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.2.html)). File names and instance numbers alone are not reliable enough. A wrong order would make scrolling misleading.
- **Orientation.** Left / right / front / back markers should come from the image metadata and must be updated after every rotation. An image that looks normal but is mirrored or rotated is a safety risk.
- **Missing slices.** If a series is incomplete or its orientation data is missing, the viewer should show a warning rather than guess.
- **Brightness and contrast (windowing).** Surgeons may need to adjust it. It is not in the current MVP scope, so the need should be checked in interviews.
- **Compressed images.** pydicom needs [additional libraries](https://pydicom.github.io/pydicom/stable/guides/user/image_data_handlers.html) to decode most compressed formats. Its documentation does not guarantee their output, so decoded images need separate checks.
- **Patient data.** DICOM files contain personal information. Development must use public or fully anonymized datasets only.

## Development stages

1. Open a local folder of anonymized DICOM files.
2. Load the same files from a local Orthanc server.
3. Test with a clinic-like PACS setup and no real patient data.
4. Connect to a clinic system. This needs a formal agreement, and a security and legal review.

Never commit DICOM files to this repository.

## Official documentation

- [Orthanc REST API](https://orthanc.uclouvain.be/book/users/rest.html)
- [Orthanc DICOMweb plugin](https://orthanc.uclouvain.be/book/plugins/dicomweb.html)
- [pydicom](https://pydicom.github.io/pydicom/stable/)
