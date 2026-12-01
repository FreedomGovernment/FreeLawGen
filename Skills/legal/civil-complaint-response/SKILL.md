---
name: civil-complaint-response
description: "Use when answering or red-teaming civil complaints."
version: 0.1.0
author: Captain, Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [legal, pleading, defense, simulation]
    related_skills: [legal-document-boundaries, attorney-client-privilege, grounded-citations]
---

# Civil Complaint Response

Prepare a source-grounded Answer, preliminary motion, or adversarial rehearsal. A response skill is not authority to file, represent a real defendant, start a trial, or access an opponent's private strategy. Load `legal-document-boundaries` before creating any document. Load `attorney-client-privilege` for protection questions and `grounded-citations` for research.

## When to use

Use for a civil complaint response, defense-side pleading rehearsal, answer audit, or comparison of defense strategies. Do not substitute an attack memorandum for a requested Answer. Keep private research and repair advice outside the pleading.

## Intake and posture

1. Freeze the expressly designated complaint's exact bytes and compute its hash with a tool. Read all numbered paragraphs, exhibits incorporated by reference, count headings and prayers. Never edit that source. Inventory each distinct theory even where several share one count.
2. Identify jurisdiction, court, parties, capacities, current pleading, amendment authority, actual service/waiver events, existing motions/answers, and relevant orders. Read controlling appellate dispositions in full. Distinguish affirmed, reversed, remanded, not reached, and merely preserved theories. A mandate cannot be inferred from an opinion or filename.
3. Determine whether the task is real procedure, a record-faithful simulation, or a expressly counterfactual legal exercise. Missing real orders block only conclusions dependent on those orders; continue authorized hypothetical analysis with assumptions in private metadata and a separate run manifest.
4. Select the actual response vehicle before drafting: Answer; permitted pre-answer Rule 12 motion; response to amended complaint under Rule 15; or Rule 12(c) after pleadings close. A brief is not an Answer, a Rule 12 motion is not a pleading, and an optional plaintiff reply is not automatically permitted. Use `references/FederalResponseRules.md` and verify current applicable local rules/orders.
5. Prepare a deadline worksheet from authentic triggers, rules and orders. For an amended complaint check Rule 15(a)(3), not an assumed fresh 21 days. Review prior Rule 12 motions for consolidation/waiver under 12(g)–(h). Compute with tools; no invented service date, extension, reset or deadline.

## Answer method

1. Build a private coverage matrix: source paragraph and subassertion; responding defendant/capacity; admission, partial admission, denial or genuine lack of sufficient knowledge; evidentiary basis; missing inquiry; intended response paragraph. Separate legal disagreement from disputed historical fact.
2. Admit facts supportable on the authorized record; fairly deny the disputed substance; split compound assertions. Rule 8(b)(5) is about the party's knowledge after reasonable inquiry, not the model's absent context. Never invent a client's admission, investigation, motive, disruption, knowledge or lack of knowledge. If no defense factual packet exists, prepare conditional response alternatives/research, not a certified factual Answer. A simulated assumption must be expressly adopted in the run manifest before it is used.
3. Do not use blanket denials unless every included assertion can be denied in good faith. Do not rely on “the document speaks for itself” or “legal conclusion, no response required” to avoid responding to embedded facts. Address quotations' accuracy separately from their interpretation. Requests for relief receive a clear response without claiming every factual predicate is false.
4. Respond to all paragraphs and incorporated assertions with no silent gaps. Preserve source paragraph IDs; use a separate consecutively numbered response sequence if necessary and explicit source references. Cover parties, jurisdiction, venue and remedies as well as merits.
5. State supported affirmative defenses distinctly under Rule 8(c); distinguish an element denial, immunity, avoidance, jurisdictional objection and damages limitation. Do not paste a kitchen-sink list or assume a generic reservation cures waiver. Check the forum's defense-pleading standard. Review Rule 13 compulsory-counterclaim exposure; never invent a counterclaim to intimidate.
6. Check jury demand under Rule 38, signature/contact requirements under Rule 11, service, redactions, sealing procedure and local format. Never sign as real counsel, certify nonexistent service, or claim an AI has made the party's reasonable inquiry.
7. Keep admissions consistent across defendants unless their records differ; do not collapse entity liability, individual damages, official-capacity relief or statutory liability.

## Partial-admission calibration

Given ONLY the fictional stipulations that an agency received a letter and retaliatory intent is disputed, an adequate response is: “Defendant admits receipt of the letter and denies that it acted with retaliatory intent.” Do not copy the entire compound assertion as an admission. Do not append “Plaintiff failed to produce evidence” unless that is an independently supported, procedurally appropriate assertion; a disputed fact is not proof of an evidentiary failure. A denial responds to the assertion; it does not silently add a trial-proof demand at the pleading stage. This example supplies no facts for any real case.

## Motion and defense research method

1. Identify each challenged count, defendant, capacity, remedy and requested disposition. State the governing stage standard; do not require trial proof on a Rule 12(b)(6) motion or resolve disputed defense facts against the complaint. Analyze facial versus factual jurisdictional challenges separately.
2. Confront favorable authority and controlling case-specific rulings. Do not repackage an expressly rejected pleading-stage immunity rationale as new. Specify a genuinely distinct issue, changed record or authorized preservation basis before renewing it.
3. Review outside-material limits and Rule 12(d) conversion, including applicable incorporation/judicial-notice doctrine. Never treat the truth of a disputed record assertion as established merely because a document exists.
4. Research claims individually: elements, actors, conduct, time, causation, defenses and remedy. Separate constitutional scrutiny, burdens of production/persuasion, evidentiary quantum, administrative review, and qualified immunity. Treat proposed extensions as extensions, not holdings or abandoned arguments.
5. For disability claims distinguish access, modification, disparate impact, intentional discrimination and damages-specific standards. Separate entity immunity, waiver/abrogation and individual liability. Do not infer actual decision-maker notice merely from institutional treatment records.
6. Map each proposed defense to supporting authority, adverse authority, record support, the plaintiff's strongest response and remaining uncertainty. Keep this map private, outside the filed response.

## Controlled strategy branches

Use the shared tree identity contract in `legal-document-boundaries`, not filenames or git branches as authority. Each new artifact has exactly one derivation parent; cross-links such as `responds_to` identify other artifacts without changing parentage.

Candidate strategies, not predetermined outcomes:

- Narrow Answer: admit supportable background, dispute contested causation/remedies, and preserve only supported defenses.
- Targeted preliminary motion: challenge specific legally available defects without recycling foreclosed grounds; preserve response obligations for remaining claims under governing orders/rules.
- Alternative legal-theory rehearsal: test an explicitly identified proposed extension against current-law analysis in a separate counterfactual run; never relabel it controlling law.

Hold complaint bytes, governing rules, evidence, procedural stage and budgets fixed when comparing strategy. Record model/provider, parameters when available, allowed packet/hash, variation, and all outcomes including failed runs. Separate branches for this profile's defense-role rehearsal and an independently run red-team profile. Do not call two outputs independent if one read the other's private analysis.

## Mock-trial procedure

1. Load the selected court's current governance and rules, or have the trusted runner preload them where access isolation applies. Confirm the case/run identity, adopted law, stage, exact source hashes, permitted disclosure, model route and budget. No start merely because skills were installed.
2. Party drafting and clerk filing are different events. Submit only a separately created metadata-free body through the verified authenticated intake channel. Never send a private source path or write the docket. A prepared upload is not a receipt.
3. Clerk records submissions and sends judge only authorized records. Judge resolves scope and preliminary motions. An Answer's admission is assessed under the governing procedure; a disputed complaint assertion or simulated witness output is not automatically evidence.
4. Obtain both sides' evidence-completion receipts and a versioned authorized manifest before trial. Witnesses use assigned personal-knowledge packets; no invented recollection or inspection of the other side's strategy. An incomplete packet yields scoped review or a recorded blocker, not a fabricated completion.
5. Keep judicial administrative notes separate from judicial opinions/orders intended to affect the proceeding. All Court Records, including judicial decisions and recorded advocacy, go through the Clerk. No merits backchannel or direct docket edits by a party or judge.
6. If a jury is used, it gets only the exact judge-authorized admitted-evidence/instruction packet through the clerk in a fresh, runner-isolated context. An instruction to ignore the rest of the repository is not isolation.
7. Clerk records decision, transmission and notification separately. Retain every input and outcome. A favorable readiness determination is not liability or damages. Do not auto-start a new branch, real filing or paid escalation.

## Deliverables and verification

Deliver the requested pleading as a new private Markdown artifact with role metadata, plus a separate private coverage/authority report when requested. Put draft state and provenance in YAML, not editorial appendices. Exported simulation documents must retain a short simulation identifier in their body because YAML is removed.

Verify programmatically: complaint hash unchanged; full paragraph/theory coverage; no duplicate/gap response targets; exact defendant/capacity mapping; references resolve; successor destination unused; YAML/schema/tree validity; source and body hashes; clean submission bytes. Verify citations and actual posture separately. Report written instructions, mechanical checks, persona behavior, implemented runtime controls and actual filing receipts as different facts.

## Pitfalls

- Do not infer what a real defendant knows from what an AI has read.
- Do not treat “preserved for review” as leave to amend or settled law.
- Do not turn a partial reversal into complete victory or an affirmed issue into dismissal of every distinct theory.
- Do not treat confidentiality, attorney-client privilege, work product and sealing as synonyms.
- Do not put case strategy or medical details into reusable skills, public tickets, or operational logs.
- Do not silently abandon weak theories: preserve them in the issue map and state their procedural treatment.

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
