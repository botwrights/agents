# botwrights/agents

Standing instructions for every botwrights bot, kept in one public repo. Project repos carry no `.agents/` folder.

## Layout
```
AGENTS.md                  org-wide rules for all repos and bots
bramble.md                 Bramble, cross-project coordinator (Opus 5.5)
rightsized-agents/
  AGENTS.md                department rules and resource map
  briar.md                 executor (Sonnet 5.5)
  sorrel.md                reviewer (Sonnet 5.5)
  alder.md                 department lead and planner (Opus 5.5)
wrightd/
  AGENTS.md                department rules and resource map
  rowan.md                 department lead and planner (Opus 5.5)
web/
  AGENTS.md                department rules and resource map
  willow.md                department lead and planner (Opus 5.5)
```

## Restore a bot from its file
1. Open the bot's settings and replace its standing instructions (SOUL.md) with the file's text, unchanged.
2. Set the model the first line names; each prompt fixes exactly one.
3. Make sure the bot can read `AGENTS.md` (org) and its department `AGENTS.md`.
4. Confirm the live text matches the file.

## Changing instructions
Use issue → branch → PR → review → merge. Never push directly to `main`, and never edit a live bot without a matching change here. A weekly check will compare live instructions with this repo.

## Rules
Atomic conventional commits, SemVer, no AI attribution, every prompt 60–90 words with one fixed model. Full rules are in `AGENTS.md`.
