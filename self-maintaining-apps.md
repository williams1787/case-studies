# Apps that maintain themselves, with a person still in charge

**At a glance:** once there were ten in-house apps, keeping them patched and fixing small bugs
started to take most of my week. I set up a team of AI agents that works through logged bugs and
dependency updates overnight. I approve each change, and approved changes test, merge and deploy
themselves, with automatic rollback. My time goes back to new work.

## Problem

- Every app needs dependency updates, security fixes and small bug fixes. Across ten apps that is
  a steady stream of work, and each item needed me to open the code, fix it, merge it and deploy it.
- Things stalled quietly: an update waiting on a deploy, an alert nobody had seen for a week, or
  "is that fix live yet?"
- I wanted the routine work done without me, but **without giving up control** of what reaches
  production.

## Approach

```mermaid
flowchart TD
    I["Bug, request or<br/>automated finding"] --> P["Operations portal<br/>sorts by risk"]
    P -->|"sign-in, permissions,<br/>sensitive data"| ME["Stays with me"]
    P -->|"low risk"| A
    subgraph A["AI agents, overnight, one item at a time"]
        direction LR
        A1["Plan"] --> A2["Write the fix<br/>(read-only access)"]
        A2 --> A3["Review: security,<br/>quality, accessibility"]
    end
    A --> C["Patch check, no AI:<br/>protected files refused,<br/>secrets scanned"]
    C --> PR["Pull request through<br/>the full pipeline"]
    PR --> AP["I approve the<br/>exact version"]
    AP --> D["Merges and deploys itself:<br/>staging, then production"]
    D -->|"failure: roll back and pause"| P
    W["Watchdog: a quiet job<br/>raises an issue"] -.-> P
```

**One place for the work**
- Bugs, requests and automated findings all go into one operations portal.
- Each item is sorted by risk. Low-risk items (a dependency patch, a small bug with a clear test)
  can go to the AI agents. Anything touching sign-in, permissions or sensitive data stays with me.

**AI agents with separate roles**
- Overnight, agents take one item at a time: one plans, one writes the fix, and others review it
  for security, quality and accessibility. Each item is written so a test can prove it is fixed.
- The agents work with read-only access and hand back a patch. A separate step with no AI in it
  checks the patch (protected files refused, secrets scanned) before it becomes a pull request.

**Approval is the merge**
- Every change still goes through the full pipeline in
  [Secure delivery for in-house apps](secure-app-delivery.md).
- My approval is tied to the exact version I reviewed. Once tests, the automated review and the
  proof of fix pass, it merges itself. Anything pushed later needs approving again.

**Deploys with a safety net**
- Merged changes go to staging within minutes. Production follows only after the release has run
  healthily on staging for a set time, and it is watched afterwards: on failure it rolls back
  and pauses that app's deploys until I resume them.
- A watchdog raises an issue if any automated job goes quiet, so nothing stops without anyone
  knowing.
- New apps join on day one from a template, with the pipeline, checks and monitoring already set up.

## Result

- More than 1,000 pull requests merged across the apps, a large share of them prepared by the
  agents or by automated dependency updates.
- I no longer deploy by hand, and I don't have to ask "is it live?": the portal shows it.
- My own list is short and specific: what to approve, what to decide and what only I can do.

## What I learned

- Automation needs **stop rules**: pause on repeated failures, refuse anything risky, and say why.
  An agent saying "not for me" is a good result, not a failure.
- Put the approval at the point that matters (the exact change), then let the system do the
  repetitive steps.
- When something stalls, fix the system so it can't stall that way again, not just the one item.
- Keep sensitive areas out of the automation completely, and write down where that line is.

**Skills:** AI agents with Claude, GitHub Actions and GitHub Apps, branch protection, continuous
deployment with staged rollout and rollback, monitoring, change control.
