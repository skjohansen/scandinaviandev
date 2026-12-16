---
title: Secure Coding with Generative AI
description: >-
  What the Cyber Resilience Act and current research say about AI-generated
  code: the manufacturer is responsible regardless of author, generated code
  is not automatically secure, and compliance evidence must come from the
  pipeline, not from paperwork.
eyebrow: Knowledge bank
order: 2
reading_time: 7
lead: >-
  The Cyber Resilience Act attaches its cybersecurity requirements to the
  product, not to the process that produced it. This article summarises
  what that means when part of your code is drafted by an AI — what the
  regulation expects, what the research shows, and which practices make
  AI-assisted development both fast and defensible.
card_text: >-
  What the CRA and current research actually say about AI-written code:
  responsibility follows the product, not the author; generated code is
  not automatically secure; and the evidence trail must be produced by
  the pipeline, not by hand.
offerings:
  - product-security-engineering
  - security-champions
  - security-due-diligence
cta_title: Make AI-assisted development CRA-ready
cta_text: Book a 30-minute call and we will map your AI-assisted SDLC to review, testing and evidence practices.
---

## What the CRA requires, regardless of author

The Cyber Resilience Act's essential cybersecurity requirements attach to
the product, not to the process that produced it. As manufacturer you are
responsible for the result: the design, the reviews, the tests, the
dependency checks and the vulnerability handling. Nowhere does the
regulation distinguish between human-written and machine-written code. If
an AI assistant drafts a vulnerable function, the vulnerability is yours
the moment you ship it.

Two consequences follow for secure coding practice:

- **Responsibility cannot be delegated to a tool.** Every change needs a
  named human who can explain what it does and why it is safe.
- **Compliance evidence must exist as artefacts**, not as recollection. If
  a regulator or an enterprise customer asks who reviewed a change, "we
  trust our engineer" is not evidence; a recorded review with a name, a
  test run and a timestamp is.

The harmonised standards and Commission guidance are still arriving, so
confirm the current wording on the official Commission and ENISA pages
before you rely on any summary, including this one.

## What the research shows about generated code

Three findings from published research define the risk:

1. **Generated code is not automatically secure.** A 2023 study presented
   at CCS found that large language models frequently produce code with
   exploitable weaknesses, and that typical prompts yield insecure output
   ([arXiv:2310.02059](https://arxiv.org/abs/2310.02059)).
2. **Volume outpaces review capacity.** A large-scale analysis of public
   GitHub repositories found security-relevant differences in how
   AI-assisted repositories evolve, with more churn and faster change
   than human-maintained equivalents
   ([arXiv:2510.26103](https://arxiv.org/abs/2510.26103)).
3. **Confidence grows faster than scrutiny.** The same body of work
   observes that developers using AI assistants report higher confidence
   in code they have reviewed less thoroughly.

Together these define the actual threat model: not malicious AI, but
plausible code arriving faster than a team can read it, reviewed by
humans who feel more assured than they have reason to be.

## A documented case: CVE-2026-113731

In October 2026, [CVE-2026-113731](https://vibesecradar.com/cves/CVE-2026-113731/)
was published against djust, a Python web framework: a local MCP tool,
`find_handlers_for_template`, accepted any absolute filesystem path and
opened it, without path confinement, allowing a local client to probe
which files exist and extract handler names from them
([GHSA-r57g-mc79-8hj2](https://github.com/advisories/GHSA-r57g-mc79-8hj2)).
The maintainers rated it Low and fixed it in the next release.

Two facts make the case instructive. First, the change was traced to
AI-drafted code: the tool was introduced without the guard. Second, a
sibling tool in the same file already contained the correct confinement
check, rejecting paths outside the project directory. The security
pattern existed in the codebase; the generated code simply did not follow
it, and no reviewer noticed until an external audit found it. The
manufacturer's name still went on the advisory.

## The four practices that follow

The findings above map directly onto four engineering practices. None of
them is specific to AI; all of them matter more because of it.

### 1. Review generated code like any other contribution

Apply the existing bar for untrusted contributions: line-by-line review,
tests, and automated security checks. A useful framing: treat AI output
as a contribution from a fast junior developer who never asks questions
and occasionally invents an API that does not exist. You would not merge
a junior's pull request unread; generated code gets the same treatment.

### 2. Let the pipeline produce the evidence

Compliance evidence should be a by-product of the work, not a separate
documentation task:

- every merge records the named reviewer,
- every build records which tests ran and passed, including automated
  security checks on the diff,
- every release stamps the timestamp and the sign-off.

Teams that release daily and answer an audit in an afternoon do so
because the record already exists. Keep the record selective: capturing
everything produces its own noise problem.

### 3. Check dependencies and secrets on every change

AI assistants are as willing to add an unvetted dependency or a hardcoded
token as any hurried developer. Dependency scanning and secret detection
belong in the pipeline, running on every change at generation speed.

### 4. Keep a human accountable per team

Automated checks do not remove the need for judgement. A security
champion — one trained engineer per team — keeps the review quality up
and owns the decision when a check flags generated code.

## The bottom line

The regulation does not care who wrote the code, and the research says
generated code is not secure by default. The practices that follow —
review at the same bar, evidence from the pipeline, dependency and secret
scanning, and a named human per team — are what make AI-assisted
development compatible with both. The code is yours the moment you ship
it; these practices are how you make that a statement of confidence.

If you want help building this into your SDLC, the services below are
where we do exactly that.

---

*Disclaimer: this article describes our practical understanding of how to
read the Cyber Resilience Act. It is not legal advice — always check the
Commission's official pages and consult your own adviser before acting on
it.*
