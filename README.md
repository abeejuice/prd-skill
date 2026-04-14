# /prd

**don't cry the next time you need to write a prd.**

A [Claude Code](https://claude.ai/code) skill that turns any URL, feature idea, or product concept into a structured, jargon-free PRD — in minutes, not days.

![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-orange?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-black?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

---

## the problem

You have a product. Or an idea. Or a site someone handed you and said "document this." And now you need a PRD — a real one, with flows and features and user roles that your team can actually build from.

So you open a Google Doc. You stare at it. You write "Overview" and then go make a coffee.

Two hours later you have a half-baked bullet list, three tabs of competitor research you never used, and a mild existential crisis about whether you even know what your own product does.

**There is a better way.**

---

## what it does

- **Point it at a URL** — it audits the entire site, clicks through every flow, and writes the PRD for you
- **Describe an idea** — it interviews you until it understands what you're building, then writes the PRD
- **Always asks before it assumes** — a built-in `/grill-me` interview runs first, every time, so the output actually matches what you need
- Saves the finished document as a `.md` file to your Desktop, named whatever you want

---

## who it's for

**The vibe coder who shipped something and has no idea what they built.**
You moved fast. The product works. Now an investor wants a spec doc and you're realising you never wrote one. Point `/prd` at your URL and get a full feature map in minutes.

**The solo founder making their first engineering hire.**
You need to hand someone a brief that doesn't say "make it like Airbnb but for dogs." `/prd` interviews you, extracts the vision, and produces something an engineer can actually work from.

**The PM who inherited a product with zero documentation.**
Legacy codebase, zero specs, a new roadmap due Friday. Drop the URL into `/prd` and get a base-of-knowledge document before the standup.

**The agency or freelancer onboarding a new client.**
Stop spending the first two weeks just figuring out what the thing does. Run `/prd` on the client's product on day one and walk into the kickoff already knowing more than they expected.

**The non-technical founder who has an idea but can't write a spec.**
You know what problem you're solving and who for. You just don't know how to turn that into something a developer can execute. `/prd` asks you the right questions and writes the spec from your answers.

---

## see it in action

Here's a snippet from a real `/prd` output — generated from a food delivery app called QuickBite:

```markdown
# QuickBite — Product Requirements Document (PRD)

> Purpose: Base of knowledge for the product team documenting all live features and flows.
> Scope: Full product — Customer, Restaurant Owner, and Delivery Driver roles.
> Detail level: Happy path flows only.

---

## Platform Overview

QuickBite is a food delivery platform connecting customers with local restaurants
through a network of independent delivery drivers. Customers browse and order,
restaurants manage incoming orders and menus, and drivers pick up and deliver —
all coordinated in real time through a single platform.

---

## User Roles

| Role               | Description                                      | Access                                      |
|--------------------|--------------------------------------------------|---------------------------------------------|
| Customer           | End user placing food orders                     | Browse, Order, Track, Reviews               |
| Restaurant Owner   | Manages menu, hours, and incoming orders         | Restaurant Dashboard, Order Management      |
| Delivery Driver    | Picks up and delivers orders                     | Driver App, Earnings Dashboard              |

---

## Module 2 — Checkout & Payment

**Who uses it:** Customer
**What it is:** The flow from cart confirmation through to a placed, paid order.

### Feature Overview
- Cart review with itemised breakdown and quantities
- Delivery address entry with saved address support
- Delivery time selection (ASAP or scheduled)
- Payment method selection (saved cards, new card, digital wallets)
- Promo code entry
- Order summary before final confirmation
- Real-time order confirmation with estimated delivery time

### Workflow 2.1 — Customer places an order
1. Customer reviews their cart and confirms item quantities.
2. Customer selects or enters a delivery address.
3. Customer chooses delivery time — "As soon as possible" or a scheduled slot.
4. Customer selects a saved payment method or adds a new one.
5. Customer optionally enters a promo code — the discount is applied immediately.
6. Customer reviews the full order summary including subtotal, delivery fee, and total.
7. Customer taps "Place Order."
8. A confirmation screen appears with the order number and estimated delivery window.
9. The restaurant receives the order instantly.
```

---

## how it works

1. **Grill-me interview** — before anything else, `/prd` asks you 6 targeted questions: what the input is, who the PRD is for, what scope to cover, which roles to document, how to organise the flows, and whether to include edge cases. One question at a time. No assumptions.

2. **Dependency check** — if you provided a URL, it confirms that all the browser tools it needs are installed and ready. If anything is missing, it installs it automatically.

3. **Full site audit** — using `/gstack` and Puppeteer, it navigates every page, clicks every button, opens every modal, and reads every screen. Nothing gets skipped.

4. **PRD writing** — structures everything it found into a clean, jargon-free document: Platform Overview, User Roles, and a module-by-module breakdown with Feature Overviews and numbered workflow steps.

5. **Saved to your Desktop** — asks you what to name the file, then saves it as a `.md` file right to your Desktop.

---

## installation

**Step 1** — Install the `/grill-me` dependency:
```bash
npx skills@latest add mattpocock/skills/grill-me --yes
```

**Step 2** — Install the `/prd` skill:
```bash
npx skills@latest add [your-github-username]/prd --yes
```

That's it.

---

## usage

Open Claude Code and type:

```
/prd
```

Then follow the prompts. You can start with:
- A URL: `https://your-product.com`
- An idea: `"a marketplace for renting camera equipment"`
- A feature: `"a waitlist system for our SaaS"`

The skill handles the rest.

---

## requirements

| Requirement | Notes |
|-------------|-------|
| [Claude Code](https://claude.ai/code) | Required — this is a Claude Code skill |
| [Puppeteer MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) | Required for URL-based audits |
| `/gstack` | Auto-installed if missing |
| `/grill-me` | Auto-installed if missing |

---

## contributing

This skill was born out of a real workflow that produced a real PRD. If you've used `/prd` and found a way to make it better — sharper questions, a richer output format, better handling of single-page apps or auth-gated products — open a PR.

Specific things that would make this better:
- Handling login/auth flows before auditing (cookie import)
- Output formats beyond Markdown (Notion, Confluence, Google Docs)
- Multi-language support for non-English products
- A `--quick` mode for idea inputs that skips the deep interview

All contributions welcome. This is a tool built by someone who was tired of staring at a blank Google Doc — if you've felt that too, you're in the right place.

---

## license

MIT — do whatever you want with it.

---

*built with [Claude Code](https://claude.ai/code) · powered by [`/grill-me`](https://github.com/mattpocock/skills) and [`/gstack`](https://github.com/garrytan/skills)*
