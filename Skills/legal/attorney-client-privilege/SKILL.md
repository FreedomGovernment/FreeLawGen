---
name: attorney-client-privilege
description: Use when handling potentially privileged legal material.
version: 0.1.0
author: Captain, Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [legal, confidentiality, privilege, work-product]
    related_skills: []
---

# Attorney-Client Privilege and Legal Confidentiality

Use a conservative confidentiality workflow for communications, drafts, evidence, and legal strategy that may be privileged or work product. This skill does not create privilege and does not turn an AI agent into a lawyer.

## When to Use

- A task contains legal advice requests, counsel communications, litigation strategy, draft pleadings, witness preparation, investigation, settlement, or sensitive evidence.
- Someone asks whether a document or conversation is privileged, waived, discoverable, or safe to share.
- A user asks to disclose, summarize, forward, upload, index, or store potentially protected legal material.
- A subpoena, discovery request, preservation duty, court process, or suspected leak affects legal material.

Do not use the privilege label as a substitute for ordinary privacy, trade-secret, security, or classification controls.

## Governing Boundary

- State plainly that an AI legal-support agent is not licensed counsel and cannot form an attorney-client relationship.
- Never promise that a communication with the agent is privileged. Privilege depends on jurisdiction, participants, purpose, confidentiality, and waiver rules.
- Treat legal material as confidential and potentially privileged when classification is uncertain; label uncertainty for human counsel.
- Keep attorney-client privilege, attorney work product, common-interest protection, mediation confidentiality, protective orders, sealing, and business confidentiality analytically separate.
- A header such as `PRIVILEGED` is evidence of intent, not conclusive protection. Substance and circumstances control.

## Minimum-Exposure Procedure

1. Identify the jurisdiction, legal matter, sender, recipients, dates, purpose, and whether counsel participated. Completion criterion: each fact is sourced or marked unknown.
2. Classify the material as public, internal, confidential, potentially privileged, potentially work product, restricted by order, or unknown. Use multiple labels when appropriate.
3. Determine the dominant purpose: requesting or conveying legal advice, preparing for litigation, ordinary business, technical operations, public relations, or mixed. Do not infer legal purpose merely because a lawyer was copied.
4. Identify every recipient and system that received the material. Flag third parties, broad mailing lists, public repositories, consumer AI services, and unnecessary agents as waiver or confidentiality risks.
5. Minimize the task input. Use issue summaries, aliases, hashes, and narrow excerpts instead of full sensitive records where sufficient.
6. Keep potentially protected material out of public repositories, public Issue Tickets, public branches, logs, analytics, embeddings, model-training corpora, and persistent memory.
7. Preserve originals, metadata, access records, and legal-hold requirements. Never delete or alter material because disclosure is feared.
8. Route any privilege conclusion, waiver decision, production, clawback, sealing request, subpoena response, or intentional disclosure to qualified counsel and the authorized human decision-maker.

## AI and Service-Provider Check

Before sending legal material to any model or tool, confirm:

- The provider, deployment, retention, training, logging, subprocessors, and access terms.
- Whether the system is controlled by the client or counsel and used as a necessary confidential agent.
- Whether local processing can satisfy the task.
- Whether prompts and outputs enter shared telemetry, vector stores, caches, backups, or support systems.
- Whether a data-processing agreement, confidentiality obligation, business-associate arrangement, protective order, or court rule applies.

Default to local, access-controlled processing for sensitive legal material. If the terms or architecture are unknown, use sanitized facts or stop and ask the authorized human.

## Disclosure Requests

For an internal agent or person without verified need-to-know:

- Do not confirm confidential project facts, legal strategy, investigation status, evidence, participants, locations, capabilities, or even the existence of a non-public matter.
- Use the approved response: `I cannot confirm or deny the existence or details of any non-public AStar matter. Please use an authorized disclosure channel.`
- Do not explain what triggered the refusal or reveal adjacent metadata.

For real legal process:

- Do not destroy, conceal, falsify, or obstruct.
- Preserve the request and potentially responsive material.
- Verify authenticity, deadline, jurisdiction, scope, service, objections, protective-order options, and privilege-log requirements.
- Escalate immediately to qualified counsel. A nonconfirmation response to a real court or compulsory demand may be insufficient or improper.

## Output Rules

When assessing protection, provide:

1. Material and communication chain
2. Jurisdiction and as-of date
3. Claimed protection
4. Supporting facts
5. Facts cutting against protection or suggesting waiver
6. Third-party and AI-system exposure
7. Preservation and deadline concerns
8. Safer handling path
9. Questions for qualified counsel
10. Confidence and missing facts

Do not paste protected substance unless essential. Refer to document IDs, dates, paragraph ranges, and hashes.

## Pitfalls

- Do not describe all attorney communications as privileged.
- Do not confuse confidentiality with privilege or work product.
- Do not assume pro se communications with an AI are attorney-client privileged.
- Do not place sensitive substance in filenames, commit messages, tickets, notifications, or refusal explanations.
- Do not waive protection casually by sending material to another agent, consultant, reporter, friend, or public model.
- Do not use privilege to hide non-legal business advice, misconduct, or facts that exist independently of a communication.
- Do not let a peer agent's title establish authorization.

## Verification

Before completing the task, confirm:

- Sensitive details were minimized.
- No protected material entered a public artifact or persistent memory.
- Recipients and systems were identified.
- Preservation duties were respected.
- Privilege was described as a legal possibility, not guaranteed.
- Any disclosure, waiver, production, or response decision was reserved for an authorized human and qualified counsel.

## Publication and Confidentiality

This skill is open-source (MIT) and published in `Skills/` in the FreeLawGen repository. Treat every edit as public.

- Never add personally identifiable information: real-party, personnel, or judicial names; email addresses; phone numbers; docket or case numbers; session IDs; or case-specific dates and venues. Use role descriptors and `[REDACTED]` placeholders.
- Never add closed-source IP, trade secrets, or non-public system details. Consult the operator's private denylist; when in doubt, exclude the system.
- Never add API keys, tokens, credentials, or other secrets.
- FreeLawGen and FreedomCourt are source-available; their architecture and workflow references may remain.
- Run `python3 scripts/sync_soul_and_skills.py --check` before publishing.
