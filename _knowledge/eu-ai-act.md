---
title: EU AI Act
description: >-
  The EU AI Act sorts artificial intelligence by risk, not by technology.
  What the regulation actually demands, the dates that matter after the
  2026 Digital Omnibus, and how to prepare without turning it into a fire
  drill.
eyebrow: Knowledge bank
order: 4
reading_time: 7
lead: >-
  The AI Act's prohibitions and GPAI rules are already in force,
  transparency duties apply since August 2026, and the high-risk regime
  lands in December 2027. Here is what the AI Act means for your AI
  systems, and how to get ready one step at a time.
card_text: >-
  The EU AI Act regulates AI by risk, not by technology: banned
  practices, high-risk systems, transparency duties and separate rules
  for general-purpose models. A practical introduction to the
  obligations, the dates after the 2026 Digital Omnibus, and how to
  prepare.
offerings:
  - product-security-engineering
  - security-due-diligence
  - fractional-ciso
cta_title: Get AI Act-ready without the fire drill
cta_text: Book a 30-minute call and we will map the AI Act obligations to your AI systems and development pipeline.
---

## What the EU AI Act actually is

The EU AI Act (Regulation (EU) 2024/1689) is the first comprehensive law
regulating artificial intelligence. Its core idea: AI is regulated by
risk, not by technology. Every AI system is sorted into one of four
buckets:

- **Prohibited practices.** AI that manipulates users subliminally,
  exploits vulnerabilities, enables social scoring by public authorities,
  or performs real-time biometric identification in public spaces (with
  narrow law enforcement exceptions). In force since 2 February 2025.
- **High-risk systems.** AI used in areas like hiring, credit scoring,
  education, critical infrastructure or law enforcement. Providers need
  a risk management system, quality data governance, technical
  documentation, human oversight, accuracy and robustness, plus
  conformity assessment, CE marking and registration in 
the EU database.
- **Transparency duties.** Chatbots must disclose they are AI, and
  AI-generated and manipulated content (deepfakes) must be labelled and
  machine-readable marked.
- **General-purpose AI models (GPAI).** A separate regime for foundation
  models: technical documentation, training-data summaries and copyright
  compliance, with extra obligations (adversarial testing, incident
  reporting) for models with systemic risk.

The timeline is phased: prohibitions since February 2025, GPAI rules
since August 2025, transparency duties since 2 August 2026, and, after
the 2026 Digital Omnibus, high-risk obligations for Annex III systems on
2 December 2027 and for AI embedded in regulated products (Annex I) on
2 August 2028.

It is worth knowing where this design comes from. The Act is
primarily modeled on EU **product safety legislation**: the high-risk
regime borrows the New Legislative Framework playbook used for machinery,
toys and medical devices, including conformity assessment, harmonised
standards, CE marking, and the split between standalone systems (Annex
III) and AI embedded in already-regulated products (Annex I). An AI
system is treated as a product placed on the market, and its provider
carries the manufacturer's role.

But the Act also stretches past classic product rules. It adds governance
machinery (an AI Office, national authorities, an EU database) and,
unusually, duties on the **use side**: deployers of high-risk systems
have their own obligations, such as human oversight, monitoring and, for
public bodies, fundamental rights impact assessments. Product safety law
stops at the point of sale; the AI Act follows the system into operation.

For companies in EU member states such as Denmark and Sweden, one more point matters:
the AI Act is a **regulation, not a directive**. It applies directly, in
full, the moment its provisions take effect, without Denmark or Sweden (or any other
member state) needing a separate national transposition law. There is no
waiting for a implementation act, and no national discretion
over the core requirements. What member states do add is enforcement:
each state designates its national supervisory authority and sets
national penalty rules within the Act's fine framework.

## What counts as an "AI system"

Everything in the Act hangs on one definition, Article 3(1):

> "'AI system' means a machine-based system that is designed to operate
> with varying levels of autonomy and that may exhibit adaptiveness after
> deployment, and that, for explicit or implicit objectives, infers, from
> the input it receives, how to generate outputs such as predictions,
> content, recommendations, or decisions that can influence physical or
> virtual environments;"

Read it carefully and notice how wide it is. The definition does not
mention machine learning, neural networks or any specific technique. The
two operative elements are **autonomy** (the system determines its
outputs with varying levels of autonomy) and **inference** (it infers,
from the input it receives, how to generate outputs). The outputs
listed, predictions, content, recommendations and decisions,
deliberately cover the full landscape:

- **Generative models**: image and video generators, text-to-speech,
  and large language models, including copilots and chat interfaces
  built on them.
- **Classic machine learning**: fraud detection, churn prediction,
  demand forecasting, credit scoring, anomaly detection, anything that
  learns patterns from data and predicts or classifies.
- **Recommender systems**: product, content and feed ranking engines,
  even relatively simple collaborative-filtering ones.
- **Computer vision and perception**: object detection, face
  recognition, quality inspection from camera feeds.
- **Robotics and agents**: autonomous systems and AI agents that plan
  and act on physical or virtual environments.

For most software teams the surprise is the reach into "ordinary"
analytics: a scikit-learn model in a back-office dashboard is an AI
system just as much as a frontier LLM. What is generally **not** covered
are basic data processing and deterministic rule engines: a workflow
that applies fixed, human-defined rules to inputs without inferring
anything from the data it receives falls outside the definition. In
grey-zone cases, the Commission's guidelines on the AI system
definition are the place to check.

## The quick steps, in practice

1. **Inventory your AI systems.** List everything you build, buy, embed
   or deploy: your own models, third-party models you integrate
   (including copilots and chat APIs), and AI features in products you
   sell in the EU.
2. **Classify each system.** Sort them against the four buckets. Most
   business AI ends up in the transparency bucket or below the
   high-risk threshold; the surprises usually come from HR, credit and
   safety functions that quietly meet an Annex III category.
3. **Check the prohibitions now.** They already apply. Walk your use
   cases against Article 5: no social scoring, no manipulative design,
   no real-time biometrics in public spaces.
4. **Close the transparency gaps.** Disclose chatbots as AI, label
   AI-generated content, and mark synthetic media so it is
   machine-readable. This is live since August 2026 and cheap to fix in
   the UI.
5. **Plan for the high-risk regime.** If you have Annex III systems,
   budget the December 2027 date: risk management, documentation, human
   oversight, QMS, conformity assessment and CE marking do not appear
   overnight.

## Making it stick

- **Maintain a living AI register.** New models and AI features ship
  every sprint. The regis
ter should record system, purpose, provider,
  risk class and evidence, and be reviewed quarterly.
- **Make classification a gate, not a project.** Add an "AI impact
  check" to your design and procurement process, the same way you treat
  threat modelling or DPIAs.
- **Flow obligations through contracts.** If you deploy a vendor's AI
  system, you are a deployer with duties of your own. If you build on
  third-party models, get the documentation the Act expects from the
  GPAI provider.
- **Reuse what you already have.** Risk management, documentation and
  human oversight are familiar from ISO 27001, GDPR and the CRA. One
  coherent compliance picture beats three parallel programmes.
- **Train the product people.** The classification questions land on
  product managers and designers, not only on legal. An hour of
  training prevents most misclassifications.

## Where AI changes the game

- **The regulated subject is AI itself.** Unlike the CRA, where AI is
  one angle among many, here AI is the topic: the whole regulation is
  about building and deploying it responsibly.
- **Security is built in.** High-risk systems must be resilient against
  attempts to manipulate the model or its training data: data poisoning,
  model inversion and adversarial examples are named threats. Secure AI
  development and the CRA's requirements overlap heavily; build one
  pipeline that satisfies both.
- **AI accelerates its own compliance.** Drafting technical
  documentation, mapping obligations to controls and classifying use
  cases are structured, text-heavy work where AI tooling saves weeks;
  the judgement stays with your people.
- **Assume the Act will keep moving.** The 2026 Digital Omnibus already
  moved the high-risk deadlines. Track the Commission's guidance and
  codes of practice rather than treating any single date as permanent.

## The bottom line

The AI Act sets fines of up to EUR 35 million or 7% of global turnover
for prohibited practices, and up to EUR 15 millio
n or 3% for other
violations. But the real argument for starting now is simpler: the
prohibitions and GPAI rules are already enforceable, transparency duties
are live, and customers and procurement teams increasingly ask for AI
governance before they ask regulators to.

Teams that inventory, classify and gate their AI work today convert the
December 2027 deadline from a fire drill into a routine.

At Scandinavian Dev we help you do exactly that: from your AI system
inventory and risk classification, over secure AI development in your
existing pipeline, to the documentation and oversight the AI Act
demands.

## Further reading

- [European Commission: AI Act Single Information Platform](https://ai-act-service-desk.ec.europa.eu/en)
- [European Commission: The AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [Regulation (EU) 2024/1689, full text](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Regulation AI: AI Act deadlines after the 2026 Omnibus](https://www.regulation-ai.eu/en/deadlines/)
