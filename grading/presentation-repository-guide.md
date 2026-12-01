# Technical Presentation – Repository and Documentation Guide

**Course: Team Project – IT**

Each team prepares one shared presentation; each student publishes a complete copy of the shared repository on their own course GitHub account.

**Individual submission is mandatory for every student.** A team prepares one shared PowerPoint presentation and one video recording. The student IDs of all team members must be clearly visible on the title slide, in the video (for example on the opening slide) and in each repository's README.md. Each student must publish a complete copy of the team presentation repository under their own course GitHub account. Team members may fork or clone and push the shared repository, retaining its contribution history. Every student must submit their own repository URL, the shared YouTube recording URL and the PowerPoint (.pptx) URL individually in Platon. All three links must also be included in their own README.md. A local clone alone or a link only to a teammate's repository is not sufficient. The two copies may contain the same team materials; there is no requirement to create separate presentations or videos.

 The examples below show how to organise the submission so that the lecturer can inspect the materials, reproduce the demonstration and assess the work. The exact technical requirements depend on your assigned topic.

## 1. Required repository structure

### Basic track (40 minutes)

```text
presentation-topic-name/
├── README.md              # Required: links, authors, outline and references
├── presentation.pptx      # Required: editable slides with full speaker notes
├── presentation.pdf       # Optional: convenient viewing copy
└── doc/                   # Optional: additional diagrams and supporting material
```

A theoretical presentation is sufficient for the basic track. No runnable application is required. If you demonstrate any runnable project, include its source and instructions.

### Advanced track (120 minutes)

```text
presentation-topic-name/
├── README.md
├── presentation.pptx
├── presentation.pdf       # Optional
├── doc/
│   ├── architecture.png   # Example: architecture diagram
│   ├── application-running.png
│   ├── api-requests.png
│   └── database-schema.png # Where applicable
└── examples/
    ├── backend/
    │   ├── README.md       # Build, run, test and configuration
    │   └── ...             # Complete source and build files
    ├── frontend/           # Where applicable
    │   └── ...
    └── database/           # Where applicable: migrations, schema, demo data
        └── ...
```

README.md, editable PowerPoint with notes, source code for every demonstrated application, reproducible instructions and actual screenshots are mandatory for advanced work. PDF is optional. The directory names under examples/ and screenshot filenames are illustrative; adapt them to your framework. Do not reorganise a standard framework project unnecessarily. No empty frontend or database folder is required for an API-only comparison.

### Example: four-framework comparison (A04)

```text
presentation-java-frameworks-comparison/
├── README.md
├── presentation.pptx
├── presentation.pdf       # Optional
├── doc/
│   ├── architecture.png
│   └── screenshots/       # Evidence for all four APIs
├── examples/
│   ├── spring-boot/
│   ├── quarkus/
│   ├── micronaut/
│   └── javalin/
└── tests/                 # Shared verification suite recommended; required for the 5.0 comparison criterion
```

All four projects must run independently. In-memory storage is sufficient for this topic; four frontends, databases or hosted deployments are not required.

## 2. README.md template

Copy and adapt this template. Replace placeholders with real information; do not commit secrets or real personal data. Include the student identifiers only as required for assessment and use approved access arrangements if needed.

```markdown
# Presentation title

## Authors and contributions

List all team members' student IDs and GitHub usernames, and describe each individual's contribution.
- Student A: contribution and relevant Git history
- Student B: contribution and relevant Git history

## Links
- GitHub repository: https://github.com/USERNAME/REPOSITORY
- YouTube recording: https://www.youtube.com/watch?v=VIDEO_ID
- PowerPoint: [presentation.pptx](presentation.pptx)
- PDF (optional): [presentation.pdf](presentation.pdf)
- Hosted demo (if applicable): URL

## Learning objectives
What should a viewer understand after watching the presentation?

## Contents and timestamps
- 00:00 Introduction
- ... Theory, architecture, demonstrations, conclusions

## Application overview (if applicable)
Purpose, architecture, components, design decisions and limitations.

## Prerequisites and setup (if applicable)
JDK or Python runtime, framework/build tool versions, database configuration, example data. For AI demos: model/runtime, model configuration, required environment variables and evaluation setup.
Exact commands to build, run and test each demonstrated project.
Expected URLs, ports and output.

## API and database (if applicable)
Example requests/responses, error cases, schema, relationships and queries.

## Verification and deployment (if applicable)
Test commands, actual results, screenshots, deployment instructions and links.

## References
Official documentation and other sources.
```

## 3. Submission workflow

```mermaid
flowchart TD
    A[Prepare assigned topic] --> B[Create editable PowerPoint and full speaker notes]
    B --> C{Advanced track?}
    C -->|No| D[Record at least 40 minutes]
    C -->|Yes| E[Implement and verify topic-specific demonstration]
    E --> F[Record at least 120 minutes]
    D --> G[Upload recording to YouTube]
    F --> G
    G --> H[Complete README and GitHub repository]
    H --> I[Each student submits own GitHub URL and shared video and PPTX links in Platon]
```

The recording may use human or AI narration. The notes must match the recording. AI-generated code is allowed but must actually run and be understandable by the team.

## 4. Example architecture diagrams

These are illustrative designs, not additional mandatory technologies. Use a diagram that matches the application you actually demonstrate.

### Basic web architecture: GitHub Pages and Supabase

```mermaid
flowchart LR
    U[Browser] --> F[HTML / CSS / JavaScript<br/>GitHub Pages]
    F -->|HTTPS / REST| S[Supabase REST API<br/>RLS policies]
    S --> DB[(PostgreSQL)]
```

### Advanced Java web application

```mermaid
flowchart LR
    UI[Angular / React / HTML] -->|JSON / HTTP| C[REST controller]
    subgraph Java backend
        C --> S[Application service]
        S --> R[Repository / persistence adapter]
    end
    R --> DB[(SQL database)]
```

### Two different clients sharing an API

```mermaid
flowchart TD
    A[Angular frontend] --> API[Shared Java REST API]
    B[React frontend] --> API
    API --> DB[(PostgreSQL)]
```

### Framework comparison (A04)

```mermaid
flowchart TD
    T[Common REST contract<br/>Same requests and expected responses]
    T --> S[Spring Boot]
    T --> Q[Quarkus]
    T --> M[Micronaut]
    T --> J[Javalin]
    S --> V[Shared verification scenarios]
    Q --> V
    M --> V
    J --> V
```

### Several cooperating project teams (optional challenge)

```mermaid
flowchart TD
    W[Pair A: Web client] --> API[Pair C: Shared REST backend]
    M[Pair B: Mobile client] --> API
    API --> DB[(Shared database)]
```

### AI-powered application (optional track)

```mermaid
flowchart TD
    UI[Web or mobile frontend] -->|REST / JSON| API[Java or Python backend]
    API --> DB[(SQL database / optional vector store)]
    API --> AI[AI integration service]
    AI --> MODEL[Local or hosted model]
    AI --> VALID[Output validation and error handling]
    VALID --> API
```

Document the model, configuration, input/output contract, data sources, limitations and evaluation. Keep secrets server-side. Include real demonstration evidence, representative success and failure cases, and reproducible tests. No paid provider is compulsory.

## 5. Final lecture grade

```mermaid
flowchart TD
    P[Mandatory graded presentation] --> L[Final lecture grade]
    T[Assessed tests and colloquia] --> L
    S[Shared semester project] --> L
    E[Examination] --> L
    B[Passing Laboratory] --> L
    P --> G{Final grade above 3.5?}
    G -->|Yes| O[Presentation grade at least 4.0<br/>Public semester project deployment<br/>Individual practical assessment]
    O --> L
```

The presentation grade is not the final lecture grade. Passing Laboratory is required to pass Lecture. The semester project contributes to both grades. A minimum 120-minute presentation and assignment grade of at least 4.0 are necessary for a final lecture grade of 4.0 or higher, but do not guarantee it. Grades 3.0 and 3.5 may use the basic 40-minute presentation. For grades above 3.5, public deployment of the semester project and an individual practical assessment without AI assistance are required; an oral assessment may also be required. The application, including its backend and required services, must remain operational and publicly accessible from submission in Platon until at least the final course grade has been awarded; keeping it available until the end of the examination session is strongly recommended. The semester project README must contain its working public URL, and actual screenshots must be included. See the assessment requirements.

## 6. Submission checklist

**Presentation submission deadline: Wednesday, 9 December 2026, 23:59 (Warsaw time).** Submit all three links in the designated Platon assignment: the GitHub repository URL, the YouTube recording URL, and the direct URL to the editable PowerPoint presentation (.pptx), for example the link to the file in your GitHub repository. The repository README must also include all three links, together with the detailed documentation and links to all required materials. Make sure that all links are accessible to the lecturer.

### All presentations

- [ ] Correct assigned topic and identifiable individual contributions
- [ ] Separate GitHub repository accessible to the lecturer
- [ ] README.md with real recording and material links
- [ ] Editable PPTX with complete speaker notes
- [ ] YouTube recording accessible to the lecturer (unlisted is fine)
- [ ] Minimum duration met: 40 or 120 minutes
- [ ] References and licences checked
- [ ] GitHub repository URL, YouTube recording URL and PowerPoint presentation URL submitted in Platon
- [ ] All three links included in each student's README.md
- [ ] All team members' student IDs visible on the title slide, in the video and in README.md
- [ ] Every student has published their own complete repository copy and submitted individually in Platon

### Advanced presentations

- [ ] All demonstrated source projects included and runnable
- [ ] Exact build, run and test instructions
- [ ] Actual screenshots of running application/API
- [ ] Architecture and design decisions explained
- [ ] API requests, validation and error cases documented
- [ ] Database setup and sample data where applicable
- [ ] Tests and deployment evidence as required by the assigned topic
- [ ] No credentials, private keys or real personal data committed
- [ ] For AI demonstrations: real model execution, model/runtime setup, output validation, error cases and evaluation evidence documented

See [Presentation Topics](presentation-topics.md) and [Assessment and Passing Requirements](student-assessment-requirements.md) for the complete assessment rules.
