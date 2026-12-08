# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

- What Is Broken: Commercial banking compliance files on Marlow's desk currently take a median of 11 days and suffer from repeated Compliance returns across four known failure reasons (averaging 2.3 returns per file). Upstream approvals do not prevent rework when Compliance continues kicking files back for those four reasons, while ad-hoc or single-person workarounds fail to scale across the desk.

- First Use Case & Strict Scope Ceiling: We will focus on one bounded slice of the desk—starting immediately with Harbor & Co (CL-7781), an active file managed by Relationship Manager Priya ahead of Harbor & Co's board meeting on Friday, 23 October.

- Hard Guardrails:
   - Run only the checks the pilot is authorized to run against the four target return reasons.
  - No "AI for credit"—this pilot does not evaluate creditworthiness or make underwriting decisions.
  - No full-desk sprawl—map and build strictly for this single slice and stop there.

## 2. How the work is done today

Rather than mapping the entire desk, the current slice operates across three primary touchpoints:

- Priya (Relationship Manager): Manages the client relationship on CL-7781 (Harbor & Co) and works from a draft file, with no authority to sign off on behalf of the desk.

- Operations Desk (Owned by Sam Okonkwo): Two desk analysts assemble and review file packages against compliance requirements. Desk records—not executive memory—hold actual slice volumes (reported around 118 files/quarter) and the exact timestamps behind the 11-day desk median.

- Compliance: Reviews submitted files and issues returns when any of the four recurring return reasons appear. Today, local fixes or single-machine prompts cannot survive handoff, and recurring issues across multiple files lack a formal path back to Kestrel's core platform.

## 3. A rough system sketch

- Current As-Is Slice Flow: A file on the active slice (beginning with Harbor & Co CL-7781 ahead of the 23 October board meeting) moves through Priya (who uses a draft without desk sign-off authority), Sam Okonkwo's operations desk (where two analysts prepare and stand behind files against the 11-day desk median), and Compliance (where returns on the four target reasons send files back for rework).

- Fragile Gaps Today: Ad-hoc or single-laptop artifacts risk breaking after 18 December 2026 (on 19 December), step-by-step named sign-offs across the desk and Compliance are not yet mapped, and recurring fixes across more than one file (>1 file) lack a formal path to Kestrel's platform team.

```mermaid

flowchart TD
    A[Current Slice File Starts<br/>e.g. Harbor & Co CL-7781] --> B[Priya - Relationship Manager<br/>Client Contact & Draft Usage<br/>No Desk Sign-Off Authority]
    B --> C[Sam Okonkwo's Operations Desk<br/>2 Analysts Prepare & Review File<br/>11-Day Desk Median Baseline]
    C --> D{Local Workaround or<br/>Single-Laptop Artifact Used?}
    D -- Yes --> E[Fragile Local / Laptop Fix<br/>Risk of Breaking on 19 Dec<br/>No >1 File Platform Routing Yet]
    D -- No --> F[Standard Desk Package Sent<br/>Step-by-Step Sign-Off Names TBD]
    E --> F
    F --> G[Compliance Review]
    G --> H{Returned on 4<br/>Target Reasons?}
    H -- Yes --> I[Compliance Return & Rework Loop<br/>Drives Cycle Time & Rework]
    I --> C
    H -- No --> J[File Clears Compliance]

    classDef slice fill:#E8F0FE,stroke:#1A73E8,stroke-width:2px,color:#174EA6
    classDef rm fill:#FEF7E0,stroke:#F9AB00,stroke-width:2px,color:#7A4F01
    classDef ops fill:#E6F4EA,stroke:#1E8E3E,stroke-width:2px,color:#0D652D
    classDef risk fill:#FCE8E6,stroke:#D93025,stroke-width:2px,color:#A50E0E
    classDef decision fill:#FFF3E0,stroke:#E37400,stroke-width:2px,color:#7A3E00
    classDef compliance fill:#F3E8FD,stroke:#9334E6,stroke-width:2px,color:#4A148C

    class A slice
    class B rm
    class C,J ops
    class E,I risk
    class D,H decision
    class F,G compliance
```

## 4. How we will know it works

Success is measured strictly before our departure on 18 December 2026 (which is our handover/exit date, not the start of testing):

- Early Milestone (CL-7781): Clean, accurate execution on Harbor & Co (CL-7781) ahead of its Friday, 23 October board meeting.

- Quantitative Gate (15 Consecutive Files Before 18 December 2026):

    1. Cycle Time: Reduce median desk cycle time from 11 days to ≤5 days, measured using the exact same start and stop timestamps used to calculate the current 11-day desk median.

    2. Compliance Quality: Achieve zero returns across the four target return reasons (within permitted pilot checks) on 15 consecutive files completed prior to 18 December 2026.

- Sustainability & Governance Conditions for Funded Pilot Approval:

    - Post-Exit Ownership: Sam Okonkwo formally signs off as desk owner, supported by a 4-page handover pack and two analysts able to run a file independently and stand behind it.

    - Zero Single-Person Dependency: Nothing lives on one person's laptop (yours, Priya's, or an individual analyst's) so operations continue uninterrupted on 19 December.

    - Product Leverage: Any pattern appearing in >1 file is escalated to Kestrel's platform team for review rather than patched with local workarounds.

    - Scope Discipline: Scope remains narrow (permitted checks only; no AI for credit; no added committees).

## 5. What we don't know yet

1. What is currently broken or missing on Harbor & Co (CL-7781)? (Chase first with Priya ahead of the 23 October board meeting).
2. What are the exact start and stop timestamps used to measure the 11-day desk median, and what are the verified file counts and slice boundaries in desk records? (Chase with Sam Okonkwo).
3. Which exact checks is the pilot permitted to run across the four return reasons, and what is the named step-by-step sign-off chain? (Chase with Sam Okonkwo and Compliance to produce a plan with names next to every step).
4. Where do single-laptop or local workarounds currently exist on the desk, and what shared tooling environment will Sam's two analysts use to run files independently? (Chase with Sam Okonkwo).

## 6. The ask

We are keeping governance lightweight—no new committees—and focusing Week 1 strictly on unlocking the slice:

- From Priya (Start First): A Day-1 walkthrough of Harbor & Co (CL-7781) to identify what is missing or broken ahead of the Friday, 23 October board meeting.

- From Sam Okonkwo (Operations Owner):

    - Desk records confirming actual slice volume, slice boundaries, and the exact start/stop clock for the 11-day desk median.

    - Co-design of the step-by-step approval plan with named owners alongside Compliance.

    - Confirmation of the shared environment for his two analysts and acceptance criteria for the 4-page handover pack.

- From Compliance: Confirmation of the exact permitted pilot checks (locking the boundary so scope does not grow) and co-sign-off on the named step-by-step approval plan.

- From Dana Ruiz (Executive Sponsor):

    - Unblocking standard system access requests (submitted via Marlow's normal provisioning process under Dana's sponsorship) if any request stalls.

    - Sign-off on the named step-by-step slice plan once agreed with Sam Okonkwo and Compliance.
