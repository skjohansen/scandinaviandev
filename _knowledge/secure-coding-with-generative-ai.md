---
title: Secure Coding with Generative AI
description: >-
  The Cyber Resilience Act does not care whether a human or an AI wrote
  your code — as manufacturer you own the result either way. How to review
  AI-generated code like a fast junior developer, and let your pipeline
  produce the evidence instead of writing it by hand.
eyebrow: Knowledge bank
order: 2
reading_time: 7
lead: >-
  Generative AI writes code faster than any team can read it. That speed is
  the opportunity and the risk: the code is yours the moment you ship it,
  whoever or whatever drafted it. Here is how to keep AI-assisted
  development fast and defensible under the CRA at the same time.
card_text: >-
  The CRA does not distinguish between human-written and AI-written code.
  How to review AI output like a fast junior who never asks questions —
  and make your pipeline produce the evidence trail automatically.
offerings:
  - product-security-engineering
  - security-champions
  - security-due-diligence
cta_title: Make AI-assisted development CRA-ready
cta_text: Book a 30-minute call and we will map your AI-assisted SDLC to review, testing and evidence practices.
---

## The question is not *who* wrote the code

There is a comfortable wrong answer to AI-written code: "the AI wrote it,
so the AI is responsible." No regulator accepts it. The Cyber Resilience
Act attaches its essential cybersecurity requirements to the product,
not to the process that produced it. As manufacturer you are responsible
for the result — the design, the reviews, the tests, the dependency
checks, the vulnerability handling. If an AI assistant drafts a
vulnerable function, the vulnerability is yours the moment you ship it.

So the useful question is not *may the AI write our code?* but *can we
prove a human stood behind every line?* Secure coding with generative AI
is mostly the discipline you already know — applied at the speed the AI
sets.

## The real risk is volume, not intent

Research on AI-assisted development has found that generated code is not
automatically secure, and that developers can grow *more confident while
checking less* ([CCS 2023 study](https://arxiv.org/abs/2310.02059); a
large-scale analysis of public GitHub repositories:
[arXiv:2510.26103](https://arxiv.org/abs/2510.26103)). That second
finding is the dangerous one. Nobody is being careless; the code simply
arrives faster than a human can read it, and plausible-looking diffs get
the benefit of the doubt.

The mental model that works: **treat AI output as a contribution from a
fast junior developer who never tires, never asks questions, and now and
then invents an API that does not exist.** You would not merge a junior's
pull request unread. The bar for AI-generated code is exactly the same:
line by line, with tests, like any other contribution.

## It happened for real

In October 2026, [CVE-2026-113731](https://vibesecradar.com/cves/CVE-2026-113731/)
was published against djust, a Python web framework: a local MCP tool,
`find_handlers_for_template`, accepted any absolute filesystem path and
opened it — no path confinement — so a local client could probe which
files exist and pull handler names out of them
([GHSA-r57g-mc79-8hj2](https://github.com/advisories/GHSA-r57g-mc79-8hj2)).

The telling detail: a sibling tool in the same file already had the
correct confinement check. The AI drafted a new tool next to it, without
the guard, and nobody noticed until an external audit found it. Plausible
code, missing guard, and the manufacturer's name on the advisory. The
code is yours the moment you ship it, whoever or whatever drafted it.

## Secure by design: the review leaves a trail

The fastest *compliant* teams do not do extra paperwork — they build the
evidence into the workflow, so it appears as a by-product of the work:

- **Every merge records who reviewed the change** — a named human who can
  explain what the change does and why it is safe.
- **Every build records which tests ran and passed** — including the
  automated security checks that review AI output at the speed it is
  generated.
- **Every release stamps the timestamp and the sign-off** — so a
  regulator's or an enterprise customer's question is answered in an
  afternoon, because the record already exists.

Two guardrails on the evidence itself: capture only the important
information, or the volume of logs becomes its own problem; and agree the
review *rule* before wiring the pipeline — no AI-generated change is
merged without a named human reviewer. Agreeing the rule takes fifteen
minutes; wiring the first automated log entry takes an afternoon, and
after that nobody writes evidence by hand again.

## What this means for secure coding practice

Applied to secure coding, the AI changes your toolchain, not your
principles:

- **Readable, well-structured code first.** Readable code is what your
  engineers and their AI tools can safely build, review and maintain
  together.
- **Automated security checks in the pipeline review AI output** at the
  same speed it is generated — giving humans time for judgement instead
  of triage.
- **Secret scanning and dependency checks run on every change**, because
  AI assistants are just as happy to paste a token or an unvetted
  dependency into your project.
- **Security champions keep the human bar up**: one trained engineer per
  team who reviews the AI reviews, so "I read every line of that one"
  becomes a claim the whole team can stand behind.

## The bottom line

AI-assisted development is not a CRA problem, and it is not going away.
The teams that win with it do two things: review AI output like any other
contribution, and let their pipeline write the evidence as a by-product
of shipping. The code is yours the moment you ship it — the practices
above are how you make that a statement of confidence instead of a risk.

If you want help building this into your SDLC, the services below are
where we do exactly that.

---

*Disclaimer: this article describes our practical understanding of how to
read the Cyber Resilience Act. It is not legal advice — always check the
Commission's official pages and consult your own adviser before acting on
it.*
