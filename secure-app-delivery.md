# Secure delivery for ten in-house web apps built with AI

**At a glance:** I built ten internal web apps with Claude Code (an AI coding assistant) to
replace paid tools, saving just under **£8,000 a year**. AI-written code needs strong guardrails,
so every app goes through the same automated security pipeline, behind identity-aware access,
on hardened containers.

## Problem

- Staff needed tools that off-the-shelf products either didn't fit or charged too much for:
  a help desk, room and minibus booking, digital notice boards, classroom IT checks, attendance
  reporting, ID cards, iPad repair tracking, timetable feeds to SharePoint and an IT
  operations portal.
- I'm an infrastructure engineer, not a software developer. With an AI assistant I could build
  the apps, but quickly written code can hide security problems, and these apps hold staff and
  organisational data.
- So the question was not just "can we build it" but "how do we run it safely".

## Approach

```mermaid
flowchart LR
    A["Change<br/>(pull request)"] --> G
    subgraph G["Automated gates"]
        direction TB
        G1["Type-check, unit tests"]
        G2["Browser tests on<br/>the real containers"]
        G3["Secret scan"]
        G4["Dependency and<br/>image vulnerability scan"]
        G5["SBOM"]
    end
    G --> R["Person approves<br/>this exact version"]
    R --> M["Merge"]
    M --> S["Staging<br/>(updates itself)"]
    S -->|"healthy for a set time"| P["Production<br/>(watched, rolls back<br/>on failure)"]
```

**Build process**
- Every app follows one written standard: Entra ID single sign-on, roles from Entra, the same
  security headers, the same container layout. ([entra-sso-react-starter](https://github.com/williams1787/entra-sso-react-starter)
  is that pattern, made generic.)
- Changes arrive as pull requests. Nothing reaches the main branch without passing every check.

**Automated gates** ([secure-app-pipeline](https://github.com/williams1787/secure-app-pipeline))
- Type-checking, unit tests and browser tests against the real containers.
- Secret scanning (gitleaks), plus dependency and container image scanning (Trivy). A HIGH or
  CRITICAL vulnerability with a fix available stops the release.
- Only images that pass every gate are released, and servers deploy only those exact images.
  Staging updates automatically, and production follows only after the release has run healthily
  on staging for a set time.

**Running the apps**

```mermaid
flowchart LR
    U["Staff browser"] --> Z["Identity-aware proxy<br/>Entra ID sign-in + MFA"]
    Z --> T["TLS reverse proxy"]
    subgraph H["Hardened containers"]
        direction LR
        W["Web front end<br/>non-root, read-only"] --> API["API<br/>checks Entra roles"]
        API --> D[("Database")]
    end
    T --> W
```

- Containers run as non-root with read-only filesystems and no Linux capabilities, with only the
  web front end reachable and only through a TLS reverse proxy.
- The apps sit behind an identity-aware proxy, so users must sign in with Entra ID (and MFA)
  before any request reaches the app.
- Every change needs a person's approval of the exact version being merged; a later change
  cancels the approval.
- CI runs on ephemeral runners on an isolated network, with untrusted work (bots, dependency
  updates) kept on separate machines.
- A weekly automated audit re-checks every app, the server and the cloud configuration, and
  raises issues for anything found.

## Result

- Ten apps in daily use, many replacing paid tools: just under **£8,000 a year** saved.
- Every app on the same pipeline. Secrets and known-vulnerable packages are blocked before they
  reach production, not found afterwards.
- More than 1,000 pull requests merged through the gates across the apps.
- Since then, routine maintenance has been automated too: see
  [Apps that maintain themselves](self-maintaining-apps.md).
- The approach is written down, so another engineer (or AI assistant) can work on any app safely.

## What it looks like

Screenshots from local development copies running on **made-up test data** (no real people), with the
school's logo hidden.

**Attendance: the week at a glance**, replacing a weekly pack of emailed spreadsheets.

![Attendance app: this week's whole-school and year-group attendance](images/attendance-this-week.png)

**Attendance: lists to follow up.** The page says it plainly: a list is a prompt to look, not a finding
about a child.

![Attendance app: pupils below the persistent absence line](images/attendance-lists.png)

**ID cards: choose who needs a card**, then preview and print.

![ID cards app: choosing staff who need a card](images/idcards-choose.png)

## What I learned

- AI tools make building fast. The engineering work moves to **guardrails**: standards,
  automated checks and review.
- Security controls only work if they are in the pipeline. A checklist people have to remember
  gets skipped.
- Treat CI as production infrastructure: it runs code from pull requests, so it needs isolation
  like any other server.
- Being open about using AI, and showing the controls around it, builds more trust than hiding it.

**Skills:** DevSecOps, GitHub Actions, Docker, Entra ID / OAuth, Zero Trust access, supply-chain
security (secret and vulnerability scanning, SBOM), Linux, AI-assisted development.
