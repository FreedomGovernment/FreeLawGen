---
name: litigation-pleading-workbench
description: "Use when planning, splitting, or context-pruning litigation matters. Build grounded case plans, claim workspaces, and LoD audits."
version: 0.2.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [legal, litigation, pleadings, litigation-workbench, context-management]
    related_skills: [grounded-citations, document-to-action-items]
---

# Litigation Pleading Workbench

Split a large working pleading (complaint, brief, petition) plus its supporting
filings into a per-claim directory of working-draft files, so the live
conversation context stays small while the full argument base stays intact on
disk. A class-level workflow for the attorney profile: this profile works a
real multi-claim, multi-appeal case and the pleadings are long enough that
carrying them all in-context is wasteful.

Load `legal-document-boundaries` before revising or exporting a legal artifact.
Every document edit creates an immutable successor, including metadata-only edits.
Keep truthful draft/review status in private YAML, not pleading-body watermarks.
Never equate a clean document with filing authority or an actual filing event.
Private YAML is removed only in a separately created client-side submission;
the receiving Clerk assigns its own metadata. Preserve every source unchanged.

## When to Use

- The user asks to "create a directory and put the claims in separate files"
or otherwise split a pleading/complaint/brief by claim to save context.
- A single working pleading exceeds a few hundred lines and you need to work
  on one claim at a time without re-reading the whole thing each turn.
- You must produce a per-claim claim-status map (reversed / affirmed /
  preserved / not considered) tied to a specific appellate disposition.
- For short advocacy passages and discussion of constitutional analogies, use the bounded revision procedure below; do not require a whole-case intake for a sentence rewrite.
- For public descriptions of litigation, livestream introductions, and case-development announcements, use the public-facing advocacy procedure below to preserve the user's forceful voice without overstating a ruling.
- Don't use for producing a filing-ready document without separately checking the court's local rules, controlling order, and filing requirements.

## Pleading-only delivery and token-efficient editing

1. Before drafting, build a compact actor–event–source–status map: distinguish the plaintiff's assertions, the opponent's characterizations, partial photograph/OCR transcriptions, verified court records, and legal authority. Identify the specific conduct and party responsible for each proposed count; a later judgment-address correction does not prove an earlier notice defect. For monetary relief, separate penalties assessed, remediation costs, interest, unpaid balance, and money actually collected; a money award proves neither payment nor the punitive share. Then produce usable pleading text, not an annotated research packet: keep source inventories, factual follow-up instructions, AI disclaimers, and review checklists out of the body. Place draft status in private YAML and concise actionable gaps in the reply or a separately requested research artifact; do not confuse clean formatting with filing authority.
2. Keep one explicitly designated current complaint plus immutable predecessor history by default. Locate the affected heading or paragraph with `search_files`, then use bounded `read_file` ranges for that section and any dependent incorporation or relief clauses. Reuse current source passages and verified authorities already obtained; do not repeatedly load the entire pleading for a local citation update. Split physical files only when requested or when recurring whole-count work justifies an explicit assembly workflow; otherwise splitting creates synchronization work instead of saving it.
3. Prepare a bounded change list and patch only the affected paragraphs. Read the whole source for a genuine whole-document rewrite, not every follow-up edit. When a complete baseline is already available for mechanical checks, compare unchanged paragraphs programmatically and return only changed identifiers and pass/fail results, not full document bodies, repository status dumps, or repeated diffs.
4. Resolve version roles before writing: identify the immutable source and a new unused successor destination. The standing preservation rule requires a successor for every edit; do not infer permission to overwrite from shorthand requests to edit the current complaint. Do not silently make the highest-numbered complaint an obsolete backup. If the instructions genuinely conflict about which file is authoritative, ask one short path question rather than producing competing current copies.
5. Verify changed text and affected references after each bounded edit; reserve comprehensive substantive consistency review for the final assembly or a requested whole-document pass. Preserve expressly provisional numbering during drafting, but finalize consecutive numbering and all incorporation references when preparing the filing version. Separate mechanical cleanliness from verification of amendment authority, claim availability, signature, service, and export requirements.
6. Report the exact edited path, the material changes, and only actionable remaining blockers. Do not repeat the legal research as a completion report. After interruption or failure, distinguish prepared text, confirmed writes, and verified artifacts; never describe a planned backup or cleanup as saved.

## Inputs You Need First

Choose inputs by posture. For a first amended complaint, locate the controlling amendment order and live docket, available pleadings and factual records, and the client's explicit account; for a post-remand claim-status map, also read the controlling appellate disposition and any briefs or petitions needed to distinguish preserved from dismissed theories. Read each material source in full before creating claim files or making a fresh claim-status determination. If the original pleading is unavailable or the client expressly rejects it as a source, proceed from independently sourced facts and attributed client assertions rather than making that pleading a prerequisite. Record that earlier theories cannot be inventoried; do not invent the missing order's deficiencies or silently treat unreviewed theories as abandoned. For a bounded successor revision using an expressly designated template, follow the narrower procedure below; do not imply that inherited source attributions or filing authority were independently reverified.

## Procedure for expressly requested claim workspaces

This procedure creates research workspaces, not filing text. For edits to an existing complaint, use the pleading-only delivery procedure above instead; scope notes and status tables belong only in the requested workspace.

1. **Create the directory** as a sibling of the master file, e.g.
   `Documents/Complaint.SecondAmendment/` when the master is
   `Documents/Complaint.SecondAmendment.md`. One file per claim, named after
   the claim (e.g., `14A.md`, `1A.md`, `ADA.md`).
2. **Read every input in full first** (use `read_file` with offset/limit to
   page through long files; the line-numbered output is fine to work from).
3. **Per claim file, write:**
   - A **scope note** at top: what this file covers, that it is a working draft
     not a pleading, and that it must be conformed to the controlling
     post-remand/post-order document before anything is filed.
   - A **claim-status table** from the appellate disposition: theory → outcome
     (reversed / affirmed / not considered / preserved) → status in the current
     complaint. This is the highest-value section — it is the map that keeps
     the next session from re-pleading an affirmed-dismissal theory.
   - The **factual allegations** the claim rests on, drawn from the master
     draft, with bracketed items for unverified facts (dates, records, notices).
   - The **legal theory**, preserving the user's own framing and terminology
     (see Pitfall 1).
   - A **pleading-posture / options** section where a strategic decision is
     open (e.g., "Option A vs. Option B"), plus an **open-items checklist**.
   - A **sources** list naming the exact source files and citations relied on.
4. **Cross-reference** between files (e.g., the First Amendment count's
   color-of-law element points to the Fourteenth Amendment file's delegation
   facts) instead of duplicating long passages.
5. **Report** the directory tree and a one-paragraph summary per file, then
   flag (a) any controlling order that is missing from the repository and
   (b) any pending filing whose outcome changes the options. Do not bury these
   in a disclaimer.

## Pleading-only delivery and bounded context

- For this user's complaint edits and successor rewrites, keep editorial appendices, source maps, AI disclaimers, review checklists, and drafting instructions OUT of the complaint unless expressly requested. Put only material unresolved filing blockers in the completion reply. This rule supersedes this skill's default suggestions to append editorial review notes to a unified complaint; those suggestions remain applicable to separately requested workbench or planning artifacts. Keep draft state in private YAML rather than body banners; never imply that removing notes cures a mandate, pleading, signature, or amendment-permission defect.
- Honor the latest exact destination: a requested incremented complaint is the clean successor, not an annotated backup. Preserve the prior iteration unchanged. Do not split the document into more files without authorization.
- Reuse a complete source read already in context. For bounded edits, retrieve affected sections and mechanically check cross-references without printing the entire pleading repeatedly. For a full rewrite, read once, preserve a baseline, write through the file tool, and verify numbering, quoted communications, theory coverage, and source preservation programmatically. Keep the completion report short; the artifact, not a repeated legal essay, is the deliverable.

## Concurrent enforcement and code-version checks

Map each property, enforcement file, charged condition, assessment period, notice, lien, and payment separately. Do not infer that two instruments represent two offenses, that a sale property is the violation site, or that a later lien accrued on its recording date. Separate a claimed defect in charge units or penalty multipliers from the mere existence of concurrent enforcement; use simultaneous demands as disability-access context only when supported. Verify the incident-date code and manual versions before asserting a cap, appeal period, or prior-enforcement multiplier; redlines and current compilations can contain different rules. Label search-only excerpts as such rather than claiming full historical-text verification. When the user supplies an exact unresolved-fact marker, preserve that token and keep completion instructions in private metadata instead of inventing facts.

## First-person revisions for self-represented pleadings

When the user requests first-person narration, write the litigant's assertions, factual account, incorporations, and requested relief in I/me/my voice. Retain Plaintiff/Defendant role labels in the caption and signature; do not present first person as a universal legal requirement for pro se filings. Use the current human-edited source, preserve its substantive additions and contact/date block, and create an immutable successor. Check pronouns and verb agreement together, including constructions introduced by the conversion (He does -> I do), rather than stopping at a pronoun replacement. Verify unchanged amounts, dates, identifiers, count headings, paragraph numbers, and cross-references. If the user's edits left a stale body hash, preserve that source unchanged and record its actual hash and the successor's recomputed hash in new metadata.

## Non-destructive successor revisions

1. Resolve the exact source and requested successor paths with `search_files`; read the source header and available LoD summaries, then the complete template with `read_file`. Stop rather than overwrite an existing successor. Use the expressly named template, not an older remembered draft.
2. Build a bounded change list from the latest instructions. Preserve the user's constitutional framing explicitly in the nature-of-action and relevant theory sections; do not reduce a requested due-process protection argument to retaliation alone. Preserve forceful characterizations as the plaintiff's contention, connect them to concrete alleged conduct, and do not silently add a different constitutional count.
3. Reconstruct chronology before alleging causation: distinguish preexisting vulnerability, the defendant's knowledge, subsequent acts, aggravation, and future consequences. Attribute new autobiographical material to the plaintiff's instructions rather than laundering it into a verified source finding. Do not impute one institution's conduct or knowledge to another merely because both are public entities. If the user names a different government than the defendant, preserve that name and flag the ambiguity in private metadata; do not silently rewrite it to the defendant.
4. Keep the original immutable. Prepare edits in memory against uniquely identified paragraphs or sections, then create the successor using `write_file`. Restrict numbered-paragraph matching to the pleading body before any editorial appendix; appendices can restart numbering and make whole-file regex matches ambiguous. Require exactly one target match before applying each change.
5. Preserve numbering where a bounded expansion fits existing paragraphs; otherwise renumber deterministically and update every incorporation reference and source index. An incorporation paragraph must cite only preceding paragraphs, never its own number. After human edits, re-check cross-references by what each paragraph now contains, not only by number, because a nearby paragraph may hold a different fact. Compare all untouched numbered paragraphs with the template, assert uniqueness and continuity of paragraph numbers, and verify the original's hash is unchanged. Do not call mechanical preservation checks legal verification.
6. Update the successor's existing title and description as needed without inserting a drafting narrative into the complaint. Update source maps or review checklists only in a separately requested research workspace. Report unresolved actor knowledge, restrictions, causal allocation, and loss estimates outside the pleading; preserve factual qualifications in allegations and do not invent support or convert existing debt into defendant-caused damages.
7. Report the exact successor path, substantive additions by paragraph, preservation checks, and filing limitations. Keep the working-draft label and inherited theories visible without claiming amendment permission. Mention missing LoD summaries for the designated summary owner rather than generating them yourself. Do not submit the successor to a court, simulator, or another agent without separate authorization.

## Read-Only QA Inspections (Human-in-the-Loop)

When the user asks you to "inspect," "check for errors," or "review" a document they have manually edited (especially after long live-stream sessions), **do not run a destructive edit or automatically generate a successor.**
1. Read the document and run programmatic checks (regex for broken cross-references, paragraph numbering continuity, markdown formatting, unresolved placeholders).
2. Deliver a **read-only QA report** listing specific typos, shifted cross-references, and formatting glitches.
3. Explicitly ask for authorization before running any python/write scripts to create the next successor or PDF export.
4. Never silently rewrite human-authored prose during a QA pass; doing so destroys the user's "human touch" and forcefully inserted arguments.
5. If the human is editing during review, keep an exact read-only snapshot in memory and compare subsequent reads by paragraph. Inspect each changed passage and state the bounded review scope; do not combine numbering, placeholder totals, and hash results from different snapshots. Report stale private metadata separately from pleading defects. Removing a placeholder may leave an unfinished sentence or conceal a still-unresolved fact, so check the surrounding prose rather than treating a zero-placeholder count as completion.

## FreeLawGen PDF Exporter (TypeScript)

Do not attempt to export pleadings to PDF using Python (`reportlab`, `fpdf`, `docx`, etc.) directly inside the container. Python tools often lack the exact margins, 1.5 spacing captions, left-hand pleading numbers, and headless LibreOffice dependencies required for Federal Court filings.

Instead, use the deterministically tested TypeScript exporter built into the FreeLawGen open-source library.
1. Create a CommonJS Node.js wrapper script (e.g., `run_export.js`) in `FreeLawGen/Kit/` that requires the compiled exporter: `const { exportToPleadingPdf } = require('./dist/court/PleadingExporter.js');`. Do not use ES6 `import` statements in the wrapper, as it will fail module resolution in the Kit workspace.
2. Pass the input Markdown and output PDF paths into the function.
3. Run the script via the local node binary (`~/.hermes/tools/node-*/bin/node`). The exporter will automatically strip the private YAML "Bird Cage", apply the strict U.S. District Court layout, and generate the final PDF via LibreOffice.
4. Always run `chmod -R 0777` on the output directory so the user can retrieve the PDF from their NAS without container ownership lockouts.

## Repetition-reduction passes on user-edited pleadings

1. Freeze the exact user-designated revision before editing and honor a requested successor path. Read every source passage, including the remainder of overlong lines truncated by the file reader; do not infer their content from the visible prefix. Verify the source hash remains unchanged.
2. Assign each recurring argument one principal home, then retain concise count-specific applications. Preserve distinct theories, factual qualifications, direct quotations, damages categories, and requested safeguards; shared vocabulary does not make two claims duplicative.
3. Separate compression from legal correction. Identify any corrected holding, omitted unsupported legal generalization, or condensed unique allegation briefly in the reply; do not silently treat a repetition pass as authority to abandon the user's theory. Keep verification caveats out of the complaint rather than creating an editorial appendix. Do not turn unverified facts into findings.
4. Preserve provisional numbering when requested, inventory every duplicate label, and clarify incorporation scope. Verify that reference targets exist, but do not call ambiguous placeholder numbering filing-ready. For final renumbering, map each source block by position rather than duplicate labels.
5. Report before/after word counts for the same pleading-body boundaries, excluding new editorial notes from the reduction percentage. Verify count headings, important quoted communications, unchanged source content, and successor creation; distinguish mechanical preservation from legal verification.

## Consolidating Claim Workspaces

1. **Choose the artifact type before merging.** Distinguish a lossless compilation of working notes from a unified proposed complaint. State the interpretation when the user asks to convert several claim files into one named Markdown file. Do not present concatenated strategy notes as a completed pleading; if the request expressly calls for a complaint, synthesize numbered allegations and counts instead of silently substituting a compilation.
2. **Preserve the user's organizational preference.** Keep existing amendment-level workspaces unless finer splitting demonstrably improves retrieval or review. Assign stable claim-and-theory IDs independently of filenames so multiple theories can remain visible within one file.
3. **Read each source and inspect the exact destination.** Batch independent reads within the output budget and page truncated results before substantive synthesis. Preserve source files unless replacement was requested; record which master existing paragraph references identify.
4. **Build a scope index before copying or synthesizing.** Compare source contents with the user's latest clarification. Keep a direct challenge to a policy separate from retaliation for opposing it; list distinct association, procedural, substantive, and disability theories separately. Mark newly requested theories absent from the sources as undeveloped, not abandoned. Preserving a proposed theory does not establish its legal validity or filing authority.
5. **For a lossless compilation, retain one top-level YAML header.** Move each source's metadata into a labeled block, delimit its unchanged body, and preserve bracketed gaps and source-local numbering. Record source hashes and verify body equality and unchanged originals programmatically. A hash verifies identity, not legal accuracy.
6. **For a unified pleading, resolve rather than copy contradictions.** Reconcile posture assessments against controlling documents; remove internal instructions throughout the complaint, report unresolved choices in the reply rather than a review section, and verify continuous numbering, incorporation references, defendants, capacities, and relief. Do not convert stale source assertions about pending motions into current docket facts.
7. **Report precisely what was produced.** Give the exact path, artifact type, preservation checks, and remaining gaps. Do not claim legal citation verification from a successful conversion or source-equality check. Keep private drafting material out of the simulator's public filing packet until expressly approved for submission.

## Verification

- The directory exists and contains exactly the intended claim files
  (`search_files(target='files')` on the new directory).
- Every source file was actually read (not summarized from memory) — you can
  point to the line/paragraph each major allegation came from.
- Every claim file opens with the scope note and carries a claim-status table
  whose outcomes match the appellate disposition verbatim in substance.
- No argument the user asserts exists is silently dropped or re-framed into a
  different (weaker) theory (see Pitfall 1).
- Bracketed items for unverified facts are present wherever the master draft
  had them.

## Case-Wide Master Planning

Use this procedure when the user asks for an operational plan spanning a litigation repository, human court work, context engineering, model allocation, or a related legal-support product.

1. **Freeze the baseline before writing plan files.** Run one deterministic recursive Markdown inventory with the repository's exclusion set. Record source, LoD-by-level, paired, unpaired, and orphan counts as a pre-plan baseline; newly created plan files otherwise make the reported totals appear stale immediately.
2. **Inspect the corpus progressively and describe the pass honestly.** Triage all files at LoD0 and scan content programmatically, then full-read the controlling disposition, pending petitions or motions, operative pleading, and project instructions. Do not say every full document was placed in the live prompt when only metadata or machine-reduced output was loaded; state which layers were processed and which documents were fully verified.
3. **Resolve posture from authoritative documents before planning work.** Compare the court's exact disposition with status language in `AGENTS.md`, README files, timelines, and drafts. Court documents control legal facts; flag contradictory repository instructions as a separate correction task rather than silently repeating them or editing protected instructions without authorization. Distinguish a partial reversal/remand from a complete win, liability judgment, or damages award.
4. **Separate machine and human plans when requested.** The agent plan should contain posture, missing-document gates, corpus quality, owners, phased workstreams, context-packet rules, model/cost routing, and objective exit gates. The human plan should lead with the next court-critical actions, deadline retrieval, preservation/privacy decisions, and a short sustainable work sequence; keep architecture detail out of the human checklist.
5. **Put irreversible legal gates before drafting.** Make unknown rehearing disposition, mandate, remand order, amendment authority, and deadlines explicit blockers. A draft stays not-for-filing until those facts and the correct filing vehicle are verified.
6. **Route by consequence, not persona count.** Assign bulk extraction, LoDs, inventories, and routine transformations to local models; reserve frontier models for controlling-order analysis, waiver/deadline risk, filing review, and independent adversarial checks. Give each remote run a purpose, context cap, output cap, and spend ceiling. Verify the actual model/provider used per run because a stored profile default may differ from a session override.
7. **Obtain an independent read-only review before delivery.** Ask the reviewer to rank findings by severity, verify posture and counts, and provide exact replacement wording. If a long review reaches the run limit only after its evidence gathering is complete, resume that same session and request the final answer with no additional tools; preserving the session avoids repeating an expensive corpus read. Remove any reviewer-created scratch artifacts after extracting the result.
8. **Verify the artifacts, not just the prose.** Check exact requested paths, required sections, balanced fences, trailing whitespace, and targeted Git status. Report whether plans are untracked and never commit or push unless asked. When useful, produce checksums through a real tool rather than mental computation.

Planning pitfalls:

- Never let self-referential plan files invalidate the audit that justified them; label counts as pre-plan and explain later deltas.
- Never spend a frontier-model allocation on bulk corpus loading merely because it offers a large context window; progressive retrieval and cached packets are the cost-control mechanism.
- Never treat a profile name as proof of the effective model; reconcile the stored default and session override explicitly before promising persistent routing.

## First-principles strategy conversations

1. Treat a request to discuss strategy as discussion, not authorization to revise a pleading or launch a simulation. Start with the user's organizing theory and the next factual decision; do not substitute a whole-case lecture or silently demote the requested constitutional reform to background.
2. Map the lawsuit in plain language: claimant and injury; jurisdiction; defendants and personal jurisdiction; actor-specific conduct; legal entitlement and causation; recoverable loss; requested relief. Keep jurisdiction, liability, and remedy distinct because showing one does not establish the others.
3. Compare proposed narratives by their required proof. Lead with demonstrable conduct and exercise of authority; treat partisan hostility, callousness, and benevolent intent as competing explanations requiring evidence, not premises the narrative must concede or establish. Preserve specific motive evidence without making a broad character diagnosis an unnecessary element.
4. Distinguish the story's primary wrong from the legal dependency of each claim. Preserve the user's cornerstone argument while keeping independently sufficient claims and alternative challenges available; a proposed extension need not become a prerequisite to every remedy. Use the existing scrutiny/proof procedure below rather than repeating its doctrinal distinctions at length.
5. Translate the story into a short issue-to-proof map: proposition, actor, source, disputed inference, consequence, and whether resolution belongs to the Judge or Jury under the applicable procedure. Separate evidence of expression from evidence of the misconduct invoked to punish it. An absent explanation or missing production is not automatically proof that no evidence exists; identify the precise missing factual predicate and the record needed to test it.
6. Present achievements through their connection to participation, access, collaboration, or loss—not as a condition of deserving Rights. Include technical detail only when it proves a material proposition; do not require the Jury to validate an invention merely to understand interrupted participation. For association injuries, identify willing collaborators, the activity or program, otherwise-available access, the actual barrier, and what relief would restore. Distinguish association from an assumed entitlement to facilities, funding, or supervision. Classify each opportunity as existing participation interrupted, a concrete planned collaboration prevented, or an aspiration; do not promote intended access into an established laboratory privilege or faculty relationship.
7. Keep preexisting injury, defendant-caused aggravation, independent access barriers, and later losses in separate causal chains before joining the narrative. If settlement or an apology is raised, separate acknowledgment, cessation, corrective relief, and compensation rather than treating an apology as complete resolution.
8. Honor the user's equal capitalization of Judge and Jury in authored prose. Resolve substance first and perform the broader requested capitalization pass at final assembly; preserve quotations, case names, and defined terms exactly. Finish a strategy discussion with the smallest decisive evidentiary question, not a list of later-stage tasks.

## Reviewing another model's legal roadmap

1. Treat a pasted assessment as proposals to verify, not new evidence or filing authorization. Separate legal propositions, procedural prerequisites, factual additions, and editorial preferences before accepting changes; polished restatements can conceal new assumptions.
2. Check the actual disposition and governing orders before accepting categorical claim-status advice. Distinguish a remanded inquiry from a resolved defense, and independent theories from claims guaranteed to survive. Do not concede a contested issue because a generic review treats it as settled.
3. Retrieve the current receiving court's rule text before recommending a template. Separate motion-to-amend exhibits, amendments by consent or as of course, and clean pleadings filed after leave; check the correct comparison pleading. Read operative rule text separately from amendment history, and do not import another jurisdiction's line numbering or page layout.
4. Verify a stated deadline against its actual order or service trigger. Check an existing Jury demand and the relevant service history before treating a newly inserted demand as timely; repetition in model output does not establish either fact.
5. Map each requested prospective remedy to an official's verified enforcement authority. Distinguish substitution of a successor to an existing official-capacity party from adding a new defendant; do not let a template's suggested office become an invented party or assumption of authority.
6. Turn only accepted, supported recommendations into a bounded successor edit when the user authorizes it. Keep unresolved names, access facts, filing permission, and timeliness in private review metadata or the completion reply, not new factual assertions. Report the artifact and the remaining decisions instead of repeating the review essay.

## Bounded advocacy revisions and constitutional analogies

1. Identify whether the user wants a rephrase, a logical test, or a legal-authority assessment. For a rephrase, return usable replacement prose first unless a material legal misstatement requires a brief correction; do not turn every sentence edit into a merits lecture.
2. Restate the valid conceptual distinction before correcting its application. Separate the underlying liberty, the constitutional provision protecting it against state interference, the enforcement vehicle, and the requested safeguard. A decision may concern both a substantive liberty and Fourteenth Amendment protection; these labels are not mutually exclusive.
3. Distinguish broad constitutional principles from case-specific holdings and proposed extensions. A Fourteenth Amendment decision need not adjudicate every fundamental right, and a broadly stated principle does not automatically impose the same evidentiary burden in every setting. Preserve the user's demand for broader protection as an express argument rather than silently narrowing it to retaliation or treating it as abandoned.
4. When the user asks what a litigant complained of, map each party's role at each stage: original petitioner, opponent raising a constitutional objection, appellant, and petitioner for further review. Identify who defended the statute and who challenged it; caption order does not establish who asserted the constitutional right. Separate the original statutory claim, constitutional defense or objection, arguments on review, lower-court rationale, and reviewing court's holding. A statutory proceeding can become a constitutional landmark without having begun as a constitutional complaint. Retrieve the relevant pleading or brief before asserting its specific arguments; when only an opinion's procedural history is available, label the answer as that court's account rather than a review of the original filing. Determine whether the reviewing court adopted, narrowed, or declined to reach the earlier constitutional rationale before saying it originated the theory. Identify plurality reasoning separately from a majority holding.
5. Verify disputed propositions locally first when a litigation repository is available. Use `search_files(target='files', pattern='*.md', path=<user-designated directory>)`, triage descriptions and available summaries, then search the relevant Markdown sources for the disputed language and read the surrounding opinion passages. If the designated directory contains scholarship or forms rather than the opinion, locate the authority in the repository's precedent collection rather than returning immediately to web searches. Cite the opinion's reporter pages and local file/line ranges; distinguish a law-review discussion from the decisions it cites. Use external primary sources to fill gaps or verify currency. Search excerpts locate authority but do not verify an entire opinion or omitted argument; disclose the limited verification when full text was not obtained. Retrieve the challenged lower-court passage before attributing a categorical limitation to that court.
6. Keep hypothetical victories conditional. Explain separately which rights the proposed holding would cover and where the issuing court's ruling would bind; do not turn the user's hypothetical into an existing universal rule. Address the legal logic without endorsing unsupported accusations about judicial motives.
7. Deliver the smallest useful revision with the user's distinct objectives intact. Keep necessary doctrinal corrections outside the advocacy paragraph where feasible, preserve separately pleaded theories explicitly, and state proposed extensions as contentions rather than established holdings. When consolidating adjacent paragraphs, give each a distinct function (for example, authority and requested safeguard versus application and enforcement) instead of repeating the same constitutional premise in both. Do not silently translate an undefined engineering analogy into a new legal allegation; identify the proposed meaning for confirmation.
8. Preserve the supplied numbered-block structure during bounded rewrites. Distinguish paragraph identifiers from argument headings and claim/count numbers before advising renumbering; a typed number does not reveal its function, and one claim can span many numbered paragraphs. Return one replacement block per supplied paragraph unless restructuring is requested. Honor repeated `1.` placeholders when the user marks numbering provisional; do not treat them as separate claims or prematurely repair them. Flag references to moved passages immediately, then resolve final paragraph numbers and all cross-references before filing.
9. When a user repeatedly disputes a precedent's holding, stop recycling the same correction. Isolate the exact disputed proposition, distinguish the Supreme Court holding from later implementing cases or statutory changes, and retrieve the controlling passage or request the particular authority the user means. Preserve the desired argument without asserting an unsupported holding as fact; explain the narrow distinction once and supply usable replacement language.
10. Separate contemporaneous belief from legal validity when prior litigation explains the user's challenged speech. Preserve what the user understood at the time as instruction-supplied factual context, without treating that belief as proof of the governing standard or turning later surprise into an admission that the grievance was legally mistaken. Keep the speech or retaliation theory independent of winning the proposed evidentiary extension. Attribute symptom-related explanations to the user's account, avoid upgrading them into established medical causation, and include sensitive trauma details only when needed for the requested drafting purpose.

## Revising scrutiny, proof, and disability-access arguments

1. Identify the user's exact requested protection before editing and distinguish an assertion of existing law from an argument to extend, modify, or challenge it. Preserve the user's contention that Life, Liberty, and Property each warrant heightened protection, including objections to judicial distinctions among protected interests; do not silently reduce that theory to an ordinary enforcement mistake or label it a drafting error solely because adverse precedent exists. Explain the constitutional text, current doctrine, and requested change separately, without endorsing the requested change as settled law. When strict scrutiny is expressly requested, name it in the relevant count and prayer rather than substituting generic 'heightened protection.' Preserve a separately requested clear-and-convincing burden and the argument that factual safeguards give constitutional protection practical force. Keep independently sufficient claims and alternative applications of existing standards explicit; an alternative does not concede that the lesser standard should govern.
2. Separate the legal tests without discarding their asserted connection: constitutional scrutiny evaluates justification and fit; a proof burden governs disputed factual propositions; substantial-evidence review concerns review of factual findings; statutory-interpretation deference and qualified immunity address still other questions. First acknowledge the user's functional criticism of excessive deference, then identify the actual rule used. Do not equate a legitimate-interest test with intermediate scrutiny, preponderance with a scrutiny tier, or strict scrutiny with an automatic clear-and-convincing requirement. Preserve both the requested higher protection and the alternative argument that the government's unsupported justification fails even the lesser applicable test; the alternative does not concede that the lesser test governs. See `references/scrutiny-deference-and-government-action.md` for the decision sequence and authority checkpoints.
3. When asked to identify a decision's judicial philosophy, lead with its demonstrable reasoning sequence rather than the judge's character or an inferred ideological label. Separate immunity-based nondecision, pleading dismissal, and merits adjudication; identify each independent ground before proposing an error. Treat missing scrutiny terminology as a search result, not proof that the court applied rational basis or failed to apply an equivalent substantive test. Use the decision-audit procedure in `references/scrutiny-deference-and-government-action.md` to map burdens and evidence before evaluating the user's proposed doctrinal explanation.
4. Describe a scrutiny test's requirements neutrally. Do not call a lesser test 'meaningful' or 'adequate' when adequacy is the user's disputed premise; those adjectives can silently decide the question the user wants to argue. Preserve the criticism as advocacy while accurately describing the rule.
5. Keep statutory disability-access theories independent of the constitutional extension. Distinguish disparate impact, accommodation, intentional discrimination, and remedy-specific requirements; do not apply intermediate scrutiny as the ADA/section 504 disparate-impact test. Distinguish nominally equal per-course charges from alleged unequal total costs of access, and request the comparison baseline, actual charges, disability nexus, and proposed modification.
6. Treat a proposed cost or duration threshold as the plaintiff's proposed benchmark, not an automatic trigger for strict scrutiny. Do not invent universal program lengths, educational benefits, salaries, or employment relationships. Obtain the exact source passage before attributing a disputed justification or scrutiny standard to the defendant or court. Compare the recommendation, adopting order, and appellate disposition before attributing a rationale to a particular judge; disclose any missing document. Distinguish uncertainty about clearly established constitutional law from ambiguity in a policy or statute. In analysis addressed to the user, lead with a verified case-specific appellate correction when it supports the objection rather than substituting a general doctrinal lecture. Do not automatically import that procedural history into the complaint's merits narrative; reversal at the pleading stage is not a liability finding or trial evidence.
7. Apply only the authorized edit scope. Read the current affected paragraphs and apply bounded changes only in a new immutable successor, including related relief and cross-references. Never patch the source legal document in place. Verify paragraph identifiers, affected incorporation references, and preservation of unaffected theories; require consecutive numbering at final assembly unless the user requests it sooner. Keep research caveats and evidentiary tasks out of the complaint, and report only the material remaining gaps briefly in the reply.

## Standalone merits narratives and burden-allocation amendments

1. Honor a request for a fresh, self-contained merits narrative: plead conduct, injury, causation, and requested protection without relying on an appellate victory as proof. Keep actual mandates, claim-status restrictions, and source provenance in separate drafting notes unless procedural history is necessary to the filing. Do not interpret a fresh presentation as erasing real orders or deciding what the jury may hear.
2. When removing appellate references, search the whole pleading for quotations, result announcements, source-as-allegation language, and dependencies. Distinguish litigation appeals from a defendant's internal administrative appeal; the latter may be essential conduct and chronology. Update associated notes and cross-references, and report the exact scope removed rather than claiming a global cleanup after changing only one paragraph.
3. Draft burden-allocation objections separately from proof strength and constitutional justification. Identify who allegedly had to establish misconduct, who had to justify the restriction, and how persuasive the showing had to be. Preserve an as-applied allegation without asserting that the written policy shifts the burden until its terms are checked. An invitation to respond does not alone establish an unlawful burden shift, and acknowledging words spoken does not necessarily admit disruption or constitutional authority to punish them.
4. Connect a claimed burden reversal to the charge, evidence disclosure, response, findings, and review decision; distinguish production from persuasion and the administrative proceeding from burdens in the later civil action. Preserve the requested higher safeguard and any alternative challenge under a lesser test without claiming guaranteed success.
5. Resolve ambiguous negations and hypothetical testimony before adding sensitive factual detail. Keep what happened, what was asked hypothetically, what the witness answered, and what the decision-maker found separate; collateral facts do not themselves prove or disprove the disputed event. Preserve unconfirmed additions in review notes rather than reconstructing a chronology the user has not confirmed.

## Public-facing litigation advocacy

1. Identify the requested artifact and deliver it directly: spoken introduction, stream description, title, or legal explanation. For promotional copy, use the user's confident first-person voice and lead with the concrete achievement; do not turn a short script into a repeated merits lecture or hedge every sentence. A verified appellate victory can be called a victory without making a mixed disposition the headline.
2. Preserve an expressly requested opening, project names, order, and audience address wherever accurate. If a clause asserts an unsupported guarantee or contradicts the record, change only that clause and explain the correction briefly after the usable copy; do not silently replace the entire introduction with a generic disclaimer.
3. Verify the disposition and publication designation before describing legal impact. Distinguish revival of a claim, denial of immunity at a particular stage, remand for an immunity analysis, liability, damages, and binding precedent. State the specific win positively, then add only the scope qualification needed to avoid misleading the audience. Reported press interest may support language about attention; it does not establish nationwide precedential force.
4. Keep the user's requested legal reform explicit as an objective rather than a result already obtained. A contention that a lower court misapplied Supreme Court authority does not erase the adverse judgment, and a favorable pleading decision does not make trial a formality. Explain that distinction once, then supply strong accurate wording rather than cycling through the same correction after every stylistic objection.
5. Separate an organization's promotional introduction from a security assessment of its products. Preserve branding, but do not endorse absolute claims such as unhackable or universal auditability from a feature list alone. Use a bounded design objective unless implementation, assumptions, and assurance evidence support a stronger statement. If the user switches to technical discussion, identify the specific protected property and the smallest decisive verification question instead of turning the requested intro into an unsolicited full audit.
6. Use only approved public or user-supplied promotional facts in the script; do not import private allegations, family details, infrastructure, or litigation strategy from the working repository. Keep publication separate from drafting and do not post externally without explicit authorization. Place a short AI-role or legal-advice boundary in the description when appropriate, not repeatedly inside a spoken introduction.

## Triage a newly discovered legal theory

1. Preserve each distinct asserted theory in a short neutral issue list before evaluating it; do not collapse institutional dependence, viewpoint hostility, procedural safeguards, and prospective relief into one generic unfairness claim.
2. Obtain the exact case name, passage, or video timestamp behind a claimed new rule. Retrieve the opinion and identify its posture, holding, jurisdiction, and currency before importing a commentator's formulation into a pleading. Label an initial analogy provisional when only search excerpts were available.
3. Map shared vocabulary to the correct doctrine before drawing conclusions. Separate vulnerability and unequal resources in procedural due-process analysis from custody-based affirmative duties and political powerlessness in equal-protection analysis; similar words do not establish interchangeable legal tests.
4. Build a source-to-element chain: specific actor, action, date, affected interest, causal link, and requested safeguard. Explain what each offered record establishes and what additional inference would be necessary. A private platform's action does not establish a state defendant's involvement without connecting evidence; reinstatement does not itself adjudicate truth or constitutional protection, and chronology after political intervention does not alone establish causation.
5. Keep intended future conduct and current barriers separate from past injury when evaluating prospective relief. Do not infer restored access, liability, or amendment permission from an appellate victory without checking the operative disposition.
6. End with the smallest useful next evidentiary step. Do not amend a manually maintained pleading merely because the user is exploring a theory; distinguish discussion, preservation, research, and authorized drafting.

## Multi-jurisdiction Research

1. Define the inclusion test before searching: distinguish enacted statutory changes, judicial constructions, proposed bills, pre-existing heightened burdens, and unresolved history. A current clear-and-convincing requirement alone does not prove replacement of preponderance or causation by a particular precedent.
2. Pilot a small set of jurisdictions and inspect relevance before expanding. Reject irrelevant results and generic repeated snippets rather than counting searches as completed state reviews.
3. Retrieve the before-and-after primary texts for each candidate; record the proceeding, element bearing the burden, effective date, and evidence linking the change to the precedent. Keep custody, visitation, and parental-rights termination distinct. Read neighboring subsections before describing a statute as replacing one proof standard with another: classify the petitioner's qualifying relationship, the presumption being rebutted, the burden of proof, and the relief available. A heightened burden for one statutory category does not establish abolition of preponderance in another. Separate the precedent's constitutional requirement from the legislature's chosen implementation, and acknowledge a verified implementation link without overstating the original holding.
4. Save source URLs, retrieved evidence, and classification results incrementally to task-local files before expanding the sweep; kernel-only state can disappear on timeout.
5. Treat execution batching as orchestration, not an exemption from tool limits. Respect guardrails across all invocation paths; never switch wrappers to circumvent a blocked capability. Use already retrieved material and report the precise remaining verification gap.
6. Deliver a verified subset explicitly labeled incomplete when exhaustive coverage is not established. Do not label a search inventory a completed survey or present failed recovery attempts as a reliable workflow.

## Pitfalls

1. **Compressing or re-framing the user's own argument.**
   When a user asserts a theory in their own words (e.g., "I'm entitled to a
   quasi-judicial proceeding, not a pseudo-judicial one; I have both
   procedural and substantive due process"), that framing is load-bearing. Do
   NOT collapse it into a generic "process defects" list or a weaker doctrinal
   label. Preserve the user's terminology as the theory's headline, then map it
   onto the neutral legal elements. If you must use advocacy framing in a
   filed-count draft, rest the operative paragraph on the neutral elements
   (notice, disclosure, opportunity, findings) and keep the colorful term as
   the characterization. The correction is to ADD the user's framing back in
   as the centerpiece, not to note it in a footnote. A near-homonym contrast the user writes, such as substantial versus substantive, is load-bearing terminology; preserve it in the count rather than deleting it as a dictionary digression.
2. **Re-pleading an affirmed-dismissal theory.** Before drafting a standalone
   count, check the disposition: if a theory was AFFIRMED (upheld dismissal),
   mark it "do not replead" and keep any related live theory precisely
   distinguished from it. Conflating the two gets the whole count dismissed.
3. **Confusing draft contents, merits, and filing authority.** Record separately what the user wants to pursue, what the working draft contains, what the court decided, and what procedural route remains available. An appellate court declining to consider a theory has not decided its merits, but that does not automatically authorize amendment. Verify the operative pleading, adopted recommendation, judgment, appellate disposition, and mandate before declaring a claim unavailable. Distinguish underlying liability from remedy-specific requirements, particularly deliberate indifference and compensatory damages in disability litigation; failure to satisfy a damages requirement must not silently become rejection of every requested remedy.
4. **Inventing the missing controlling order.** The post-remand / post-order
   document is often not in the repository. Do NOT assume its contents. Gate
   every open option on "confirm the post-remand order permits X" and list it
   as open item #1.
5. **Numbering breakage when inserting a section.** Determine whether numbers identify paragraphs, arguments, or claims before changing them. For finalized numbering, inspect the affected region and repair downstream numbers and cross-references after insertion. For an expressly provisional placeholder scheme, preserve placeholders during drafting and flag affected references for final reconciliation; automatic cleanup can destroy the user's intended draft convention.
- **Municipal punitive damages are not an excessive-fines remedy.** A request that the court impose a similarly disproportionate judgment on a municipality to punish it is a punitive-damages prayer. A municipality is immune from punitive damages under § 1983. Preserve the excessive-fines comparison and any separately demanded compensatory sum; do not carry the punitive award, and do not drop the excessive-fines count because that award is unavailable.
- **QA Inspections on Human-Edited Files:** When the user asks for a QA check or inspection on a document they just spent hours manually editing, do NOT automatically run an edit script, overwrite their file, or create a successor. Deliver a read-only report detailing formatting errors, broken cross-references, and typos. Wait for explicit authorization before executing a write or PDF export. Silently running an auto-correction script will destroy the user's "human touch" and carefully inserted arguments.
- **Amending by Court Order vs. Motion for Leave:** Read the controlling order and applicable rules before identifying a missing filing. When an order already authorizes the particular amendment, file the complete amended pleading within its scope and deadline rather than automatically seeking the same leave again. Require a separate Notice of Filing only when an applicable order, rule, or verified filing procedure calls for it; do not invent that prerequisite from a template. Inspect the actual filing and service sections when the user uses those labels interchangeably, distinguish their functions without presuming another document exists, and identify only documents actually served. Under Rule 5(d)(1)(B), required papers served outside the court's electronic-filing system generally need a filed certificate of service; the Notice of Filing provision in Rule 30(f)(4) concerns depositions, not amended complaints. If the user equates a notice of filing with the certificate of service, treat them as one document, check the rules directory they name, and revise the recital so the certificate certifies the pleading itself rather than a second titled notice.
- **Declarations for Complaints:** Do not draft a "Declaration in Support" for a standard complaint. Declarations are evidentiary. Under FRCP Rule 11, the complaint is a pleading, not an evidentiary motion. Declarations are only needed if simultaneously filing for emergency relief (e.g., TRO) or proceeding *in forma pauperis*.
- **Service of Process for Represented Parties:** Under FRCP Rule 5(b), when a party is represented by an attorney, service must be made directly on the attorney, not the party "c/o" the attorney. A Certificate of Service must explicitly name the opposing counsel and list their contact details. Do not certify electronic mail unless the source states both an email address and written consent. Leave the service date blank until service actually occurs; a date already typed in a draft is not proof that service happened. When the matter's own documents spell counsel's name differently, use the spelling in the conferral or appearance statement and record the variant in private YAML. Preserve the street line literally. Use singular Defendant when the caption names one defendant. Do not insert an office title taken only from a web snippet.
- **Exporting Pleadings to PDF (docx library):** Do not attempt to export PDF pleadings using Python scripts inside the container. Use the deterministic TypeScript exporter built into the FreeLawGen library (`FreeLawGen/Kit/src/court/PleadingExporter.ts`). This script uses the `docx` npm package and automatically strips the private YAML metadata. For strict US District Court formatting, remember these exact `docx` parameters:
  - 1.5 line spacing (used for captions, address blocks, and signature blocks) is exactly `spacing: { line: 360 }`.
  - Double spacing (used for standard body paragraphs) is exactly `spacing: { line: 480 }`.
  - Signature and address blocks must iterate their lines and apply `keepNext: i < lines.length - 1` to prevent the block from splitting across pages.
  - Certificates of Service must use `pageBreakBefore: true`.
  Generate the `.docx` and pipe it through headless LibreOffice to produce the final PDF.
- **Body hashes after legal edits:** Preserve the source and create an immutable successor for every authorized body or metadata change; compute the successor's `body_sha256` from its exact extracted body bytes. Do not repair a mismatched hash by overwriting the existing YAML, because that destroys the prior snapshot and obscures which bytes the original metadata described. If a user has already edited a file in place, first preserve and identify the current artifact and investigate its lineage rather than silently changing it again. Before writing `body_sha256`, hash an unchanged predecessor both from the first heading and including the blank line after the closing delimiter, then use the boundary that matches that predecessor's stated hash. Record a human-edited source's stated hash and recomputed hash separately in the successor. Do not switch hash boundaries mid-tree.
- **Importing sensitive/irrelevant context.** Petitions sometimes carry
  background (prior state proceedings, medical content of a punished speech)
  that is context, not a federal claim. Do not import it into the working
  complaint as a count; note it as context and flag it as sensitive.
- **Audit alleged omissions before debating judicial motives.** When the user says a court ignored or distorted a claim, search the original and operative complaints, then trace the theory and requested relief through the district disposition and opening brief to the appellate decision. Compare exact passages with paragraph/page citations. Distinguish allegations, quoted communications, separately asserted claims, preserved appellate arguments, and express holdings; silence in an opinion alone does not establish preservation or intentional misconduct. Lead with the concrete discrepancy and a short explanation, not a prolonged argument over the user's language. Do not endorse unsupported partisan or corrupt motives.
- **Attack all material reasoning, not only a misdescription.** Preserve the distinction between alleging that a burden was not applied and alleging that the burden itself was insufficient. Identify any broader or alternative rationale that could still support the disposition after correcting its description; a demonstrated mismatch does not itself establish entitlement to reversal.
- **Correct misleading drafting advice in a preserved successor.** Reconcile affected headlines, posture tables, and operative instructions together once source review resolves the issue; do not leave contradictory commands beneath a correction note. Preserve the original artifact. Where review is incomplete, mark the precise conclusion unresolved without abandoning the user's proposed theory.
- **Due-process burden-of-proof calibration is a preserved extension, not
  controlling law.** The chain *Winship* (reasonable doubt derived from due
  process) → *Addington* (clear-and-convincing for civil commitment) →
  *Santosky* (preponderance insufficient for parental-rights termination) →
  *Troxel* (heightened protection for fundamental rights) shows that due
  process can calibrate proof to the private interest, consequences, risk of
  error, and government interest. But none of these cases directly holds that
  university discipline requires a heightened burden. The argument is therefore
  a preserved extension for further review, not a necessary element of any
  live count. The live retaliation count should explicitly state it does not
  depend on winning this extension argument.
- **Do not overclaim *Troxel* as prescribing a universal burden of proof.**
  *Troxel* invalidated Washington's third-party-visitation statute as applied
  because the court gave the fit parent's decision no special weight and
  effectively reversed the presumption; the plurality did not prescribe a
  universal evidentiary standard. Oregon's ORS 109.119(3) itself uses
  preponderance for a qualifying child-parent relationship and clear-and-
  convincing evidence for an ongoing personal relationship. The stronger
  preserved analogy is the functional calibration in *Winship*, *Addington*,
  and *Santosky*, combined with *Troxel*'s heightened-protection principle.
- **Textualist hypocrisy and unenumerated Rights.** When a court refuses to recognize a procedural protection because it is not explicitly written in the Constitution, counter with textualist hypocrisy: the Constitution doesn't explicitly guarantee "beyond a reasonable doubt," the "Right to the care, custody, and control of your children," or the "Right to use profanity in an email," yet those rights exist. Since the user has a Right to their Rights, they logically have a Right to heightened protection of those Rights.
- **Weighting probabilities vs. Rights.** A core criticism of the preponderance standard in student discipline is that it only weighs the *probabilities* of the administrative fact (more likely than not) while assigning *zero weight* to the fundamental Right at stake, allowing a State official to substitute their judgment for the individual's liberty over express objection.
- **Troxel as a 1A case seeking 14A protection.** The user frames *Troxel* not as a generic 14A due process case, but specifically as a First Amendment association Right seeking Fourteenth Amendment procedural protection. Preserve this structural constitutional theory for SCOTUS review.

## Bulk-Metadata Pass: Frontmatter for Context Pruning

Separate from splitting, a bulk pass adds a YAML frontmatter header to **every**
markdown file in a litigation monorepo so agents can `title` + `description` a
document from the header alone and skip reading the body. This is the follow-on
to splitting: per-claim files, plus the whole repo, get headers so context
bloat is minimized at the file level too.

**The format is Jekyll-style YAML only because it is GitHub-compatible; the
repos are NOT Jekyll sites.** The markdown layer is parsed by a TypeScript
parser (FreeLawGen), not a static-site generator. Do not describe these repos
as Jekyll and do not add Jekyll-render fields (`layout:`, `permalink:`,
`children:`, `versions:`) to litigation files — those belong to the org's
docs-site templates, not the case repos. Header fields are plain YAML read by
the TS parser.

**Pipeline ownership — know which agent does which step, and do not do a
step that belongs to another agent:**
- **FreeLawGen (conversion)** owns the YAML header on newly-converted files
  (source PDF/DOCX/image → clean markdown → header). The attorney's bulk pass
  adds headers to files that lack them or enriches stale ones; it does not
  re-architect the schema FreeLawGen emits. If FreeLawGen's exact field schema
  is unknown, confirm it before normalizing existing headers rather than
  inventing field names.
- **legal-assistant** owns the LoD summary files (below). The attorney must
  NOT hand-write `.LoD1.md`/`.LoD2.md`; if coverage is missing, flag the files
  for legal-assistant instead of generating them.

**LoD ladder (how agents should read a document, in order of cost):**
- **LoD0** = the YAML frontmatter `description` in the file's own header.
- **LoD1** = `<name>.LoD1.md` — brief summary.
- **LoD2** = `<name>.LoD2.md` — longer, medium-detail summary.
- **Full** = the source `<name>.md` body.
Workflow: triage at LoD0, orient at LoD1, decide at LoD2, read the full file
only when the summaries don't answer the question. When adding a header,
write the `description` (LoD0) to stand alone — it is the first thing every
agent reads, so make it specific enough to decide relevance without the body.

**Audit LoD coverage and quality before trusting the ladder.** A filename count
proves that files exist, not that they summarize anything. Use one deterministic
recursive walk of the case tree, pruning repository metadata, worktrees,
temporary output, dependency trees, and build output. Classify each Markdown
path by stripping only a terminal `.LoD<integer>.md` suffix; map every LoD path
back to the exact sibling source path and separately report total sources,
LoD files by level, paired source paths, unpaired source paths, and orphan LoDs.
Do not aggregate overlapping directory globs because nested paths can be counted
twice without yielding an identifiable extra file.

Then sample LoD content across document classes and compare it with its source.
Reject an LoD as stale when it merely flattens or truncates the source head, uses
a generic `Summary of <name>` description, omits the document's disposition or
purpose, or otherwise adds no value beyond LoD0. Prioritize semantic validation
of court decisions, operative pleadings, and long briefs. Route both missing and
stale LoDs to `legal-assistant`; the attorney reports the exact inventory and
quality evidence but never repairs the summary files. Have `legal-assistant`
classify substantive sources versus exclusions before treating every unpaired
Markdown file as missing—forms, instructions, operational files, draft series,
and no-text scans may follow different repository policy.

**Write the `description` (LoD0) to stand alone.** It is the first thing every
agent reads and the layer used to decide relevance without opening the body —
1–2 sentences naming what the document is, what it contains, and why it is
there, with the load-bearing specifics (caption, date, outcome, posture). A
thin description forces the agent to read the body and defeats the pruning.
When asked to "add Jekyll headers / frontmatter to all the markdown files":

1. **Enumerate first, and exclude vendored dirs.** Walk with `os.walk` and
   prune `node_modules`, `.git`, `.next`, `dist`, `build`, `out`, `venv`,
   `__pycache__`, `coverage`, `target`, `vendor`, etc. A naive "all .md" count
   (thousands) is misleading; the real user-content count is a few hundred.
   Report the real count and the per-top-level-project breakdown before
   writing anything.
2. **Read each file's head before describing it.** Build the title +
   description from the actual first lines / caption, not the filename. Legal
   filenames lie (`[CASE FILE REDACTED]` was a Connecticut opinion;
   `0.md` was a [CASE NAME REDACTED]). If a case name cannot be
   confirmed from the text, do NOT invent one — mark `note: verify-caption`.
   For scanned/no-text files, mark `note: scanned-no-text` so agents don't
   waste a read.
3. **Cross-reference duplicates** with `related_to:` (two referral notices,
   two Harrell files, an Evidence/Precedent pair) so an agent knows which is
   primary.
4. **Write the header table as a dict {relpath -> {fields}}, then cross-check
   it against the real file list** before writing. Drop entries whose path
   does not exist on disk (phantom/misattributed paths) and confirm every real
   file is covered (zero missing). Then prepend the frontmatter block, and
   re-read each file to confirm `---` + `title:` + `description:` landed.
5. **Serialize lists as real YAML flow lists**, not Python repr. A `claims:`
   list must become `claims: [fourteenth-amendment, first-amendment]`, NOT
   `claims: "['fourteenth-amendment', 'first-amendment']"` (a quoted string
   that is not a list). If you build fields as Python lists, render them
   explicitly; a naive `str(v)` wraps them in a quoted repr. (PyYAML is often
   unavailable in the kernel, so validate by re-reading, not by `yaml.safe_load`.)
6. **AGENTS.md: don't add frontmatter, but edit the body when asked.**
   Root / project `AGENTS.md` files are protected agent-instruction files:
   never add a YAML frontmatter header to them (the write is blocked and the
   user is treated as not consenting). But DO edit their body when the user
   explicitly directs it — e.g., to add a "markdown is the only working
   layer" rule or an LoD-reading rule. A user instruction to update
   AGENTS.md authorizes only the requested body changes; it does not bypass
   protected-file approval. If approval is denied or times out, stop and obtain
   fresh explicit authorization before retrying; never substitute shell or Python
   writes to evade the gate. Keep the existing structure and add the new rule
   as its own `##` section; rely on tool-confirmed writes and verify substantive
   consistency rather than repeatedly reading back unchanged content.
7. **Locate skills across the fleet, not just `skills_list`.** This profile
   runs alongside sibling Hermes profiles (e.g., master-agent, web-engineer,
   legal-assistant) whose `~/.hermes/profiles/<name>/skills/` trees contain
   skills this profile's `skills_list` does not show. When asked "do we have
   skill X?" (or whether a set was "just added"), first search all profile
   skill trees on disk (e.g., `search_files` for the name or a keyword under
   `~/.hermes/profiles/`); only conclude "not installed" if the filesystem
   search is empty. Read the found SKILL.md before claiming what a skill does.

Header shape (keep it consistent so agents can prune uniformly, and ensure FreeLawGen simulation mechanics are preserved):
```yaml
---
title: <what the document is>
description: <1-2 sentences: what it contains and why it is here>
status: working-draft | superseded | working-copy | informal-notes | template
kind: case | statute | form | form-filled | form-instructions | reference | scholarship | agent-instructions
claims: [first-amendment, fourteenth-amendment, ada]   # claim files only
case_no: / court: / docket_date: / citation: / holding: / related_to: / note:

# FreeLawGen extended schema fields (REQUIRED for case documents):
schema_id: "freelawgen.party.v1"
metadata_owner: "freedom-attorney"
record_class: "party-pleading"
project_id: "<case-workspace>"
tree_id: "ComplaintRevision-<uuid>"
tree_path: "1"
node_id: "<case-workspace>--1"
document_id: "SecondAmendedComplaint-<uuid>"
version: 1
revision_label: "Complaint.2nd.10"
origin_ref: "Complaint.2nd.9.md"
origin_sha256: "<hash>"
parent_sha256: "<hash>"
lineage_initialization: "Notes on lineage"
created_at: "YYYY-MM-DDTHH:MM:SS.mmmmmm+00:00"
body_sha256: "<hash>"
---
```

See `references/frontmatter-bulk-pass.md` for the exact exclude-dir list, the
serialize-a-list pitfall with before/after, and the verify-by-reread pattern.

## Conventions (this user's case)

- **Markdown is the only working layer.** Agents read, search, and edit the
  `.md` files exclusively — never open, parse, extract, or convert `.docx`,
  `.pdf`, or image files; they are archival/e-filing source artifacts only. If
  a `.md` twin appears to be missing, say so and stop; do not fall back to the
  binary original. (The user corrected a draft that proposed working from the
  DOCX — "you don't read docx, you read text" — so this is a hard rule, not a
  preference.) DOCX/PDF assembly is a separate, explicit export step performed
  only when a filing-ready file is requested.
- Read via the LoD ladder (LoD0 frontmatter description → LoD1 → LoD2 → full
  file) instead of loading full bodies to decide relevance.
- Research claim-workspace files may open with scope notes. Actual complaint files contain pleading text, not scope essays or editorial appendices. Keep truthful working status in private YAML while readiness remains unresolved; do not falsely certify readiness from clean body formatting.
- Claim files live under `Documents/<Pleading.Name>/<Claim>.md`.
- The master pleading stays the single source for facts; claim files cite it
  ("SAC draft ¶ N") rather than restating it wholesale.
- Bracketed `[...]` text marks unverified facts / items to confirm before
  filing.
- Always preserve the distinction between theories that are (a) live and
  repleadable, (b) preserved-but-not-pleaded, and (c) affirmed-dismissed and
  therefore not to be repleaded.

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
