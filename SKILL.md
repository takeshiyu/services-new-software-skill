---
name: services-new-software
description: >
  Business model analysis framework based on Sequoia's "Services: The New Software" thesis.
  Use this skill whenever the user discusses side project ideas, micro-SaaS concepts, AI product
  strategies, business models, monetization approaches, or asks "should I build X". Also trigger
  when the user evaluates whether a product idea is defensible, discusses competitive moats,
  or considers how AI model improvements affect their product. This skill prevents the common
  mistake of building yet another AI tool that gets commoditized by the next model upgrade.
---

# Services: The New Software — Business Analysis Framework

Source: Julien Bek (Sequoia Capital), March 2026
https://sequoiacap.com/article/services-the-new-software/

## Core Thesis

The next $1T company will be a software company masquerading as a services firm.

- If you sell the **tool**, you're in a race against the model. Every model upgrade threatens you.
- If you sell the **work**, every model upgrade makes your service faster, cheaper, and harder to compete with.
- For every $1 spent on software, $6 are spent on services. Autopilots capture the work budget, not the tool budget.

## Framework: Two Axes of Analysis

When evaluating any product idea, classify the work along two axes:

### Axis 1: Intelligence vs Judgement

| Intelligence | Judgement |
|---|---|
| Rules are complex but they ARE rules | Requires experience, taste, instinct |
| Can be codified and automated | Built on years of practice |
| AI can do this autonomously today | AI needs proprietary data to learn this |
| Example: translating spec → code | Example: deciding what feature to build next |
| Example: OCR + matching invoices | Example: deciding whether to accept a partial shipment |
| Example: drafting an NDA | Example: negotiating deal terms |

**Key insight**: Today's judgement becomes tomorrow's intelligence. As your AI accumulates domain data, the frontier shifts. This is the flywheel.

### Axis 2: Outsourced vs Insourced

| Outsourced (start here) | Insourced (expand here later) |
|---|---|
| Company already accepts external work | Replacing headcount = reorg |
| Existing budget line to substitute | Need to justify new budget |
| Buyer already purchasing an outcome | Buyer purchasing labor hours |
| Substitution = vendor swap (low friction) | Substitution = organizational change (high friction) |

## The Autopilot Checklist

When the user proposes a product idea, run through these questions:

### 1. Tool or Outcome?

Ask: "Are you selling a tool that helps someone do work, or are you selling the completed work itself?"

- **Bad**: "An AI tool that helps warehouse staff match invoices" (Copilot — tool budget, model-upgrade risk)
- **Good**: "Send us your invoices, receive matched purchase orders with exceptions flagged" (Autopilot — work budget, model-upgrade benefit)

### 2. Intelligence or Judgement?

Ask: "Is the core task rule-based (even if complex), or does it require human experience and taste?"

- High intelligence ratio → Autopilot can win now
- High judgement ratio → Start with the intelligence wedge, compound toward judgement

### 3. Already Outsourced?

Ask: "Do companies already pay someone external to do this work?"

- Yes → Vendor swap. Low sales friction. Start here.
- No → Reorg required. Higher friction. This is long-term TAM, not the wedge.

### 4. Model Upgrade Test

Ask: "When Claude/GPT gets 10x better next year, does that help you or kill you?"

- If it **kills you** → You're selling a tool. Rethink.
- If it **helps you** → You're selling an outcome. Your costs drop, margins rise.

### 5. Flywheel Potential

Ask: "Does doing more work generate proprietary data that makes your service better?"

- Yes → Defensible moat. Competitors with the same base model can't replicate your accumulated judgement data.
- No → Commodity risk. Anyone with the same API key can build the same thing.

## Response Template

When analyzing a product idea, structure the response as:

```
## Autopilot Analysis: [Product Idea]

**What you're selling**: Tool or Outcome?
**Work classification**: X% Intelligence / Y% Judgement
**Current state**: Outsourced or Insourced?
**Model upgrade impact**: Threat or Tailwind?
**Flywheel**: What proprietary data compounds over time?

### Verdict
[Is this positioned as a defensible autopilot, or a commoditizable copilot?]

### Recommended Pivot (if needed)
[How to reposition from tool → outcome]
```

## Common Traps to Flag

1. **"AI-powered X tool"** — If the pitch starts with "AI-powered", it's probably a tool, not an outcome. Reframe around what work gets done.

2. **"Dashboard / Analytics for Y"** — Dashboards are tools. Ask: can you do the work the dashboard is supposed to inform, instead of showing the dashboard?

3. **"Copilot for Z profession"** — The profession IS the competitor. When the model improves, the professional uses the model directly. Ask: can you sell to the professional's *customer* instead?

4. **"Automating internal workflow"** — If it's only useful inside one company, it's not a product. If it's a workflow many companies outsource, it's an autopilot opportunity.

5. **Feature vs Service test** — "Can the next Claude version do this as a built-in feature?" If yes, you're building a feature, not a business.

## Customization

These guidelines are designed to be extended with your own market and domain context. Add sections like:

```markdown
## Context: [Your Market] Considerations

- What outsourcing patterns exist in your market?
- What regulatory compliance work is rule-based and outsourced?
- What is the typical budget sensitivity for your target customers?

## Context: [Your Domain] Opportunities

- What specific intelligence-heavy tasks exist?
- What is the flywheel data that compounds over time?
```
