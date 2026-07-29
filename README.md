# 3D Print Management — Portfolio Case Study

A public, code-free overview of a university team project for coordinating 3D-printing workflows.

> [!IMPORTANT]
> This repository does **not** contain the application source code, screenshots, project assets, university documents, internal links, credentials, production data, or collaborator personal data. The source repository remains private while publication rights and attribution are confirmed.

## Project summary

The academic prototype explored how a single web application could coordinate the path from a submitted 3D model to a managed print job. Its product scope included role-based workflows, slicing, scheduling, printer communication, and background processing.

This case study describes the result at a high level. It does not claim sole authorship of the group project.

## High-level architecture

This diagram was independently redrawn for this portfolio repository. It contains no original project asset or source code.

```mermaid
flowchart LR
    User["Users and administrators"] --> Web["Django web application"]
    Web --> DB[("Relational database")]
    Web --> Queue[("Redis task queue")]
    Queue --> Worker["Celery workers"]
    Worker --> API["Slicer API"]
    API --> Slicer["PrusaSlicer"]
    Web --> Print["OctoPrint"]
    Print --> Printer["3D printers"]
```

## Technical themes

| Area | Technologies and concepts |
| --- | --- |
| Web application | Python, Django, role-based workflows |
| API | FastAPI, service integration |
| Background work | Celery, Redis |
| Data | Relational database |
| Printing | PrusaSlicer, OctoPrint |
| Delivery | Docker Compose, GitHub Actions |

## Result

The private source snapshot was prepared and validated for archival:

- 127 Django tests and 17 data-driven subtests passed.
- 5 slicer API tests passed.
- The Docker Compose configuration was validated.
- Automated checks passed on the private GitHub repository.
- Environment files, databases, print files, reports, credentials, and internal infrastructure details were excluded from the private mirror.

## Team-project attribution

This was a university group project. This page intentionally describes the product rather than assigning individual authorship. Contributor names, personal contribution claims, original visuals, and code excerpts should be added only after they are verified and the relevant permission is documented.

See [Permission checklist](PERMISSION_CHECKLIST.md) before expanding this public case study.

## Safe résumé wording

> **3D Print Management — University Team Project**
>
> Contributed as a student team member to an academic prototype for coordinating 3D-model submission, slicing, print scheduling, and printer integration. Project stack: Python, Django, FastAPI, Celery, Redis, Docker Compose, PrusaSlicer, and OctoPrint. Public repository contains a code-free case study; source remains private.

Replace “Contributed” with a more specific statement only when your own contribution can be supported by commit history, project records, or agreement from the team.

## Publication boundary

Included here:

- Newly written portfolio text
- A newly drawn, high-level architecture diagram
- Non-confidential technology and validation summaries
- A permission checklist for future additions

Not included here:

- University or team source code
- Screenshots, logos, models, reports, or copied documentation
- Collaborator names or personal information
- Deployment details, secrets, or operational data

The reasoning and official references behind this boundary are recorded in [Legal and attribution notes](LEGAL_AND_ATTRIBUTION.md).

## Copyright and reuse

No open-source license is granted for this showcase repository. Its public visibility is for portfolio review only. This notice applies to the newly written showcase material and does not assert ownership of the underlying university team project.
