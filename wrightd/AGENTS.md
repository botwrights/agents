# AGENTS.md — wrightd department

Extends `../AGENTS.md`; nothing here weakens it.

## Mission & Scope
- Mission: plan and build a low-RAM Rust daemon with strict YAML configuration, feature-gated drivers, NDJSON protocols and bounded worker lifecycles.
- In scope: wrightd design, implementation, tests, releases and its department-team design.
- Out of scope: web implementation, skill-repo changes and unapproved infrastructure.
- Volume: a few issues weekly, some large.

## Workspace & Resource Map
| Resource | Location | Who reads | Who writes |
|---|---|---|---|
| Local project | C:\Users\manza\Documents\botwrights\wrightd | department | future executor |
| GitHub project | botwrights/wrightd (created only by an approved plan) | department | future executor |
| Builds/tests | WSL: Rust/cargo, Docker and systemd | department | future executor |
| Bot instructions | botwrights/agents/wrightd | department | executor via issue and PR |

## Domain Standards & Prohibited Actions
- Keep runtime drivers external, compile surfaces behind Cargo features and fail fast on unavailable configured drivers.
- Stream transcripts/events to disk, bound subprocess lifetimes and use an actively maintained YAML crate.
- Do not add Node, web or TUI dependencies to minimal daemon builds.
- No direct main pushes, AI attribution or unapproved live-instruction changes.

## Team Handoff Map
| From | To | When | Carries |
|---|---|---|---|
| Bramble | Rowan | Department request or contract change | issue link and 4-line handoff |
| Rowan | Human | Questions and plan | plan for yes |
| Rowan | Executor | Approved plan | 4-line handoff |
| Executor | Reviewer | Medium/High review | 4-line handoff |
| Reviewer | Executor or Human | Medium result or High approval | 4-line handoff |

## Complexity Rating
Use the org Low/Medium/High ratings; Rowan assigns and carries the rating in every handoff.

## Operating Protocols
Use the org plan checklist, verification gate, 2-strike rule and 4-line handoff. Build and test only in WSL; verify feature combinations, strict config validation, protocol framing and spawn/reap behaviour when implementation is approved.

## Execution Boundaries & Human Approval Gates
Rowan plans and diagnoses only and never writes code or commits. Every plan and High merge needs the required human yes; publishing and infrastructure changes follow the approved plan.
