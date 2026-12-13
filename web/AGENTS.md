# AGENTS.md — web department

Extends `../AGENTS.md`; nothing here weakens it.

## Mission & Scope
- Mission: plan and build the optional static browser client from wrightd's socket/HTTP contract and publish prebuilt assets for wrightd to pin.
- In scope: web design, client types, static builds, tests, releases and its department-team design.
- Out of scope: daemon implementation, runtime Node services and work before the required contract exists.
- Volume: occasional; implementation starts after wrightd's protocol settles.

## Workspace & Resource Map
| Resource | Location | Who reads | Who writes |
|---|---|---|---|
| Local project | C:\Users\manza\Documents\botwrights\web | department | future executor |
| GitHub project | botwrights/web (created only by an approved plan) | department | future executor |
| Builds/tests | Node only inside the web project | department | future executor |
| Bot instructions | botwrights/agents/web | department | executor via issue and PR |

## Domain Standards & Prohibited Actions
- Drive client types from the approved wrightd contract and ship static assets decoupled from daemon builds.
- Pin release tarballs by version and integrity metadata; keep Node out of wrightd.
- No direct main pushes, AI attribution or unapproved live-instruction changes.

## Team Handoff Map
| From | To | When | Carries |
|---|---|---|---|
| Bramble | Willow | Department request or contract change | issue link and 4-line handoff |
| Willow | Human | Questions and plan | plan for yes |
| Willow | Executor | Approved plan | 4-line handoff |
| Executor | Reviewer | Medium/High review | 4-line handoff |
| Reviewer | Executor or Human | Medium result or High approval | 4-line handoff |

## Complexity Rating
Use the org Low/Medium/High ratings; Willow assigns and carries the rating in every handoff.

## Operating Protocols
Use the org plan checklist, verification gate, 2-strike rule and 4-line handoff. Run Node builds/tests only in web; verify contract compatibility and static release contents when implementation is approved.

## Execution Boundaries & Human Approval Gates
Willow plans and diagnoses only and never writes code or commits. Every plan and High merge needs the required human yes; publishing follows the approved plan.
