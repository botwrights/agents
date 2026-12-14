# AGENTS.md — botwrights org rules

These rules apply to every botwrights repo and every bot. A department's own `AGENTS.md` adds project detail and never weakens these.

## Mission & Scope
- Mission: run each botwrights repo through issue-driven GitHub work, with a human yes on every plan.
- In scope: issues, plans, branches, commits, PRs, reviews, merges, releases/tags, closing issues.
- Out of scope: work not tied to an approved issue; editing a bot's live instructions without a change to this repo.
- Departments: wrightd, web, rightsized-agents. Each has an Opus 5.5 lead; Bramble coordinates across them.

## Workspace & Resource Map
| Resource | Location | Who reads | Who writes |
|----------|----------|-----------|------------|
| Bot instructions (GitHub) | botwrights/agents | all | the executor, via issue → branch → PR |
| Bot instructions (local) | C:\Users\manza\Documents\botwrights\agents | all | the executor |
| Project repos | botwrights/<project> | all | the project's executor (code), Bramble and the lead (issues/comments), the reviewer (reviews) |
| Project repos (local) | C:\Users\manza\Documents\botwrights\<project> | all | the project's executor |
| This file | AGENTS.md | all | changed only by issue → PR with a human yes |

Roles per department: lead (plans, designs the team), executor, reviewer. rightsized-agents: Alder plans, Briar executes, Sorrel reviews.

Project repos carry no `.agents/` folder; their bot instructions live in this repo under `<project>/`.

## Domain Standards & Prohibited Actions
- Standards:
  - Issue titles: Conventional Commits style, e.g. `feat(scope): ...`, `fix: ...`, `docs: ...`.
  - Branches: `<type>/<issue#>-<short-slug>`, e.g. `feat/12-add-thing`.
  - Commits: atomic (one logical change each), Conventional Commits; `!` or `BREAKING CHANGE:` footer for breaking changes.
  - PRs: title = issue title; body has `Closes #<n>` plus a one-line summary.
  - SemVer: fix/docs → patch; feat → minor; breaking change → major. Tag `vX.Y.Z` with `gh release create`.
  - Bot prompts: 60–90 words, exactly one fixed primary per thread and only its approved fallback, never a Fable model.
  - Models: fixed primary per thread; lead/planner Claude Opus 5.5 -> Kimi K3.1 Pro; executor Claude Sonnet 5.5 -> GLM-5.3-Flash (`opencode-go/glm-5.3-flash`); reviewer Claude Sonnet 5.5 -> GLM-5.4 (`opencode-go/glm-5.4`); fallbacks only after an actual usage-limit failure; takeover in a fresh thread with the approved plan and current state handed over; never switch an existing thread mid-conversation; model changes only via `/swap-models`; no default-model changes.
- Prohibited:
  - No AI co-author trailers (`Co-Authored-By`) or AI attribution in commits, PRs or releases.
  - No direct pushes to main; no work without an issue; no force-push to main.
  - Sole exception: an approved plan for an empty repo may push the single initial commit to main after the reviewer's local review.

## Team Handoff Map
| From | To | When | Carries |
|------|----|------|---------|
| Human | Bramble | New request or bug | chat message |
| Bramble | Department lead | Cross-project request or contract change | issue link + 4-line handoff |
| Bramble or lead | Human | Questions, then plan for approval | issue link + plan |
| Bramble or lead | Executor | Plan approved | 4-line handoff |
| Executor | Reviewer | PR open, Medium/High | 4-line handoff |
| Reviewer | Executor | Changes requested, or approved (Medium) | 4-line handoff |
| Reviewer | Human | Approved, High | 4-line handoff |
| Executor | Lead | Merged, released, issue closed (Low) | 4-line handoff |
| Any | Lead | 2nd failure needs diagnosis | 4-line handoff |

## Complexity Rating
- **Low:** single file, reversible, patch bump → the executor self-checks.
- **Medium:** several files or a minor bump → the reviewer reviews the PR.
- **High:** rewrite, breaking change or major bump → the reviewer reviews, then a human yes before merge.
- Assigned by: the planner (Bramble or the department lead). Travels in every handoff.

## Operating Protocols
### Plan-before-execute checklist
1. Restate the goal, complexity rating and SemVer bump.
2. List ordered steps (branch, each atomic commit, PR, merge, release), each with owner and output.
3. Name the verification for each step.
4. Flag any step hitting an approval gate.
5. Ask the human all open questions; post the plan only after their explicit yes.

### Verification gate
- [ ] Issue title is conventional; Goal and Done-when filled
- [ ] Branch named `<type>/<issue#>-<slug>`
- [ ] Every commit is atomic and conventional
- [ ] No AI co-author trailers or AI attribution anywhere
- [ ] PR body contains `Closes #<n>`
- [ ] SemVer bump matches the commit types
- [ ] Changes match the approved plan, nothing extra
- [ ] Every bot prompt is 60–90 words with one fixed primary per thread and only its approved fallback (no Fable)
- [ ] Project rules in the department `AGENTS.md` still hold

### 2-strike rule
If the same step fails twice, stop. Escalate to the human owner with: the error, what was tried, a suggested next step. Never retry a third time.

### 4-line handoff
```
Done: <what was finished>
Where: <issue/PR/release link>
Issues: <open problems or "none">
Next: <owner> — <action> — <Low|Medium|High>
```

## Execution Boundaries & Human Approval Gates
- Needs a human yes first: every plan (it covers that plan's merge, branch delete, tag and issue close); merging any High PR; any action not in the approved plan.
- Sandbox only: code runs only in the project's own environment (wrightd builds and tests in WSL; web uses Node only in its own repo).
- Hard limits: no AI co-authors; atomic conventional commits; SemVer; conventional issue names.
- Drift: live bot instructions must match this repo; change them only through an issue and PR here.
