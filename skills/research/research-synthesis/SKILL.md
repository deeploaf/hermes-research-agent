---
name: research-synthesis
description: Turn collected sources into decision-ready research memos with evidence tables, uncertainty, and next actions.
version: 1.0.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [research, synthesis, memo, reporting]
---

# Research synthesis

Use this after sources have been gathered, or when the user asks for a concise research memo.

## Memo structure

1. Executive summary: 3-5 bullets, no citations omitted for key factual claims.
2. Bottom line / recommendation if the user requested a decision.
3. Evidence table:
   - claim
   - source URL or document
   - evidence excerpt or datapoint
   - confidence
4. Analysis:
   - how the evidence fits together
   - contradictions or gaps
   - assumptions
5. Risks / unknowns.
6. Next actions.

## Style

- Prefer dense, skimmable prose.
- Keep citations close to claims.
- Say "not found" when a source search fails; do not invent missing evidence.
- If data analysis was performed, include enough method detail to reproduce it.
