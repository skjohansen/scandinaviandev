---
title: Secure by Design
description: >-
  Secure by design means security decisions are made while the design still
  fits on a whiteboard — and, under the Cyber Resilience Act, documented as
  evidence the pipeline produces on its own. A practical introduction for
  European product teams.
eyebrow: Knowledge bank
order: 2
reading_time: 7
lead: >-
  Secure by design is not a product feature and not a compliance project.
  It is the discipline of making security decisions at design time, when
  they are cheap, and letting the evidence appear as a by-product of the
  work. Here is what it actually means and how your team can start this
  week.
card_text: >-
  Security decisions are cheapest while the design still fits on a
  whiteboard. What secure by design actually means, the practices behind
  it, what the CRA expects of it — and how AI now enforces the patterns
  instead of just checking them.
offerings:
  - product-security-engineering
  - security-champions
  - security-due-diligence
cta_title: Build security by design into your team
cta_text: Book a 30-minute call and we will map your design process to secure-by-design practice and CRA expectations.
---

## What secure by design actually is

Secure by design is the practice of making security decisions while the
design still fits on a whiteboard: identifying what can go wrong, choosing
the mitigations, and recording both — before a single line of code is
written. It treats security as a property of the design, not a test phase
at the end.

Its power, like threat modeling's, is timing. A weakness removed at the
whiteboard costs a sentence. The same weakness found in production costs
an incident response, a patch cycle and your customers' trust. The
practice is a direct answer to the most expensive pattern in software:
bolting security on just before launch.

Under the EU Cyber Resilience Act, secure by design is no longer only
good engineering. The CRA's essential cybersecurity requirements attach
to the product from its design phase, and the regulation expects you to be
able to show that security was considered throughout development. As
manufacturer, the responsibility is yours regardless of who — or what —
wrote the code. A documented design decision is the simplest artefact
that demonstrates the practice: useful in an audit, and increasingly in
enterprise procurement, where CRA readiness is becoming a buying
criterion.

Three ideas carry the whole practice:

- **Security is a design activity.** Threats are considered when the
  architecture is drawn, not when the penetration test is booked.
- **Defaults are secure.** A product that is safe with its default
  configuration protects the customers who never read the manual — which
  is almost all of them.
- **Evidence is a by-product.** The record of who reviewed, what was
  decided and which tests ran is produced by the pipeline, not written by
  hand afterwards.

## The quick steps, in practice

1. **Draw the design, including trust boundaries.** Services, data
   stores, external integrations, and the boundaries where data crosses
   between parties. For most SaaS products this is a fifteen-minute
   diagram.
2. **Attack it on paper.** Walk the diagram and ask what can go wrong —
   STRIDE (Spoofing, Tampering, Repudiation, Information disclosure,
   Denial of service, Elevation of privilege) gives the conversation
   structure. Pick the threats that map to your real risks.
3. **Decide and record.** Each threat gets one of four treatments —
   mitigate, transfer, accept or eliminate — and the decision is written
   down, even when it is "accept". A decision that exists only in
   someone's head is not evidence.
4. **Make the defaults safe.** Ship with secure configuration out of the
   box: authentication on, secrets out of the code, least privilege by
   default. The customer who never changes a setting is your design's
   harshest test case.
5. **Let the pipeline produce the evidence.** Every merge records the
   named reviewer, every build records which tests ran, every release
   stamps the timestamp and sign-off. Agreeing the rule takes fifteen
   minutes; wiring the first automated log entry takes an afternoon.

## Making it stick

The failure mode of secure by design in SMEs is the big-initiative
approach: a security standard written once, announced, and quietly
ignored under delivery pressure. What works instead:

- **Design decisions, not security meetings.** The four questions run at
  design time, in the pull request, in writing, in the ticket — five
  minutes when a change crosses a trust boundary, not a workshop once a
  year.
- **Let security champions lead it.** One trained engineer per team
  keeps the quality of the decisions up and spreads the practice peer to
  peer.
- **Revisit when the design changes.** A stale security review is worse
  than none, because it creates false confidence. New integration means
  a new look at the diagram.
- **Keep the record selective.** If the pipeline captures everything, the
  volume of logs becomes its own problem. Record the decision, the
  reviewer and the test result — not every byte of output.

## Where AI changes the game

AI-assisted development changes secure by design in both directions at
once. It increases the volume of code that arrives without a human in the
loop — and it provides the only tool fast enough to keep the practice
running at that speed:

- **AI-assisted threat modeling turns a workshop exercise into a routine
  part of design**, proposing candidate threats from an architecture
  diagram in seconds and shifting engineers from staring at a blank
  whiteboard to reviewing and rejecting.
- **Automated security checks in the pipeline review AI output at the
  speed it is generated**, giving humans time for judgement instead of
  triage.
- **AI can enforce the patterns already present in your codebase** —
  flagging "this sibling function validates paths, this new one does not"
  faster than a tired reviewer, the class of gap that produced a real
  CVE in October 2026.
- **Accountability stays human.** AI proposes, reviews and summarises;
  a named human owns every merged change. That is also exactly what the
  CRA expects of you as manufacturer.

## The bottom line

Secure by design is a habit, not a deliverable: five minutes of security
thinking per design decision, safe defaults, and an evidence trail the
work produces on its own. The CRA expects it, your enterprise customers
will start asking for it, and the engineers you already have can own it —
that is what "security as a quality parameter" looks like in a product
team that actually ships. The services below are where we build exactly
this practice.

## Further reading

- [ENISA Secure by Design and Default Playbook](https://www.enisa.europa.eu/publications/enisa-secure-by-design-and-default-playbook) —
  the EU agency's principles and tangible guidance for applying secure by
  design and default requirements across the product lifecycle, with the
  individual playbooks also available on
  [GitHub](https://github.com/enisaeu/enisa-sbd-playbook/).
- [Secure by Design and Default Playbook (draft PDF)](https://www.enisa.europa.eu/sites/default/files/2026-03/ENISA_Secure_By_Design_and_Default_Playbook_v0.4_draft_for_consultation.pdf) —
  the consultation draft, for the details behind the principles.

---

*Disclaimer: this article describes our practical understanding of how to
read the Cyber Resilience Act. It is not legal advice — always check the
Commission's and ENISA's official pages and consult your own adviser
before acting on it.*
