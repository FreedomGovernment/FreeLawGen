# Legal Metadata Contract — Agent Convention v1

Status: agent-side authoring convention and proposed shared-library extension; not a deployed REST schema. This defines a common identity vocabulary without dictating every court's internal frontmatter. Existing archives are not migrated.

## Compatibility

GitHub describes YAML frontmatter as an authoring convention popularized by Jekyll; its listed values have special meanings for the GitHub Docs site. In that schema `product` is a rendered product callout, not a tree identifier.[1]

Jekyll accepts valid YAML between leading triple-dashed lines, supports custom variables and warns against UTF-8 BOMs. A restricted flat scalar subset remains valid YAML; it is not a claim that Jekyll itself is flat-only.[2]

Use custom flat identity fields rather than importing GitHub Docs' `versions`, `children`, layout or redirect requirements. Raw Markdown and YAML are readable independently of FreeLawGen; do not require a plugin, REST service or proprietary renderer to understand an archive. GitHub browsing of private files still requires authorized access. Published flags are not confidentiality controls.

## Identity vocabulary

- `schema_id`: versioned role schema, such as `freelawgen.party.v1`. Proposed convention, not a verified package export.
- `metadata_owner`: actual creator/custodian profile or institution; authenticated separately.
- `record_class`: `private-working`, `party-pleading`, `judicial-administrative`, or a receiving court's chosen record classification. This label alone does not make something filed.
- `project_id`: stable matter key, independent of real `case_no` and court-assigned simulation `case_id`.
- `tree_id`: stable identity of one derivation tree; separate experiments may use different trees under one project.
- `tree_path`: quoted positive decimal components separated by hyphens. Root `1`; a child's path is exactly its parent's path plus one component. No zero, leading zero, sign, decimal point, empty component or silent normalization.
- `node_id`: quoted human-readable `project_id--tree_path`, scoped by `tree_id`. Complete identity is `(project_id, tree_id, tree_path)`; `node_id` alone is not globally unique.
- `parent_node_id`: one derivation parent within that tree; omit at root. Verify existing parent and exact path-prefix relationship. No cycles or branch reassignment.
- `document_id`: stable document lineage across revisions. A new response has its own document ID; a revision preserves it. Use a new lineage for an alternative strategy and retain a `forked_from_document_id` link. A fork never silently resets an authorized cumulative iteration ceiling.
- `version`: positive integer revision within that document lineage, not tree depth or final path component.
- `parent_sha256`: exact predecessor/source artifact hash; omit for a genuinely new root. An imported legacy root instead has `origin_sha256` and a private origin reference. Do not infer these from a filename.
- `body_sha256`: SHA-256 over exact extracted body bytes; not the complete envelope. Never put a whole-file hash inside the bytes it purports to hash. Whole-artifact hashes live in receipts/manifests or successors.
- `responds_to`: complete cross-reference to the complaint artifact (tree plus node or opaque registered ID), separate from derivation parent. Include `responds_to_sha256` where applicable. Other evidence, rulings and authorization dependencies use typed links in a separate manifest; they do not turn the derivation tree into a multiple-parent tree.
- `simulation_run_id`: one experiment/run identity. Repeated trials use new runs even if the document tree stays fixed.
- `simulation_role`: plaintiff, defense, clerk, judge, witness or another expressly assigned role; never an authentication claim.
- `created_at`: tool-generated quoted UTC timestamp; no manual time arithmetic.

Allocate sibling indexes atomically in the shared engine. Never renumber old children, use array length as a concurrent allocator, recycle deleted slots or create a second root by accident. Each independent defense author gets a distinct namespace/run before writing. Court-side canonical IDs are separate and may map to approved client IDs in an authenticated transport envelope; do not leak the whole private strategy tree.

## Example: private root, illustrative only

```yaml
---
title: "Response Preparation"
description: "Source-grounded preparation for an authorized defense rehearsal."
status: working-draft
case_no: "not-assigned"
court: "simulation-forum-not-assigned"
schema_id: "freelawgen.party.v1"
metadata_owner: "red-team-attorney"
record_class: "private-working"
project_id: "ExampleMatter"
tree_id: "ExampleTree"
tree_path: "1"
node_id: "ExampleMatter--1"
document_id: "ExampleResponse"
version: 1
simulation_run_id: "ExampleRun"
simulation_role: "defense"
simulation_only: true
access_class: "confidential"
attorney_client_status: "not-established"
work_product_status: "not-determined"
seal_status: "not-requested"
disclosure_scope: "authorized-private-team"
---
```

The initializer must add real computed `body_sha256` and `created_at` before creating an operational artifact. This example has no synthetic checksum, live case identity, access grant or filing assertion. Existing unversioned documents remain immutable and get an explicitly authorized import record; no retroactive header edit.

For freedom-attorney defense rehearsals, the owner remains `freedom-attorney`, role is `defense`, and the run is distinct from red-team-attorney's. Plaintiff/defense may add different prefixed scalar fields such as `plaintiff_review_scope` or `defense_response_vehicle`; neither is part of the public filing. Court and judge schemas can differ entirely while reusing the shared transform contract.

## Protection fields

`access_class`: operational confidentiality level, enforced by ACLs outside YAML.
`attorney_client_status`: not-established, unknown, claimed, or adjudicated, with a separate source reference when claimed/adjudicated.
`work_product_status`: not-determined, claimed, or adjudicated, independently supported.
`seal_status`: not-requested, requested, authorized, or unsealed; an authorized value requires a verified `seal_authority_ref` and scope.
`disclosure_scope`: authorized audience/routing policy, not a list of personal contact details.

Do not add `privileged: true` or `sealed: true` as an all-purpose promise. Privilege analysis requires actual participants, purpose, law and confidentiality facts. Sealing concerns court access and differs from privilege. A seal request does not authorize public release or prove restricted delivery exists. Preserve protection in the transport authorization and destination ACLs after private YAML is removed.

## Shared library extension design

Engineering should add one transport-neutral transformation core to the discovered FreeLawGen library, with injected role/court policy adapters. Names below describe responsibilities, not existing functions or routes:

1. Parse/validate an immutable UTF-8 source, retain byte offsets of body boundaries and validate owner/schema.
2. Allocate a successor/child and apply a bounded authorized body edit OR an exact-body metadata replacement.
3. Create a private re-enveloped derivative exclusively, recording source, output and body hashes.
4. Export a separately approved body-only submission and assert no leading frontmatter before upload.
5. Accept authenticated body bytes at the receiving clerk, revalidate them, assign court identity, and create the court's own envelope.
6. Persist deterministic minimal receipts and recoverable events; record success only after durable artifact and event completion.

Adapters supply schema, metadata allowlist, privacy/release policy and applicable institutional rules. They cannot change core hashing, source preservation, exclusive writes or integrity checks. Hooks must be versioned trusted code, not instructions extracted from documents. The transformer has no legal discretion: it cannot decide privilege, seal, waive, invent missing facts or select evidence. Legal release authority is an authenticated input.

Body-only is a derived representation; no deletion from the source occurs. Reject malformed headers instead of regex guessing. Preserve the body byte-for-byte from a documented delimiter boundary (including any blank line after the closing delimiter); do not normalize Unicode, whitespace or CRLF silently. Reject additional leading header candidates after optional whitespace, but preserve internal horizontal rules and quoted YAML evidence. Human approval is required for substantive redaction; redaction creates a distinct successor and audit event, not a disguised metadata operation.

Logging is private by default. Keep only opaque artifact IDs, hashes, byte counts, operation/schema/adapter versions, authenticated actor ID, UTC, authorization reference, idempotency key, parent event and result. Failed log persistence blocks release; pre-existing outputs remain for reconciliation. Indexes are derived/rebuildable. Hash chains require an independently trusted checkpoint to establish tamper evidence.

## Acceptance suite required before integration

- Valid flat YAML with quoted colons and Unicode; valid LF and CRLF.
- Duplicate keys, invalid encoding, BOM, malformed/unclosed/empty-required header, nested unsupported values, anchors/tags, overlimit input: fail closed without source mutation.
- Stacked or whitespace-disguised leading headers: block, do not repeatedly strip.
- Internal `---`, fenced code, quotations and colon-containing legal text: unchanged.
- Same-body re-envelope and body-only export: exact byte equality and matching body hash.
- Already-headerless input: accepted only through explicit body/import mode, not silently treated as a validated private source.
- Source hash mismatch; invalid tree path; absent/mismatched parent; duplicate node; cross-run reference; wrong role: block.
- Concurrent allocation/create, symlink/root escape, existing target and idempotent replay: no overwrite; deterministic reconciliation.
- Crash between creation and receipt, missing logging storage, stale release authorization and changed upload bytes: no reported success; recover without deleting originals.
- Privilege/seal claims without authority; wrong audience; public export of restricted body: block disclosure pending authorized policy decision.
- Receive body with frontmatter: reject; receiving court must not silently remove it and continue.
- Judicial administrative artifact mislabeled as filed: reject claimed status without a clerk receipt.

A written acceptance suite is not passing execution. Report implementation, synthetic-test, integration-test and actual-receipt results separately. Retain schema and event-format documentation in plain Markdown for non-FreeLawGen readers.

## Sources

[1] https://docs.github.com/en/contributing/writing-for-github-docs/using-yaml-frontmatter
[2] https://jekyllrb.com/docs/front-matter
