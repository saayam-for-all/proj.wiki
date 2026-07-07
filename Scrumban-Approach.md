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

### 1. Organization Flow: Product Strategy & Setup
*(This is the process an issue goes through before it reaches the engineering team.)*

```mermaid
graph TD
    A["Product Roadmap Defined <br/> (PdMs & BAs)"] --> B("Identify MVP Requirements <br/> (PdMs & BAs)")
    B --> C["Technical Scoping & 
Deconstruction <br/> (Tech Leads & PMs)"]
    C --> D["Size Tasks & Set Target ETAs <br/> (PdMs & Tech Leads)"]
    D --> E["Draft GitHub Issues"]
    E --> F{"QC Check: Ready? <br/> (Project Manager)"}
    F -->|"No: Missing Info"| G["Apply 'Help wanted' 
Label & Re-evaluate with
Tech Lead & PdM"]
    F -->|"Yes: Fully Scoped"| H["Ready for engineers 
to work 
in 'To-Do' list"]
    
    style A fill:#1e293b,stroke:#3b82f6,stroke-width:2px,color:#fff
    style H fill:#047857,stroke:#10b981,stroke-width:2px,color:#fff
    style G fill:#991b1b,stroke:#ef4444,stroke-width:2px,color:#fff
```

### 2. Project Manager Flow: Execution & Tracking
*(This is your operational loop to protect the timeline and support the engineers.)*

```mermaid
graph TD
    A[Monitor 'To-Do' Backlog] --> B[Engineers Pull Tasks <br/> Subject to strict WIP limit. 
Mostly 1 ongoing issue 
per engineer]
    B --> C[Mon/Wed Async 
WhatsApp Pulse - <br/> Engineers update 
team tracker]
    C --> D{Blocker Identified?}
    
    D -->|Yes| E[Resolve in Group Chat or
 Exec Channel]
    E --> F{Still Unresolved?}
    F -->|Yes| G[Log in PM 
Escalation Tracker]
    
    D -->|No| H[Monitor Task Aging vs. ETA]
    H --> I{Is Task Aging or 
Volunteer Ghosted?}
    I -->|Yes| J[Apply Release Protocol 
or Flag for Weekly Sync]
    I -->|No| K[Task Moves to Done]
    
    style J fill:#ca8a04,stroke:#eab308,stroke-width:2px,color:#fff
    style K fill:#047857,stroke:#10b981,stroke-width:2px,color:#fff
```

---

## The Task Lifecycle: Start to Finish

Here is the logical map of how a task moves through our system:

1.  **Ideation & Setup (PdM/BA/Tech Lead):** A requirement is identified. The PdM/BA and Tech Lead create the ticket, define the scope, assign an ETA, set the size, and prioritize it in the backlog as per the defined product roadmap.
2.  **Quality Control (Project Manager):** The PM reviews the "To Do" column. *Rule:* If a task is missing an ETA, size, or clear requirements, the PM immediately applies a `Needs-Sizing` GitHub label and kicks it back to the PdM/BA. It does not go to the engineers.
3.  **Task Pulling (Engineer):** Based on capacity, an engineer pulls the highest-priority ready task into "In Progress." (PMs do not actively push or assign tasks).
4.  **Execution & Tracking (Engineer & PM):** The engineer works on the task and logs async updates on Mondays and Wednesdays. The PM monitors the board to ensure the task is progressing according to its sized ETA. *Note: We will leverage GitHub native automations where possible to move cards automatically when PRs are opened, reducing double-entry.*
5.  **Completion & Review (Team):** The task is moved to "Done." Every two weeks, the completed work is assessed during the Sprint Review to analyze if the tasks were deconstructed correctly and if there were any repetitive blockers during the sprint.

---

## 1. Scope Ownership & Task Readiness

As a Project Manager, your first responsibility is ensuring the work is ready for execution before an engineer ever looks at it. 

*   **Immediate Action:** Schedule a scoping meeting with your Technical Lead if you need to deeply understand the tasks your team is working with.
*   **The Goal:** Ensure all large MVP tasks are deconstructed and cut down ASAP.
*   **The "Why":** Large, monolithic tasks stall progress. By breaking the MVP down into bite-sized tasks, we ensure delivery happens in small increments with visible progress. For smaller teams, this guarantees no engineers are sitting idle and helps volunteers feel they are consistently adding value.

## 2. Work-In-Progress (WIP) Limits

Volunteer time is our most scarce resource. We must protect engineer focus by preventing context switching.

*   **Immediate Action:** Cap your Work-In-Progress (WIP) on the Kanban board.
*   **The Rule:** The number of engineers on your team must equal the number of in-progress tasks. 
*   **Enforcement:** Strictly enforce **1 Task per Engineer**. Engineers *pull* their work, but no volunteer is permitted to pull a second assignment from the "To Do" list until their current task is either moved to "Done" or officially flagged as blocked.

## 3. The Pulse: Low-Friction Async Reporting

To maintain momentum without burning out the team on daily calls, we utilize lightweight, text-based reporting. We do not have daily standups.

*   **The Cadence:** Set a recurring reminder to ping your team in WhatsApp every **Monday** (covering work done Thu-Sat) and **Wednesday** (covering work done Mon-Wed).
*   **The Goal:** Remind engineers to update their progress in the team-specific tracker (template shared in the WhatsApp PM group).
*   **The Two-Tier Tracking System:** 
    *   **[1st Report - Team Level]:** Volunteers log their updates in the team-specific **Saayam Scrumban Tracker**. Keep data entry minimal: *Engineer Name, Finished Task #, Task # Working On, and Blockers.*
    *   **[2nd Report - Escalation Level]:** PMs log updates in the **Saayam PM Weekly Tracker** (link in WhatsApp PM group). This is *only* for issues requiring escalation or assistance from the current Lead PM.

## 4. The Anchor: Weekly Sync & Kanban Management

Your role shifts from simply asking for status updates to actively managing the board's flow and clearing the path for your engineers.

*   **Kanban Maintenance:** You are responsible for managing the GitHub Kanban board, ensuring it accurately reflects the team's Scrum tracker updates.
*   **The Aging Task Protocol:** Monitor execution times against the established ETAs. If an engineer is working on a 1-day task for an entire week, the PM must flag it and address it with the engineer on the weekly call to protect the delivery timeline.
*   **The "Ghosting" Protocol (Release Protocol):** If a volunteer does not update the tracker for two consecutive cycles (e.g., silent on Wednesday and Monday), the PM has the authority to unassign the ticket, remove it from "In Progress," and return it to the top of the "To Do" pile for another engineer to pull.
*   **Weekly Team Meeting Focus:** 
    *   **Clear Blockers:** Review and resolve all blockers that you are able to in the WhatsApp chat. Post messages in the Group Chats (not individual DMs) for visibility and quicker responses. If doing cross-team collaboration, use the exec channel or the general org channel for communication. If you cannot fix a blocker, add it to your Weekly PM Report for the Lead PM.
    *   **Manage the Backlog:** Review any unassigned tasks that nobody has addressed. Understand why they were skipped, ensure engineers are not stuck on aging issues, are equipped to tackle the tasks, and keep the pipeline ready for the next cycle.
    *   **Onboard Newcomers:** Use this time to explain our Scrumban approach and guide new volunteers on how to pull their first immediate task assignments.
*   **Bi-Weekly Sprints:** Every once in two weeks, conduct a Sprint Review meeting utilizing the team's Scrum tracker updates to evaluate what was accomplished.

Keep the weekly meetings short and MOM very minimal. Focus your energy and time managing tasks.