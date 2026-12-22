# 3D Print Management: Case Study

Case study of a university team project: one web application that takes a 3D model from upload to the finished print.

> This repository describes the project. It does not contain the source code, screenshots or documents, because they belong to the whole team and the university. See [Legal and attribution notes](LEGAL_AND_ATTRIBUTION.md).

## The problem

Several people share a few 3D printers. Someone has to check every model, prepare it for the right printer, find a free slot, start the print and watch it. The project moves these steps into one application with roles for users and administrators.

## Architecture

```mermaid
flowchart LR
    User[Users and administrators] --> Web[Django web application]
    Web --> DB[(Relational database)]
    Web --> Queue[(Redis task queue)]
    Queue --> Worker[Celery workers]
    Worker --> API[Slicer API<br>FastAPI]
    API --> Slicer[PrusaSlicer]
    Web --> Print[OctoPrint]
    Print --> Printer[3D printers]
```

* **Slicing runs in the background.** It can take minutes, so the web application hands the work to Celery and stays responsive.
* **The slicer is a service of its own.** PrusaSlicer and its system packages stay in one container, and the web application only knows the API.
* **OctoPrint controls the printers.** The application does not talk to the hardware directly.

## Technology

| Area | Technology |
| :-- | :-- |
| Web application | Python, Django, roles and permissions |
| Slicer API | FastAPI, PrusaSlicer |
| Background work | Celery, Redis |
| Printing | OctoPrint |
| Delivery | Docker Compose, GitHub Actions |

## Quality

The private repository has 127 Django tests and 5 tests for the slicer API. All of them pass, and the Docker Compose configuration is checked automatically.

## Attribution

This was a team project. This page describes the product and does not claim sole authorship.

## Reuse

No open source license is granted for this case study. It is published for reading only.
