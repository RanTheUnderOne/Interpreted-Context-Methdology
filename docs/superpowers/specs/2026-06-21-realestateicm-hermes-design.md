# RealEstateICM on Hermes — Design

**Date:** 2026-06-21
**Goal:** Ship the `property-matching` ICM workspace into the Hermes `icm-poc` profile so a single Hermes agent runs the 3-stage property-matching pipeline. POC is to be deployed by *talking* to Hermes (it clones its own workspace from GitHub).

## Source of truth
Confluence: *Implementing ICM on Hermes — Route, Instructions, and Principles* (NadlanAi Project space, page 43253761).

## Two-level AGENTS.md (mirrors this repo's two-level CLAUDE.md)

| This monorepo | Hermes `icm-poc` | Role |
|---|---|---|
| root `CLAUDE.md` | `profiles/icm-poc/AGENTS.md` (next to SOUL.md) | **router** → "go to workspace/RealEstateICM" |
| `workspaces/property-matching/CLAUDE.md` | `workspace/RealEstateICM/AGENTS.md` | **brain** — the ICM agent |

- **Profile-root AGENTS.md** — ~5 lines, Hebrew. NOT in git. Placed on server at deploy. Routes the agent into the workspace.
- **Workspace-root AGENTS.md** — ~8 lines, Hebrew. In git, pushed. Bootstraps the property-matching agent (collect → match → assign).

Injection mechanism not yet verified against live Hermes (see Open Risks). Two-file approach is the belt-and-suspenders default per user's mental model.

## Repo
- New repo: `github.com/RanTheUnderOne/RealEstateICM`, **public** (Hermes clones over HTTPS, no token).
- **Workspace = repo root**: contents of `property-matching/` sit at repo top level (AGENTS.md, CONTEXT.md, CLAUDE.md, stages/, shared/, scripts/, skills/, setup/, tests/).
- `CLAUDE.md` kept (for Claude Code); `AGENTS.md` added (for Hermes). Coexist, no conflict.

## Steps
- **C. Local prep** — add workspace `AGENTS.md` + stage a profile-root `AGENTS.md` (as `deploy/AGENTS.profile-root.md` for reference). Surgical; no rename of stages/tests.
- **B. Repo** — create `RanTheUnderOne/RealEstateICM`, push `property-matching/` contents as repo root.
- **D. Voice deploy (deferred)** — tell Hermes (icm-poc) to `git clone` repo into `workspace/`; drop profile-root AGENTS.md; select `RealEstateICM` in WebUI.
- **E. Verify (deferred)** — confirm both AGENTS.md inject; run `setup` + `status`.

## Open Risks
1. **Hermes LLM backend DOWN.** All profiles (icm-poc, adi-helper, default) return `Gemini returned HTTP 404`. Gateway/auth/routing healthy; upstream model misconfigured (should be Deepseek, not Gemini). Blocks steps D + E until user fixes provider in Coolify `hermes-agent` env / config.yaml. Repo build proceeds regardless.
2. **AGENTS.md injection unverified** — exact behavior (one file vs two, default cwd) not confirmed against live agent because of risk 1. Two-file default chosen as safe fallback.
3. **Token org scope** — push targets `RanTheUnderOne`; credential-manager token may be scoped to RinDig. If push fails, fall back to RinDig.

## Out of scope
- Fixing the Gemini→Deepseek backend (user owns; needs Coolify access).
- Any change to the other monorepo workspaces.
