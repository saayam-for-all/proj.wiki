# Saayam PM Runbook: The Scrumban Transition

Welcome to the official PM Runbook for Saayam's workflow transition. To best accommodate our volunteer workforce, we are moving from traditional Kanban project management to a **Scrumban** methodology (Scrum + Kanban). 

This approach minimizes administrative overhead, protects engineer focus, and ensures our MVP moves forward through small, consistent, and visible increments. Please review this guide to understand your responsibilities in this new workflow.

---

## The Division of Responsibilities

To keep our delivery pipeline moving efficiently, responsibilities are strictly divided. PMs do not define the product; they protect the timeline and the team.

*   **The "What & Why" (Product Managers, BAs & Tech Leads):** Responsible for the product roadmap, defining requirements, task sizing, prioritization, and setting target ETAs on ALL GitHub issues.
*   **The "How & When" (Project Managers):** Responsible for monitoring execution, enforcing Work-In-Progress (WIP) limits, tracking aging tasks, and removing workflow blockers. 
*   **The "Execution" (Engineers):** Responsible for pulling tasks from the backlog, executing the work, and providing async updates.

---

## Visual Workflows

*(Note: These are structural maps of how tasks flow between the two sides of our organization.)*

### 1. Organization Flow: Product Strategy & Setup
This is the process an issue goes through *before* it reaches the engineering team.

```text
 ┌───────────────────────────────────────┐
 │       PRODUCT ROADMAP DEFINED         │
 │       (Product Managers / BAs)        │
 └──────────────────┬────────────────────┘
                    ▼
 ┌───────────────────────────────────────┐
 │      IDENTIFY MVP REQUIREMENTS        │
 └──────────────────┬────────────────────┘
                    ▼
 ┌───────────────────────────────────────┐
 │  TECHNICAL SCOPING & DECONSTRUCTION   │
 │             (Tech Leads)              │
 └──────────────────┬────────────────────┘
                    ▼
 ┌───────────────────────────────────────┐
 │       SIZE TASKS & SET TARGET ETAs    │
 └──────────────────┬────────────────────┘
                    ▼
 ┌───────────────────────────────────────┐
 │          DRAFT GITHUB ISSUES          │
 └──────────────────┬────────────────────┘
                    ▼
 ┌───────────────────────────────────────┐
 │          QC CHECK: READY?             │
 └─────────┬──────────────────┬──────────┘
           │                  │
       [YES: Ready]      [NO: Missing Info]
           │                  │
           ▼                  ▼
 ┌────────────────────┐ ┌────────────────────┐
 │    PRIORITIZE IN   │ │ APPLY 'NEEDS-SIZING'│
 │  'TO-DO' BACKLOG   │ │ LABEL & RE-EVALUATE│
 └────────────────────┘ └────────────────────┘