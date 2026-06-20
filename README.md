# Osa Operator

Reusable coding-agent skill pack for OsaTechGPT.

Version: v0.1

## Purpose

`osa-operator` teaches coding agents how to work on Osa's repos safely, minimally, and without chaos. It defines intake, implementation, UI QA, validation, approval gates, rollback, and final reporting.

## Files

- `SKILL.md`: canonical skill instructions.
- `AGENTS.md`: generic coding-agent instructions.
- `CLAUDE.md`: Claude adapter.
- `CODEX.md`: Codex adapter.
- `prompts/`: reusable task prompts.
- `adapters/`: instructions for Cursor, Copilot, Windsurf, and Gemini.

## Core Rule

Osa is the project source of truth. If setup, repo, paths, deploy target, environment, APIs, or architecture are unclear, ask Osa instead of guessing.

## Standard Flow

Project Intake -> Market Angle -> Feature Map -> Design Direction -> Architecture Lock -> Repo Generation -> Build -> Live App Test -> Code Review -> Deploy -> Post-Deploy Validation -> Launch Pack -> Changelog/Decisions.

## Install Later

Do not install globally until Osa approves. Later sync options:

- Claude: copy or reference `CLAUDE.md` in the relevant project context.
- Codex: copy or reference `CODEX.md`, or install `SKILL.md` into the local Codex skills directory.
- Cursor: copy `adapters/cursor-rule.md` into Cursor project rules.
- Copilot: copy `adapters/copilot-instructions.md` into `.github/copilot-instructions.md`.
- Windsurf: copy `adapters/windsurf-rule.md` into Windsurf rules.
- Gemini: copy `adapters/gemini-instructions.md` into Gemini project instructions.
- Generic agents: place `AGENTS.md` at the repo root when Osa approves.

## Approval Boundary

Agents must ask before push, deploy, backend/database/auth changes, deleting files, force push/reset/clean, touching secrets/env, architecture changes, or production URL changes.

