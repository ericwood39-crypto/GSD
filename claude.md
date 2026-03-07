# GSD Framework — CLAUDE.md

## Project Overview
GSD (Get Shit Done) is a context engineering framework for Claude Code.
Solves context rot across multi-session AI projects by maintaining structured
context files that Claude reads at session start.

## Repository
GitHub: github.com/ericwood39-crypto/GSD | Owner: Eric Wood

## Core Workflow
Define → Research → Plan → Execute → Verify

## Context Files
- PROJECT.md — what the project is and current state
- STATE.md — current phase, active tasks, last known position
- REQUIREMENTS.md — validated vs active scope
- ROADMAP.md — phased execution plan
- PLAN.md — current phase task breakdown
- SUMMARY.md — end-of-session log

## Slash Commands
- /gsd:verify-work — verification checklist for current phase
- /gsd:quick — skip research/planning for small tasks
- /gsd:update-state — update STATE.md with current progress

## Rules
- Keep context files under 100 lines per section
- Update STATE.md immediately after any significant decision
- Never delete SUMMARY.md entries — append only
- Verify before moving to next phase — mandatory

## Cowork Adaptation
Adapted for non-code business work in Claude Cowork.
See: Google Drive / Cowork / Context / cowork-gsd-framework.md

## What NOT to Do
- Don't skip Define step — always define what "done" looks like
- Don't move phases without verifying current deliverable
- Don't let context files exceed 100 lines per section
- Don't update STATE.md later — do it immediately
