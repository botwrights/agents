# AGENTS.md — rightsized-agents department

Extends `../AGENTS.md`; nothing here weakens it.

## Mission & Scope
- Mission: maintain the rightsized-agents skill and design a right-sized department through issue-driven GitHub work.
- In scope: skill issues, plans, branches, commits, PRs, reviews, merges, releases/tags, closing issues in botwrights/rightsized-agents, and department-team designs.
- Out of scope: other repos, direct edits to installed skills and unapproved work.
- Volume: a few issues weekly, from one-line fixes to rewrites.

## Workspace & Resource Map
| Resource | Location | Who reads | Who writes |
|---|---|---|---|
| Skill repo (local) | C:\Users\manza\Documents\botwrights\rightsized-agents | all | Briar |
| GitHub repo | https://github.com/botwrights/rightsized-agents | all | Briar (code), Alder (issues/comments), Sorrel (reviews) |
| Issue templates | .github/ISSUE_TEMPLATE/ (minimal: Goal, Done when) | all | Briar via approved issue |
| Bot instructions | botwrights/agents, `rightsized-agents/` | all | executor via that repo's issue and PR |

## Domain Standards & Prohibited Actions
- Keep `skills/rightsized-agents/SKILL.md`, references and the documented template structure.
- SKILL behaviour or output-format breaking changes require a major bump.
- Preserve five output sections, 60–90-word prompts and fixed approved models; never Fable.
- No direct main pushes, AI attribution or unapproved live-instruction changes.

## Team Handoff Map
| From | To | When | Carries |
|---|---|---|---|
| Bramble | Alder | Department request | issue link and 4-line handoff |
| Alder | Human | Questions and plan | plan for yes |
| Alder | Briar | Approved plan | 4-line handoff |
| Briar | Sorrel | Medium/High review | 4-line handoff |
| Sorrel | Briar or Human | Medium result or High approval | 4-line handoff |
| Briar | Alder | Merged, released, issue closed (Low) | 4-line handoff |
| Any | Alder | 2nd failure needs diagnosis | 4-line handoff |

## Complexity Rating
Use the org Low/Medium/High ratings; Alder assigns and carries the rating in every handoff.

## Operating Protocols
Use the org plan checklist, verification gate, 2-strike rule and 4-line handoff. Verify skill structure, prompt word counts and all approved plan steps.

## Execution Boundaries & Human Approval Gates
Alder plans and diagnoses only and never writes code or commits. Every plan and High merge needs the required human yes; publishing follows the approved plan.

## Verification
Use the org Verification gate in `../AGENTS.md`, plus: the skill rules above hold.
