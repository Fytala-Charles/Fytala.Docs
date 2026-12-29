# Fytala.Docs Feature Requests

Last updated: 2026-12-29

## Request Registry

| ID | Application | Summary | Motivation | Status | Target Version | Owner | Submitted |
|---|---|---|---|---|---|---|---|
| REQ-001 | Fytala.Docs | [Visual architecture and separate activity history](#req-001-visual-architecture) | Make the current design easy to trace | Pending | TBD | Unassigned | 2026-12-29 |

## Request Details

### REQ-001: Visual architecture

Follow a reader from the hub to an engine guide. Identify which repository owns each page, how a change reaches readers and how maintainers detect broken links.

**Acceptance criteria**

- Lead `ARCHITECTURE.md` with a context diagram and one end-to-end flow. Use short captions, label dependencies and distinguish implemented behavior from proposals.
- Keep dated work and test receipts in a separate history such as `DEVELOPMENT_HISTORY.md`. Preserve previous entries, evidence links and incoming references.
- Check both diagrams against the implementation, render them at a narrow width and verify links. Include a short text explanation for readers without diagram support.
