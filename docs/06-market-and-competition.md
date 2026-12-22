# 6. Market and competitive landscape

[Back to README](../README.md) · Previous: [DICOM integration](05-dicom-integration.md) · Next: [Risks and validation](07-risks-and-validation.md)

> **Status:** initial desk research, December 2026. This is not a complete market study.

## Target market

| | Initial focus |
|---|---|
| **Geography** | Uzbekistan, Turkey, CIS countries |
| **Segments** | Private hospitals, surgical centres, clinics with digital imaging, medical education institutions |

These are target segments, not customers or partners.

### What we still need to find out

| Question | Status |
|---|---|
| Number of private hospitals and operating rooms per country | TBD |
| Share of clinics with digital imaging (PACS) in the operating room | TBD |
| Who decides on and pays for this type of software | Requires validation |
| Acceptable price per operating room | Requires validation |
| Market size | TBD, not estimated without reliable data |

## Competitive landscape

Touchless control of medical images has been researched and sold for more than a decade.

| Solution | Type | How it works | What we know |
|---|---|---|---|
| **TIPSO** (NZ Technologies, Canada) | Commercial | Proprietary 3D sensing of hand and finger movements | Reported in 2019 as installed in hospitals in the US and Canada [[1]](#sources) |
| **GestSure** (Canada) | Commercial | Originally built on Microsoft Kinect | Tested at Sunnybrook Hospital and sold to users in the US by 2014 [[2]](#sources)[[3]](#sources). Current status not verified. |
| **Dr.aeroTAP** | Software | Works with ordinary USB webcams | Described in a 2024 review [[4]](#sources). Availability not verified. |
| **Bockhacker et al., 2020** | Research | 720p USB camera, neural network, DICOM viewer | Eight physicians in a simulated operating room, average usability score 80.25 / 100 [[5]](#sources) |
| **Lin et al., 2026** | Research | RGB webcam with MediaPipe Hands | Technical test with three people, not yet evaluated with surgeons [[6]](#sources) |
| **Asking an assistant** | Current practice | Verbal instructions | Free, familiar, and the real alternative to beat |

## What this means for AuraMed AI

**The approach is feasible in principle.** Similar systems have been built with a webcam and standard hardware.

**A webcam alone is not a differentiator.** Others already use one, including with the same hand-tracking library we propose.

**Adoption is the open question.** The 2024 review concludes that no technology in this field is mature enough for wide adoption, and that most systems were tested only in simulation [[4]](#sources). We need to understand why before building.

| Potential differentiator | Assessment |
|---|---|
| Standard webcam instead of special hardware | Useful against sensor-based products, but not unique |
| Local processing | Useful, but not confirmed as unique |
| Russian, Uzbek and Turkish localization | Not found in the solutions reviewed here. Requires a dedicated search. |
| Focus on Uzbekistan, Turkey and CIS clinics | Possible positioning. Requires validation. |
| Lower cost of deployment | Requires price comparison |

## Next research steps

1. Verify the current status and pricing of commercial products.
2. Search for local and regional competitors in Russian, Uzbek and Turkish.
3. Collect official statistics on private hospitals and operating rooms.
4. Interview clinics about purchasing decisions.

## Sources

1. *Interventional News: A Hot 'Tip'.* Radiology Today, 2019, Vol. 20 No. 12. [radiologytoday.net](http://www.radiologytoday.net/interventional-news-a-hot-tip/)
2. *Hands-free system puts surgeons in control of their operating rooms.* University of Waterloo. [uwaterloo.ca](https://uwaterloo.ca/news/eng-hands-free-system-puts-surgeons-control-their-operating)
3. *Improvement in hands-free system for controlling OR computers.* Canadian Healthcare Technology, 2014. [canhealth.com](https://www.canhealth.com/2014/04/30/gestsure-improves-its-hand-free-system-for-controlling-or-computers/)
4. Liu Z. et al. *Advances in the development and application of non-contact intraoperative image access systems.* BioMedical Engineering OnLine, 2024. [PMC11526558](https://pmc.ncbi.nlm.nih.gov/articles/PMC11526558/)
5. Bockhacker M. et al. *Evaluating Usability of a Touchless Image Viewer in the Operating Room.* Applied Clinical Informatics, 2020. [PMC6989265](https://pmc.ncbi.nlm.nih.gov/articles/PMC6989265/)
6. Lin Y. et al. *Touchless Intraoperative Image Access System Based on Vision-Based Hand Tracking.* arXiv preprint, 2026. [arXiv:2604.24235](https://arxiv.org/abs/2604.24235)
7. Alvarez-Lopez F. et al. *Use of Commercial Off-The-Shelf Devices for the Detection of Manual Gestures in Surgery: Systematic Literature Review.* JMIR, 2019. [PMC6533048](https://pmc.ncbi.nlm.nih.gov/articles/PMC6533048/)
8. O'Hara K. et al. *Touchless Interaction in Surgery.* Communications of the ACM, 2014. [doi:10.1145/2541883.2541899](https://doi.org/10.1145/2541883.2541899)
