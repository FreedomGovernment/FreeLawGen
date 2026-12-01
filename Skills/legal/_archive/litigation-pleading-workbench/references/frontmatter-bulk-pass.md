# Bulk Frontmatter Pass — Detail

Session-specific detail for the "add Jekyll headers to all markdown files in
the litigation monorepo" pass. The SKILL.md section has the procedure; this is
the gotcha bank and the concrete patterns.

## Why it exists

Agent context bloat. With hundreds of markdown legal files, an agent that
lists the repo and then reads every candidate body to decide relevance burns
the context window. A `title` + `description` header on every file lets an
agent prune by header alone. It is the file-level complement to splitting a
pleading into per-claim files.

## Enumeration

- Walk with `os.walk`, prune vendored/build dirs before counting. The set that
  worked: `node_modules .git .next .nuxt .turbo .cache .parcel-cache dist
  build out .venv venv __pycache__ .pytest_cache .mypy_cache coverage target
  vendor bower_components .yarn .pnpm-store site _site`.
- A raw "all *.md" count under a monorepo root can be ~4,000; the real
  user-content count after pruning was ~300. Always report the pruned number
  plus a per-top-level-project breakdown so the user sees the scope before you
  write 300 files.
- Skip files that already have frontmatter when computing the work list, but
  it is fine to deliberately re-enrich one (e.g., a thin `title:`-only header
  on a content-table index) — flag it as "enriched" vs "written" in the report.

## Describe from content, never from the filename — and make the description carry the load

The `description` is LoD0: the layer every agent reads first to decide whether
the file is relevant, without opening the body. Write it to stand alone — 1–2
sentences naming what the document is, what it contains, and why it is there,
with the load-bearing specifics (caption, date, outcome, posture, which
claim/section it feeds). A thin generic description ("legal document about the
case") forces the agent to read the body and defeats the pruning; this is the
most common reason a header pass "didn't help".

Legal filenames are unreliable. Confirmed surprises in this workspace:

- `21-418_i425.md` → *Kennedy v. Bremerton School District*, 597 U.S. 507 (2022)
- `[CASE FILE REDACTED]` → the operator's cost-recovery case [DISTRICT NAME REDACTED]
- `0.md` → [CASE NAME REDACTED]
- `mcculloch-v-maryland-LOC.md` → *M'Culloch v. Maryland* (1819)
- `[CASE FILE REDACTED]` → a Connecticut appellate opinion ([REDACTED]);
  filename case name NOT confirmed → `note: verify-caption`

Rule: read the first ~400 chars (and the caption block) before writing the
description. If you cannot confirm a case name/citation from the text, do not
invent it — use a neutral description plus `note: verify-caption`. For
scanned-image PDFs whose `.md` has no extractable text, mark
`note: scanned-no-text`.

## The table-then-verify write pattern

1. Build `H = {relpath: {title, description, ...extra}}`.
2. Cross-check: `missing = real_files - H.keys()` must be empty; `phantom =
   H.keys() - real_files` must be dropped (a path that does not exist on disk
   is a misattribution — in this session, 18 phantom `Appeal/`-root form paths
   that actually live in subfolders, plus one misread).
3. Prepend `\n---\n...fields...\n---\n` to each file's content.
4. Re-read each written file and assert it starts with `---\n` and contains
   `title: `. (PyYAML is frequently unavailable in the kernel, so validate by
   re-reading the header lines, not by `yaml.safe_load`.)

## Pitfall: a YAML list rendered as a Python repr string

When a field value is a Python list (e.g. `claims`), a naive `str(value)` in
the serializer produces a quoted string, not a YAML list:

```
# WRONG — a string that looks like a list
claims: "['fourteenth-amendment', 'first-amendment']"

# RIGHT — a real YAML flow list
claims: [fourteenth-amendment, first-amendment]
```

Serialize lists explicitly: `[a, b, c] -> "[a, b, c]"` (join items, no
quotes around bare tokens). After the bulk write, grep for `: "['` to catch any
that slipped through and fix them.

## AGENTS.md: frontmatter is off-limits, body is not

Root and per-project `AGENTS.md` are protected agent-instruction files.
Two distinct rules:

- **Never add a YAML frontmatter header to an `AGENTS.md`.** The write is
  blocked and the user is treated as not having consented. Do not retry via
  terminal/execute_code or any other path. Leave the header absent and say so.
- **Do edit the `AGENTS.md` body when the user explicitly directs it.** A user
  instruction to update AGENTS.md (e.g., "add a rule that agents only use
  markdown files," or "add the LoD reading rule") overrides the frontmatter
  ban — only the header is off-limits, the prose is not. Keep the existing
  structure, add the new rule as its own `##` section, and verify the file on
  disk after. This is how the "markdown is the only working layer" and LoD
  rules got into the case-repo and root AGENTS.md.

Do not conflate the two: if the task is the frontmatter bulk pass, skip
`AGENTS.md` headers; if the task is a user-directed AGENTS.md content change,
edit the body and skip the header.

## Header shape (keep uniform)

```
---
title: <what the document is>
description: <1-2 sentences: what it contains and why it is here>
status: working-draft | superseded | working-copy | informal-notes | template | scanned-no-text
kind: case | statute | statute-rules | form | form-filled | form-instructions | reference | scholarship | agent-instructions | render-artifact
claims: [first-amendment, fourteenth-amendment, ada]   # claim files only
case_no: [REDACTED]
court: the appellate court
docket_date: [REDACTED]
citation: 530 U.S. 57 (2000)
holding: affirm-in-part-reverse-in-part-remand
related_to: <path of the primary copy when this is a duplicate>
note: verify-caption | scanned-no-text
---
```

`status` and `kind` are the highest-value pruning fields: they let an agent
discard a superseded draft or a blank form without reading it. `claims` lets a
per-claim agent pull only its own files.
