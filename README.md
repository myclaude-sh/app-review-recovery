# App Review Recovery

[![Available on MyClaude](https://myclaude.sh/badge/available.svg)](https://myclaude.sh/p/app-review-recovery)

Draft store replies to 1-3 star app reviews using 34 patterns compiled from 2,863 public developer replies. Pure markdown, no scripts, no API key.

| | |
|---|---|
| **Category** | skills |
| **Version** | 1.0.0 |
| **Author** | [@hawkmill](https://myclaude.sh/u/hawkmill) |
| **License** | MIT |
| **Price** | Free |
| **Downloads** | 1 |

## Installation

### Via MyClaude CLI
```bash
myclaude install app-review-recovery
```

### Via Vercel Skills
```bash
npx skills add myclaude-sh/app-review-recovery
```

### Via Claude Code Plugin System
```
/plugin marketplace add myclaude-sh/registry
/plugin install app-review-recovery@myclaude-sh
```

## About

# App Review Recovery

34 patterns for replying to 1–3 star app reviews, taken from 2,863 public developer replies on 10 apps that actually answer their reviews.

A skill for anyone who has to write store replies — developers, support leads, or an AI agent that reads `SKILL.md`. Pure markdown: no scripts, no network, no API key.

```
34 patterns · 3 categories · 10 apps · Google Play · updated 2026-11-25
```

## Why this exists

Most advice on replying to bad reviews says the same thing: be empathetic, be fast, don't argue. Fine as far as it goes. It doesn't tell you what to write when someone says a charge they never made, or that your chatbot sent them in circles for an hour.

So I went to the source. I pulled the reviews of 26 large apps, kept the ones where the developer had replied, and read what the high-reply apps write — and what users posted afterwards.

Three things stood out.

**Replying is an app trait, not a category trait.** 16 of the 26 apps never reply at all. Of the 10 that do, two paste the same paragraph under nearly every review, and users have begun posting reviews about the template.

**A reply can't settle a charge or restore an account.** It can say who owns the problem and open one route to someone who can act. The replies that hold up do that and then stop.

**Replies rarely change a rating.** Of the "updated my review" edits I could check, most mention an app update. Two credit support getting in touch. Judge a reply by whether it opened a case, not by stars.

## What's inside

```
SKILL.md                  Router: classify the review, pick a sub-skill, follow the four-sentence shape
skills/
  billing-refund.md       11 patterns: unrecognized charges, denied refunds, trials, fees, stuck transfers
  account-suspension.md   12 patterns: closures, bans, verification loops, lockouts, recovery
  support-unreachable.md  11 patterns: canned-reply backlash, chatbot loops, bugs, accessibility
data/reply-patterns.json  Machine-readable: signals, strategy, do/don't, rewritten example, source listing
guides/
  anti-patterns.md        14 things not to write, and what users did in response
  escalation-playbook.md  Triage by severity, what a reply may commit to, when to stop replying
  rating-recovery.md      How to track rating changes, and why the numbers are weaker than you'd hope
research/
  harvest.md              Method, corpus table, confidence per claim, official references
  coverage.md             What's missing: iOS, crash/bug, feature requests, small-developer replies
```

## How to use it

Say one of these to your agent:

- *"Read `SKILL.md`, then draft a reply to this review: …"*
- *"Here's a draft reply to a 1-star refund complaint — check it against the anti-patterns."*
- *"Classify these 20 reviews and tell me which sub-skill each one routes to."*

`data/reply-patterns.json` is the single source of truth; the markdown files are prose around it.

### Example

Review: "Free trial was a scam, they charged my card the yearly fee and nobody will refund it."

> Your subscription is billed by Google Play, so the refund has to come from them. Request it from the order in Play's purchase history. We've put the steps in `<article on store subscriptions>`. If Play declines and you think that's wrong, tell us and we'll see what we can do on our side.

Pattern: `BILLING-STORE-MANAGED-SUBSCRIPTION-REDIRECT`. It says who owns the money, gives one route, and promises nothing.

## The four-sentence shape

Nearly every effective reply in the corpus fits this order. Drop a sentence when it does not apply; do not add a fifth.

1. **Name their situation.** One clause, in their terms.
2. **Give the thing only you can give.** The in-app path, the settings screen, the reason a check exists, the store that owns the refund.
3. **One route to a human.** Exactly one. Say what to bring.
4. **Stop.** No closing formula. "We're always here to help" under a review that says support never helped is the line users most clearly quote back as the problem.

## Anti-patterns at a glance

| Don't write | Because | Instead |
|---|---|---|
| The same paragraph under every review | Two apps did. Users noticed and said so. | Name the situation in the first sentence |
| "We're always here to help" under a review saying support failed | It's the line users quote back as the problem | `SUP-REPLY-COMPLAINT-ACKNOWLEDGE-PRIOR-FAILURE` |
| "Contact support" under a chatbot complaint | That sends them back to the bot | `SUP-AI-CHAT-LOOP-ROUTE-TO-HUMAN` |
| The cancellation policy as the answer | It starts an argument you can't win in public | `BILLING-REFUND-DENIED-NO-PUBLIC-VERDICT` |
| Why the account was closed | It confirms an accusation in public | `ACCT-CLOSURE-REGULATORY-BOUNDARY` |
| "Will be refunded within…" | A promise the person replying can't keep | A verb that commits to looking |
| A feedback board for an outage | A broken product is not a suggestion | `SUP-REPRO-DETAILS-REQUEST` |

The full list, with evidence for each, is in `guides/anti-patterns.md`.

## How it was built

15,894 public Google Play reviews, harvested 2026-11-25. 2,863 of them are 1–3 stars with a developer reply, spread across 10 apps in fintech, travel, retail, social, streaming, design and maps. I bucketed them by complaint type, read about 340 review-reply pairs in full, and wrote down the reply behaviours that kept coming up.

Nothing is quoted. Every pattern is a description of what the reply did. Per-claim confidence, the corpus table and the official references are in `research/harvest.md`.

### What it doesn't cover

- iOS. No App Store patterns yet — see `research/coverage.md`.
- Small apps. Every app in the corpus has a support desk and a help centre; the patterns assume you do too.
- Outcomes. Public data can't show that a reply caused a rating change.
- Other languages and storefronts. The sample is English, US.

## Getting your own review data

The corpus came out of [App Pain API](https://hawkmill.com/?src=app-review-recovery#get-key), which mines app-store reviews into clustered pain points. If you want the complaint mix for your own category or app, there's a free key.

## Links

- Source: https://github.com/hawkmill/app-review-recovery
- App Pain API: https://hawkmill.com

## License

Code: MIT. Content (`SKILL.md`, `skills/`, `data/`, `guides/`, `research/`): CC BY 4.0 — share and adapt with attribution to App Review Recovery. Reviews and replies remain the property of their authors and aren't included.


## Tags

`app-reviews` `developer-reply` `customer-support` `google-play` `review-management` `skill`

---

*Published on [MyClaude Marketplace](https://myclaude.sh/p/app-review-recovery) — the curated marketplace for the Claude Code ecosystem.*

*This repository is automatically mirrored from MyClaude. To publish updates, use `myclaude publish`.*
