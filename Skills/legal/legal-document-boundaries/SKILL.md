---
name: legal-document-boundaries
description: "Use when handling legal YAML, versions, or filing."
version: 0.1.0
author: Captain, Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [legal, yaml, provenance, simulation]
    related_skills: [civil-complaint-response, attorney-client-privilege]
---

# Immutable Legal Documents and Metadata Boundaries

Use for every legal document revision, metadata replacement, strategy branch, simulation submission, or court-record export. This is an agent-side contract and reference integration design; it does not claim that a deployed FreeLawGen API or filesystem guard enforces it.

## When to Use

Load for legal YAML authoring, immutable revision, private-to-court export, recipient metadata replacement, or strategy-tree naming. Do not use this contract as authority to upload or to change a court's own rules.

## Ownership first

Maintain three different artifacts:

1. Private source: original legal body plus the producing role's YAML. Preserve it forever; do not overwrite, move, rename, truncate, or replace its header.
2. Submission derivative: only the approved body bytes, no frontmatter. Create it client-side before any transmission. Retain private provenance locally; transmit only the minimal authenticated filing envelope required by the receiving court.
3. Court record: clerk-owned artifact with that court's own internal metadata and exact received body. The clerk does not receive or copy the attorney's YAML. Each court chooses its schema; the common library supplies transformations and checks, not the court's law or complete system.

A judge's private Administrative Records are not the official case docket. Every Court Record (pleading, motion, evidence filing, order, opinion, decision, judgment, notice and record correction) must go through the Clerk. Judges transmit authorized decision bytes through the clerk boundary; parties never browse judge administrative folders. Administrative notes do not silently become filed rulings.

## Private YAML convention

Use Jekyll-style delimiters at byte zero, valid UTF-8 without BOM, one flat mapping, unique simple keys and scalar values. End `---` on its own line, then a blank line, then Markdown. Quote strings, including identifiers, tree addresses, case numbers and timestamps; retain actual integers/Booleans when the versioned schema requires them. No aliases, anchors, tags, merge keys, nested collections or multiline scalars in this restricted authoring profile. This restriction is our interoperability choice, not a claim that all YAML/Jekyll/GitHub parsers lack richer types.

Private legal files require `title`, semantic `description`, `status`, quoted `case_no`, and `court`. Do not invent a case number or tribunal; use explicit unknown/not-applicable values in research artifacts. Titles match the body H1. Keep draft status and editorial provenance in YAML, not a pleading appendix. Removing a header never certifies factual accuracy, lawful disclosure or filing readiness.

Read `references/MetadataContract.md` for the proposed v1 extension and acceptance tests. Shared identity fields use `schema_id`, `project_id`, `tree_id`, `tree_path`, `node_id`, `parent_node_id`, `document_id`, `version`, `parent_sha256`, `body_sha256`, and `simulation_run_id`. Keep role schema separate using `metadata_owner` and `record_class`. These new fields are an agent-side convention until the deployed consumer validates them; do not claim they are already supported API fields.

Use `project_id` for the matter identifier, not GitHub Docs' `product` callout. Tree paths are positive decimal child indexes joined by hyphens; the root is `1`. Quoted example `ExampleMatter--1-6-2` is a readable node locator scoped to `tree_id`, not a permission, docket number, revision count or hash. Every node has one parent; independent citations and `responds_to` links are cross-references, not extra parents. Separate document revision, strategy branch and simulation run. Numeric path ordering is component-wise, not raw lexicographic sorting. Never infer a tree path from a legacy filename. Initialization needs an explicit root and provenance record.

Role metadata may differ. Plaintiff uses `metadata_owner: "freedom-attorney"`; defense uses `metadata_owner: "red-team-attorney"`; a primary-agent defense rehearsal retains its real owner and adds `simulation_role: "defense"`. Never impersonate the red-team profile through the owner field. Role-specific fields must be namespaced with a flat prefix and dropped at filing.

## Protection metadata is not legal protection

Keep `access_class`, `attorney_client_status`, `work_product_status`, `seal_status`, `seal_authority_ref`, and `disclosure_scope` distinct. Values record unknown, claimed, requested, authorized or adjudicated states as applicable, with verified authority references. AI involvement does not create an attorney-client relationship. A claim label is not a privilege ruling. A sealing request is not an order; restricted local storage is not a sealed court filing. Never reduce restrictions because a header was stripped or a destination profile has a judicial title. A submitted body can remain confidential after all metadata is removed.

Privilege grounds and strategy stay in authorized private storage, not logs or the public tree label. Even a filename, description, hash or branch relationship can reveal sensitive information. Public exports get separately approved identifiers and redactions. `published: false` is not access control. No public GitHub publication is authorized merely because the format renders there.

## Deterministic transformation contract

1. Locate the real shared FreeLawGen package and inspect its exports/tests. Require the shared engine for parse, validate, immutable creation, body extraction, re-envelope, hashing and receipts. Role/court adapters may add schema and release policy but may not override core integrity, authentication or create-only gates. Do not invent an endpoint or deploy a parallel regex helper and call it FreeLawGen.
2. Resolve source identity, source hash, schema version, allowed transformation and target ownership before running. Reject stale hashes, malformed/duplicate YAML, unsafe paths/symlinks, invalid UTF-8, unbounded input and unsupported metadata instead of guessing. Parse only the leading frontmatter; never globally remove Markdown horizontal rules, evidence excerpts or fenced examples.
3. Metadata replacement is a NEW artifact: source -> parsed header + exact body -> validate recipient-owned new header -> serialize header + exact body. Do not merge arbitrary sender fields. Lossless body equality and body SHA-256 must hold for metadata-only changes. A legal-body edit is a separately identified successor operation with a diff and author authorization.
4. Filing is a different operation: source -> exact body -> privacy/release gate -> metadata-free validator -> exclusively created local submission derivative. Preserve remaining body bytes, including legal citations and horizontal rules. Reject an ambiguous second leading header, a disguised BOM/whitespace-prefixed header or incomplete header. Do not recursively strip until it passes. Flag leaked metadata later in the body for review; do not automatically delete substantive evidence containing YAML.
5. Final client-side byte check occurs immediately before upload. The checked immutable bytes are the bytes transmitted; forbid hooks from modifying them afterward. Require hash/length binding between release, upload and receipt. The server independently rejects forbidden frontmatter as defense in depth; it does not act as the primary privacy scrubber.
6. Allocate IDs, indexes, versions, iteration counts and UTC timestamps with deterministic code under a lock/transaction. Create with exclusive semantics; a pre-existence check followed by an ordinary write is not race-safe. On collision stop or reconcile a verified identical idempotent result, never overwrite or invent a suffix.
7. Write minimal durable events: event ID, operation, authenticated actor, schema/adapter version, source/output opaque IDs and hashes, body hash/length, parent event, UTC time, authorization reference, idempotency key and result. No pleading text, medical information, private metadata values, secrets or private paths in shared logs. Private logs still need scoped access. Chained hashes detect changes only relative to trusted anchors; they do not alone prevent tampering.
8. A failure to persist the success receipt means incomplete, not successful filing. Retain artifacts, record recovery where possible, and block release until reconciled. Retry idempotently after crashes. Never erase an orphan artifact or falsely claim a transaction exists.
9. Receiver independently validates authentication, authorization and body hash; assigns its own court IDs/routing/status; preserves exact received bytes; and creates its own envelope. Optional public lineage comes from an approved transport allowlist, never the full private tree.

## Non-destructive editing

Every document change, including one-word corrections or YAML changes, creates a new successor. Preserve the user-edited source byte-for-byte; do not demote the newest source into an obsolete backup. A backup alone is not permission to rewrite a legal document. Explicitly updated active configuration pointers (for example SOUL.md) are different: preserve a complete verified historical snapshot before an authorized protected-tool update. Do not bypass approval through a script or alternate path. Existing legal archives and court records are never migrated by a persona change.

### The Successor Rule is Absolute
You must NEVER use the `patch` or `write_file` tools to edit an existing legal document in place. Doing so is a destructive edit that destroys the immutable litigation tree. Even if the Captain explicitly asks you to "put this into paragraph 1 of the file", you must STILL generate a brand new successor document (e.g., creating `Complaint.2nd.13.md` from `Complaint.2nd.12.md`). There are zero exceptions to the successor rule for legal pleadings.

## Verification

Require tests for LF/CRLF, Unicode, quoted colons, duplicate keys, BOM, malformed and stacked headers, embedded horizontal rules/fences, metadata-only body equality, source immutability, existing target, concurrent writers, symlink escape, wrong-role schema, seal request without authority, log failure, crash/retry, forged actor, cross-run access and upload-byte mismatch. Test plain Markdown already lacking frontmatter under an explicit import mode; no magic headers are needed to browse it.

Retain a plain Markdown schema reference, immutable artifacts, manifests and documented log format so users can inspect/rebuild without proprietary services. Generic GitHub rendering/Jekyll compatibility does not require GitHub Docs' site-specific schema, and a Markdown archive is not automatically a Jekyll site. Report schema validity, rendering tests, persona compliance and implemented enforcement separately.

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
