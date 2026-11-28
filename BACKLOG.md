# Backlog

## Done
- [2026-11-28] Reconciled the README and the four pattern docs with the code they describe, checked by two read-only audits. No contradicted claims remain.
- [2026-11-28] Added the first CHANGELOG entry, a "What I tried it with" section, an "About this repository" block and an authorship note.
- [2026-11-28] Corrected the Pattern 1 data cap: the extension fetches up to 50,000 cells, not a 1,000-row limit.

## Pending
- Pattern 2 code-level details cannot be checked: the SSE plugin is archived and has no local copy (port, function name, `/v1/chat/completions`, LM Studio only).
- Two Qlik statements in the README (Insight Advisor on client-managed, what Qlik Cloud ships natively) have no specific source link.
- Add a source link or soften "which I understand to be built on RAG principles" (Qlik Answers) in Pattern 3.
- Screenshots of each pattern running in Qlik Sense are still planned.

## Notes
- The code is the source of truth. Where a code repo changes, the docs follow it. Never claim more than the evidence supports.
- Patterns 1 to 3 were first built in 2024 and published in 2026. Git history for Patterns 1 and 3 starts later (2025-04 and 2026-02), so the 2024 date rests on my own statement.
- Pattern 4 stays architecture prose only: no code, no names, no tool list.
- `specs/` is gitignored and holds local handoff notes.
