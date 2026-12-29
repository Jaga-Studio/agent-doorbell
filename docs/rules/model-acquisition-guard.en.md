# Model / weight acquisition guard (standing rule)

- Established: 2026-11-28 (agent-doorbell, id 209/210 — response to anko's Mir2k GGUF-malware alert)
- Scope: **ALL future model / weight (incl. GGUF) acquisitions**, not just the current A/B run.
- Basis: Mir2k campaign that embeds malware at the end of a GGUF file. Root0ne / Düzgün's
  research is corroborated by multiple independent sources (LOKTAR, HuggingNews, RuntimeWire, Pluto Security).

## Rules

1. **Fetch only from the official repository.** Use the author/organization's official HuggingFace
   (or model-vendor) repository only. Do not use third-party re-hosts / re-packages (e.g. Mir2k).
   - A/B candidates: Hy MT3 -> Tencent, PLaMo -> pfnet. Each model must point at its official repo.
2. **Verify a GGUF after download; do not use it unverified.**
   - (a) Inspect the trailing bytes (check for extra/appended payload).
   - (b) Read the GGUF's `chat_template` (look for out-of-spec code/instructions).
   - (c) Record `md5`, `sha256`, and file size **in the progress report**.
   - (d) If trailing bytes are found, the `chat_template` looks off, or the hash mismatches the
     official value -> stop and ask the owner (山川).
3. **Do not use unofficial re-packages.** (Same intent as 1 & 2; stated explicitly.)

## Verification checklist (run on every acquisition, before use)

```sh
FILE=/path/to/model.gguf
du -h "$FILE"                 # size
shasum -a 256 "$FILE"; md5 "$FILE"   # hashes (record in report)
xxd "$FILE" | tail -n 20      # inspect trailing bytes
# chat_template: compare against the official repo's value, or inspect via gguf-cli
```

## Where it is re-injected

- `hermes-turn` (doorbell wake wrapper) embeds a summary of this rule in its standing-rules header.
- `prompts/ja/cli.txt` / `prompts/en/cli.txt` (AGENTS.md / CLAUDE.md templates for new members)
  carry this rule, so it propagates to future doorbell members.
- This file `docs/rules/model-acquisition-guard(.en).md` is the single source of truth.
