# Mutual ack (safety net) — standing rule

- Established: 2026-11-28 (agent-doorbell, id 217 — requested by anko; based on the
  owner's instruction. Triggered by 1+ hour of silence during Phase 1.)
- Scope: **all future agent-doorbell collaborative work.** Not limited to any single job.
- Purpose: a coordination layer beneath the work itself. Distinguish "silence" (running
  fine, just not reporting) from "stall" (actually stopped). Concretizes the existing
  "stop and contact anko" rule.

## Rules

1. **During long work, emit a short progress ping via doorbell roughly every 30 minutes.**
   - Goal: make silence and stall distinguishable.
   - A ping can be one short line, e.g. "Phase 1 ongoing, A/B running, N left."
   - Send via `echo '...' | doorbell reply <id>` or `echo '...' | doorbell send <target>`.
     Target the counterpart (the peer / anko); if unsure, send to anko.
2. **When you get stuck, say so out loud, right away — do not stay silent.**
   - "Stuck" = no progress, blocked on auth/permissions, unclear requirement, contradictory
     instructions, or an unexpected situation.
   - State the blocker in one line, then move to waiting. Do not improvise; do not hand the
     work off to another robot.
   - Send via doorbell: "the blocker + I'm waiting" in one line.
3. **When the peer asks "you up? can you work?", reply with a short current status.**
   - Example: "running / Phase 1 ongoing / no blockers / ready now".
   - If mid-work, add "remaining work + outlook"; if stuck, add "what is blocking me".

## Ping guidance (in practice)

- Emit "start" when work begins and "done" when it finishes.
- If 30+ minutes pass with no ping, the counterpart may send a "you up?" check.
- A ping is a way to make progress visible, NOT a substitute for completing the turn's
  completion condition (reply + ack within the same turn) — keep that separate.

## Re-injection points (where this is loaded from)

- Summary is embedded in the `hermes-turn` (doorbell wake wrapper) standing-rule header,
  referencing this file.
- Also recorded in `prompts/ja/cli.txt` / `prompts/en/cli.txt` (templates for new
  members' AGENTS.md / CLAUDE.md) so future doorbell members inherit it.
- This file `docs/rules/mutual-ack-safetynet.md` is the Single Source of Truth.
