---
title: Secure Coding with Generative AI
description: >-
  What secure coding with generative AI actually is: the CRA holds the
  manufacturer responsible regardless of author, research shows generated
  code is not automatically secure, and the fix is a review bar plus
  pipeline-generated evidence. A practical introduction for European
  product teams.
eyebrow: Knowledge bank
order: 2
reading_time: 7
lead: >-
  Secure coding with generative AI is not a new discipline — it is your
  existing review, testing and evidence practices applied at the speed
  the AI sets. Here is what the Cyber Resilience Act and current research
  expect, and how your team can start this week.
card_text: >-
  The CRA does not distinguish between human-written and AI-written code,
  and research shows generated code is not automatically secure. What
  secure coding with generative AI actually is: the review bar, the
  evidence trail, and how AI itself helps enforce both.
offerings:
  - product-security-engineering
  - security-champions
  - security-due-diligence
cta_title: Make AI-assisted development CRA-ready
cta_text: Book a 30-minute call and we will map your AI-assisted SDLC to review, testing and evidence practices.
---

## What secure coding with generative AI actually is

Secure coding with generative AI is the practice of treating AI-generated
code exactly like any other contribution: reviewed line by line, tested,
and checked for dependencies and secrets — while letting the pipeline
produce the compliance evidence as a by-product of the work.

The Cyber Resilience Act's essential cybersecurity requirements attach to
the product, not to the process that produced it. Nowhere does the
regulation distinguish between human-written and machine-written code: as
manufacturer you are responsible for the design, the reviews, the tests
and the vulnerability handling either way. If an AI assistant drafts a
vulnerable function, the vulnerability is yours the moment you ship it.

That is the entire practice. Its power, like threat modeling's, is timing:
a weakness you catch in review costs a comment to fix. The same weakness
found in production costs an incident response, a patch cycle and your
customers' trust. AI has not changed this trade-off — it has raised the
stakes, because the volume of code arriving for review is now larger than
any team can read casually.

The research is consistent on three points: generated code is not
automatically secure ([CCS 2023 study](https://arxiv.org/abs/2310.02059));
AI-assisted repositories change faster, with more churn, than
human-maintained ones ([arXiv:2510.26103](https://arxiv.org/abs/2510.26103));
and developers report higher confidence in code they have reviewed less
thoroughly. In October 2026 this played out in public: a local tool in the
djust web framework was published with
[CVE-2026-113731](https://vibesecradar.com/cves/CVE-2026-113731/) — an
absolute filesystem path opened without confinement
([GHSA-r57g-mc79-8hj2](https://github.com/advisories/GHSA-r57g-mc79-8hj2)).
The change was AI-drafted, a sibling tool in the same file already had the
correct guard, and no reviewer noticed until an external audit found it.

## The quick steps, in practice

1. **Write the review rule down.** No AI-generated change is merged
   without a named human reviewer who can explain what the change does
   and why it is safe. Agreeing this takes fifteen minutes.
2. **Set the review bar.** Review generated diffs like any other
   contribution: line by line, with tests. A useful framing: treat AI
   output as a contribution from a fast junior developer who never tires,
   never asks questions, and occasionally invents an API that does not
   exist.
3. **Wire the evidence into the pipeline.** Every merge records the named
   reviewer, every build records which tests ran and passed, every
   release stamps the timestamp and sign-off. The first automated log
   entry takes an afternoon; after that nobody writes evidence by hand.
4. **Scan dependencies and secrets on every change.** AI assistants are
   as willing to add an unvetted dependency or a hardcoded token as any
   hurried developer. Both checks belong in the pipeline, running at
   generation speed.
5. **Keep one accountable human per team.** Automated checks do not
   remove judgement. A security champion owns the decisions when a check
   flags generated code.

## Making it stick

The failure mode is the big-policy approach: a security standard written
once, announced, and then quietly ignored under delivery pressure. What
works instead:

- **Review at the pull request, not at the release.** The evidence and the
  scrutiny attach to each change when it happens, not in a batch before
  shipping.
- **Let security champions carry the bar.** One trained engineer per team
  keeps review quality up and spreads the practice peer to peer — and
  reviews the reviewers.
- **Keep the record selective.** If the pipeline captures everything, the
  volume of logs becomes its own problem. Record the reviewer, the test
  result and the sign-off — not every byte of output.
- **Rehearse the trail.** Occasionally ask of a past change: could we
  show, in an afternoon, who reviewed it and what tests ran? If the
  answer requires memory instead of a log, the practice is not sticking
  yet.

## Where AI changes the game

AI changes secure coding in both directions at once. It increases the
volume of code that needs review — and it provides the only tool that can
review at that same speed:

- **Automated security checks in the pipeline review AI output at the
  speed it is generated**, giving humans time for judgement instead of
  triage.
- **AI-assisted review finds the missing guard** the djust case was about:
  a model comparing a new tool against the patterns already present in
  the codebase flags "this sibling function validates paths, this one
  does not" faster than a tired reviewer.
- **AI drafts the security controls too** — threat model candidates, test
  scaffolding, dependency summaries — so the security work scales with
  the feature work.
- **The accountability stays human.** AI can propose, review and
  summarise; the named reviewer who merges the change owns it. That is
  also exactly what the CRA expects of you as manufacturer.

Used well, AI turns evidence generation from paperwork into a
by-product. Used badly, it produces checkbox noise. The difference is a
team that knows the practices above well enough to supervise the tool.

## The bottom line

Secure coding with generative AI is not a new discipline — it is your
existing practices, enforced at AI speed: a named reviewer behind every
change, tests and security checks in the pipeline, and an evidence trail
the work produces on its own. The CRA does not care who wrote the code;
it cares that you can prove a human stood behind it. The services below
are where we build exactly this practice into your SDLC.

---

*Disclaimer: this article describes our practical understanding of how to
read the Cyber Resilience Act. It is not legal advice — always check the
Commission's official pages and consult your own adviser before acting on
it.*
