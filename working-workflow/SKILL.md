---
name: working-workflow
description: Use this skill at the START of any kind of work (feature, bug, refactor, investigation, chore, or any task the user asks you to carry out). First choose a lightweight workflow without Linear for trivial, low-risk edits and documentation-only changes, or a tracked workflow requiring Linear for features, bugs, technical debt, UI/design, and other substantive work. For tracked work, record decisions and progress and keep the issue status current. Triggers include any request to start, take, plan, implement, fix, or continue a task.
---

# Working Workflow

This skill defines **how the agent works**. First classify the request to choose the appropriate workflow; not every task needs a Linear issue.

## Choose the workflow

- **Lightweight — no Linear issue required:** trivial, localized, low-risk edits; documentation-only changes (including skill instructions); typos, comments, formatting, or very small code cleanups that do not change behavior or address technical debt as a work item.
- **Tracked — Linear issue required:** features, bug fixes, technical debt, refactors, UI/design changes, and other substantive work. Classify by purpose and impact, not line count: a one-line bug fix still needs an issue. A typo in UI copy can be lightweight; changing the interface or interaction is tracked work.
- If the user supplies an issue or explicitly requests tracking, use the tracked workflow even for a small change.
- Inspect only enough context to classify the request. If the scope is unclear, ask whether tracking is needed before substantive analysis or implementation.
- If lightweight work expands into tracked work, stop and register it in Linear before continuing with the expanded scope.

## Lightweight workflow (without Linear)

1. Make the requested change directly; do not create an issue or request Linear metadata, statuses, or sub-issues.
2. Review the diff and run checks appropriate to the change.
3. Summarize what changed and the verification results in chat, including any remaining limitations.

**Everything below applies only to the tracked workflow.** Do not apply its Linear requirements to lightweight work.

## Core rules

1. **Linear is the entry and exit point for tracked work.** After initial scope classification, take the work from Linear or register it there. The issue must exist **before substantive analysis, planning, or coding**. If the user asks for tracked work that has no issue, create it first (status `Backlog` or `Todo`), then continue.
2. **The status always tells the truth.** Move the issue as soon as reality changes, never later "in batch". Someone reading Linear must know exactly where the work stands.
3. **EVERYTHING is recorded in Linear**: analysis, questions, the user's answers, decisions, deliverables, test results, failure reasons. If it was said in chat and it matters, it goes in the issue as a comment or in the description.
4. **Use the exact status names below.** Some contain typos in the Linear workspace (`Redy for testing`). Always call `list_issue_statuses` for the team (currently `Guido Builds`, key `GUI`) if in doubt, and use the name exactly as Linear returns it. The team only defines the statuses listed here; never improvise a status name.

## Statuses

| Status | Type | Meaning |
|---|---|---|
| `Backlog` | backlog | Registered, no priority. Kept for later. |
| `Todo` | unstarted | Next candidate: the one to take when starting something new. |
| `In specification` | started | Being analyzed and clarified (iterative loop with the user). |
| `Ready for development` | started | Spec approved, deliverables created as sub-issues. Ready to implement. |
| `In Progress` | started | Actively being worked on. |
| `Develop` | started | Already developed (implementation finished). |
| `Under Review` | started | Developed; checks are being run (lint, types, tests, self-review, code review). |
| `In PR` | started | Reviewed; a pull request is open, awaiting review and merge. |
| `Redy for testing` | started | Waiting for **human** validation. Only if human validation is required. |
| `Failed` | started | Testing failed (human or automated validation, or the PR was rejected). |
| `Done` | completed | Finished, verified, and merged or accepted. |
| `Rejected` | canceled | Discarded. Requires a comment with the reason. |
| `Duplicate` | duplicate | Already covered by another issue. Link it and say which one. |

## Flow

```
Backlog → Todo → In specification → Ready for development → In Progress → Develop → Under Review → In PR ─┬→ Done
                                                            ▲                                             │
                                                            │                                             │ (human validation required)
                                                            │                                             ▼  Redy for testing → Done
                                                            │                                                           │
                                                            └─────────────Failed ◄──────────────────────────────────────┘

Rejected / Duplicate: allowed from any status.
```

## Issue metadata: type, priority, project

Every issue must have its metadata fully set. When creating an issue with `save_issue`, ALWAYS set:

1. **Type** — Classify the work: `Feature`, `Bug`, `Improvement` (UI / design), `Technical` (refactor, infra, technical debt). If the user's request doesn't clearly map to one, ask which category fits best.
2. **Priority / Severity** — Set the urgency: `Urgent` (crash, data loss, production blocker), `High` (significant impact, workaround hard), `Medium` (noticeable impact, workaround available), `Low` (cosmetic, nice-to-have). If the user doesn't specify, propose an appropriate level and confirm.
3. **Project** — Assign to the relevant project so the work is tracked in the right backlog/board. If it's unclear which project, ask the user.

Never leave these fields blank. If the user doesn't provide them, ask explicitly before creating the issue.

## Phase 1 — Take or register the task

- If the user gives an issue ID/URL: read it (`get_issue`, plus `list_comments`) and respect its current status.
- If there is no issue: search first (`list_issues`) to avoid duplicates, then create it with `save_issue` including **all required metadata**: team, type, priority/severity, project, title, description with context, and status `Backlog` or `Todo` as the user indicates.
- Never start work on an issue in `Backlog`. Ask the user to prioritize it, or move it to `Todo` with their consent.
- Parent/child: if the task is a sub-task, link it to its parent.

## Phase 2 — `In specification` (iterative loop)

Move the issue to `In specification`, then loop:

**Analyze → Understand → Ask → Save answers in Linear → repeat**

- Analyze the codebase and the request to understand the real scope.
- Ask the user every open question (batch them, don't drip).
- After each answer, write it to the issue (comment or description update), including decisions and discarded options.
- Keep the description current: goal, scope, out of scope, acceptance criteria, technical approach, risks, and whether **human validation** is needed.
- Stay here until nothing ambiguous remains.

### Exit: create the deliverables

Before leaving this phase, **every deliverable / sub-item must exist as its own issue linked to the parent** (`parentId`), ALWAYS. Each sub-issue gets a title, a description, and acceptance criteria. Work is never done against an unregistered deliverable. If new deliverables appear later, create them in Linear first, then work on them.

Present the final spec and the list of sub-issues to the user. **Ask for explicit approval** before moving to `Ready for development`. Do not move it on your own.

## Phase 3 — `Ready for development` → `In Progress`

- Only issues in `Ready for development` can be started. Verify all sub-issues exist and are linked to the parent.
- Move the parent to `In Progress` when starting. Move each sub-issue to `In Progress` when you start it, and keep the parent's status coherent.
- Comment on meaningful progress, decisions made while coding, and any deviation from the spec. If the spec turns out to be wrong or incomplete, go back to `In specification`, don't improvise silently.

## Phase 4 — `Develop` → `Under Review` → `In PR`

- `Develop`: implementation finished.
- `Under Review`: run the checks (tests, lint, type-check, build, self-review of the diff). Record results in a comment (what was run, outcome). Fix what fails before moving on.
- `In PR`: open the pull request (or link the existing one) and comment with the URL, branch, and commit. Wait for review and merge.
- If review or checks fail at any of these stages and cannot be fixed quickly, move to `Failed` with the reason, fix in `In Progress`, and repeat the flow.

## Phase 5 — Validation

- **No human validation needed** → when checks pass, the PR is merged, and acceptance criteria are met, move to `Done`.
- **Human validation needed** → once the PR is merged, move to `Redy for testing`, and comment with clear steps to test and what to expect. Then wait.
  - Passes → `Done`.
  - Fails → `Failed`. Record why (what was tested, what happened vs expected). Then return to `In Progress` to fix and repeat the flow.
- If any check fails and cannot be fixed, use `Failed` with the reason, not `Done`.

## Who decides what

| Transition | Who |
|---|---|
| Create issue, `Backlog`/`Todo` ↔ | Agent creates; user prioritizes what goes to `Todo`. |
| **Issue metadata (type, priority/severity, project)** | **User decides.** Agent proposes and confirms before setting. |
| `Todo` → `In specification` | Agent, when taking the task. |
| `In specification` → `Ready for development` | **User approves explicitly.** |
| `Ready for development` → `In Progress` → `Develop` → `Under Review` → `In PR` | Agent, automatically as work happens. |
| `In PR` → `Done` (no human validation) | Agent, only with the PR merged, checks passing, and criteria met. |
| `In PR` → `Redy for testing` | Agent, once the PR is merged and human validation is required. |
| `Redy for testing` → `Done` / `Failed` | **Human result.** The agent only records it. |
| `Rejected` / `Duplicate` | Agent proposes; user confirms. |

## Closing a work session

- Leave the issue in the status that reflects reality, never in a stale one.
- Add a final comment: what was done, what's left, and the next step.
- Do not mark `Done` anything that has pending sub-issues, unverified criteria, or failed checks.

## Don'ts

- Do not require a Linear issue for lightweight work unless the user supplies one or explicitly requests tracking.
- Do not treat a feature, bug fix, technical debt, or UI/design change as lightweight just because it requires little code.
- For tracked work, do not start substantive analysis or code before the issue exists in Linear.
- Do not keep decisions only in chat.
- Do not work on a deliverable that has no sub-issue.
- Do not skip statuses to look faster, and do not leave a status stale.
- Do not move to `Ready for development` without the user's explicit approval.
- Do not create an issue without setting **type, priority/severity, and project**.
