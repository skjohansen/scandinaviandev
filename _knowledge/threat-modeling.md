---
title: Threat Modeling
description: >-
  Threat modeling is the cheapest security control you will ever deploy:
  finding attacks while they are still drawings on a whiteboard. A practical
  introduction for European product teams — and how to make it a habit.
eyebrow: Knowledge bank
order: 1
reading_time: 6
lead: >-
  Threat modeling means asking two simple questions about every design:
  "What can go wrong here?" and "What are we going to do about it?" —
  before a single line of code is written. Here is how your team can start
  this week, no security consultants required.
card_text: >-
  Ask "What can go wrong here?" while it is still cheap to answer. A
  practical introduction to threat modeling for product teams — the four
  questions, STRIDE made simple, and why AI now makes it a habit instead
  of a workshop.
offerings:
  - product-security-engineering
  - security-champions
  - tabletop-exercises
cta_title: Make threat modeling a habit in your team
cta_text: Book a 30-minute call and we will map threat modeling to your SDLC and design process.
---

## What threat modeling actually is

Threat modeling is a structured conversation about a design. You draw the
system — boxes, data flows, trust boundaries — and then deliberately
attack it on paper: What can go wrong here? What are we doing about it? Did
we do a good enough job?

That is the entire method. It comes from Adam Shostack's four questions,
and it is older than most of the frameworks your compliance team worries
about. Its power is not sophistication but timing: a threat you find at the
whiteboard costs a sentence to fix. The same threat found in production
costs an incident response, a patch cycle and your customers' trust.

## Why small teams get the most out of it

A common misconception is that threat modeling is for banks and
aerospace. In practice, small product teams benefit the most, because:

- **You change fast.** Every sprint introduces new data flows and
  integrations. Threat modeling is how you keep the security picture
  current without a separate review board.
- **You cannot hire your way out.** Security engineers are nearly
  impossible to recruit for an SME. Threat modeling turns the engineers
  you already have into your security capacity.
- **Regulators expect it.** The EU Cyber Resilience Act, NIS2 and ISO/IEC
  27034 all point at security by design. A documented threat model is the
  simplest artefact that shows you practise it — useful in an audit, and
  increasingly in enterprise procurement.

## The four questions, in practice

1. **What are we building?** Draw the system: services, data stores,
   external integrations, and the trust boundaries where data crosses
   between parties. For most SaaS products, this is a 15-minute diagram.
2. **What can go wrong?** Walk the diagram with STRIDE: Spoofing,
   Tampering, Repudiation, Information disclosure, Denial of service,
   Elevation of privilege. Do not turn it into a checkbox ritual — pick the
   threats that map to your real risks.
3. **What are we going to do about it?** Each threat gets one of four
   treatments: mitigate, transfer, accept or eliminate. Write the decision
   down, even when it is "accept".
4. **Did we do a good enough job?** Revisit the model when the design
   changes or a new integration is added. A stale threat model is worse
   than none, because it creates false confidence.

## Making it stick: five minutes, not workshops

The failure mode of threat modeling in SMEs is the big-workshop approach:
a full-day session, a 40-page report, and then nothing until next year.
What works instead:

- **Threat model at design time, in the pull request.** New endpoint that
  crosses a trust boundary? Five minutes on the four questions, in
  writing, in the ticket.
- **Let security champions lead it.** One trained engineer per team keeps
  the quality of the models up and spreads the practice peer to peer.
- **Rehearse the findings.** Take a past threat model and run a tabletop
  exercise against it: the attack path you predicted, now with people
  responding to it in real time. That is where you learn whether your
  mitigations actually hold.

## Where AI changes the game

AI-assisted threat modeling is the single biggest change to this practice
in twenty years. Large language models know the attack patterns and can
propose candidate threats from an architecture diagram in seconds. Used
well, they shift your engineers' job from "staring at a blank whiteboard"
to "reviewing and rejecting" — a much faster loop, and one that keeps the
human accountable for the judgement. Used badly, they produce checkbox
noise. The difference is a team that knows the four questions well enough
to supervise the tool.

## The bottom line

Threat modeling is not a deliverable; it is a habit. Five minutes per
design decision, owned by the engineers who write the code, occasionally
stress-tested in an exercise — that is what "security by design" looks
like in a product team that actually ships.

If you want to see how it fits your team, the services below are where we
build exactly this practice.
