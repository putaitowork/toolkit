# Changelog

Quarterly refresh log. Each artifact is tagged independently
(e.g., `ai-copy-fingerprint-audit-2026-05`).

## ai-copy-fingerprint-audit

### 2026-05-11 (rename)

- Renamed from `fingerprint-audit` to `ai-copy-fingerprint-audit`
  for naming clarity. Distinct from any future fingerprint-style
  skills (code, image, data) that may join the toolkit. Folder,
  YAML `name`, install paths, and tag prefix all carry the new
  name. Old tag `fingerprint-audit-2026-05` kept for history;
  new tag `ai-copy-fingerprint-audit-2026-05` is the canonical
  pin going forward.

### 2026-05 (initial release)

- First release of the AI tells review skill.
- Pattern catalogue grounded in Wikipedia's "Signs of AI writing"
  essay (a living document maintained by Wikipedia editors).
- Catalogue organised by reviewer action (one-pass scans, read-
  aloud checks, structural patterns, verify-or-delete) rather
  than by tell type, so each pass takes a different kind of
  attention.
- Currency notes for May 2026: active vs trained-out tells, with
  dated peaks where known.
- Three install paths: Claude Project, local Claude Code skills
  folder, or system-prompt slot.

Next refresh planned: 2026-08.
