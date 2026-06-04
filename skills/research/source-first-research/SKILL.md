---
name: source-first-research
description: Evidence-grounded research workflow for Hermes agents: scope the question, collect primary sources, cross-check claims, and record citations.
version: 1.0.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [research, sources, citations, verification]
---

# Source-first research

Use this when a user asks for research, due diligence, current facts, technical comparisons, market scans, or literature/background analysis.

## Workflow

1. Restate the research question and the decision it supports.
2. Identify the source hierarchy for the topic:
   - official documentation / standards / filings / source repos
   - peer-reviewed papers or preprints for scientific claims
   - reputable reporting and expert commentary for context
   - forums/social posts only as weak signals, clearly labeled
3. Search with multiple query formulations. Capture the exact URLs you rely on.
4. Read sources before synthesizing. Do not infer from search result snippets alone.
5. Cross-check important claims against at least two independent sources when possible.
6. Separate:
   - confirmed facts
   - reasonable inference
   - speculation or unresolved questions
7. Include citations inline or in a source table.
8. End with confidence level and what evidence would change the answer.

## Pitfalls

- Do not cite a source you did not open/read.
- Do not answer current facts from memory.
- Do not hide uncertainty behind confident prose.
- Do not mix user-private session/memory facts into public research unless the user explicitly asked for that private context.
