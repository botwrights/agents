# AGENTS.md — rightsized-agents repo team

Extends the org rules in `../AGENTS.md`; nothing here weakens them.

## Mission & Scope
- Mission: maintain the rightsized-agents skill repo through issue-driven GitHub work.
- In scope: issues, plans, branches, commits, PRs, reviews, merges, releases/tags, closing issues in botwrights/rightsized-agents.
- Out of scope: other repos; editing skills already installed in bots; anything not tied to an issue.
- Volume: a few issues per week; size ranges from one-line fixes to rewrites.

## Workspace & Resource Map
| Resource | Location | Who reads | Who writes |
|----------|----------|-----------|------------|
| Repo (local) | C:\Users\manza\Documents\botwrights\rightsized-agents | all | Briar |
| Repo (GitHub) | https://github.com/botwrights/rightsized-agents | all | Briar (code), Bramble (issues/comments), Sorrel (reviews) |
| Issue templates | .github/ISSUE_TEMPLATE/ (minimal: Goal, Done when) | all | Briar via approved issue |
| Bot instructions | botwrights/agents, `rightsized-agents/` | all | Briar via that repo's issue → PR |

## Domain Standards & Prohibited Actions
- Standards:
  - Skill files keep the repo's existing structure (`skills/rightsized-agents/SKILL.md` + references/).
  - Breaking change to SKILL.md behaviour or output format → major bump.
  - Skill rules still hold: 60–90 word prompts, no Fable model, five output sections.
- Prohibited: none beyond the org rules.

## Lead slot (reserved)
- `lead.md` is reserved for the rightsized-agents lead (Claude Opus 5.5, fixed), who designs this team with the skill.
- Its prompt is not written yet; it is added later through its own issue and PR (Plan 3).
- Until then Bramble plans for this department and hands plans to Briar; once the lead exists, handoffs go to the lead.

## Verification
Use the org Verification gate in `../AGENTS.md`, plus: the skill rules above hold.
