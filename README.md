# Kinhin

**An AI closet stylist.** Photograph your clothes once. Each morning Kinhin picks an outfit for the
weather and the day ahead, from what you already own.

`Expo SDK 58` · `React Native` · `TypeScript (strict)` · `Supabase Edge Functions (Deno)` · `Postgres + RLS` ·
`Google Gemini` · `Vitest`

Status: pre-launch, iOS first. The source code is private; this page describes the product and its engineering.

## A look at it

| Today's pick, with the reason | First run: earn trust before advising | Dressing for an occasion |
|---|---|---|
| <img src="screenshots/today.png" width="250" alt="Today's outfit: oxford shirt, chinos, blazer and loafers, with why it works"> | <img src="screenshots/first-run.png" width="250" alt="First run screen asking for about 15 photographed pieces before the first pick"> | <img src="screenshots/plan.png" width="250" alt="Plan screen listing dress codes such as job interview and wedding guest"> |

Screens are from the web build with sample clothes. Kinhin is designed for iPhone.

**[Three problems I debugged while building it →](case-studies.md)**

## The problem

Most people own enough clothes and still wear the same few combinations. Style apps tend to push shopping or
guess confidently from very little. Kinhin starts from your own closet and earns trust before it gives advice.

## What it does

- Builds a structured closet from photos, one at a time or in batches, with user review.
- Picks today's outfit from the weather, the kind of day, style preferences and wear history.
- Learns from "Try another" reasons and adjusts in plain words ("warmer", "dressier").
- Dresses for occasions such as an interview or a date night, and names what is missing.
- Plans trips with a packing list.
- Works offline and without AI.

## Design principle: rules decide, AI assists

The model never decides what is allowed. A deterministic engine on the phone generates and checks outfits;
the model may only choose among candidates that already passed.

```mermaid
flowchart LR
  A[Closet] --> B[Wearability and category repair]
  B --> C[Day type or occasion rules]
  C --> D[Rules Guard: weather and clashes]
  D --> E[Scoring with seeded variety]
  E --> F{AI consent and<br/>2+ complete candidates?}
  F -- yes --> G[Model picks one and explains]
  G --> H[Explanation checked against the outfit]
  F -- no --> I[Rule-based pick and text]
  H --> J[Today's outfit]
  I --> J
```

- **Scoring** weighs formality, weather, colour, style, wear history, learned feedback and rotation.
- **Variety** comes from seeded sampling over scores, and rejected combinations do not come back.
- **No wrong answers to fill a gap:** if nothing passes, the user is told why.

## AI engineering

| Concern | Approach |
|---|---|
| Output shape | Schema-constrained JSON from Gemini, validated and clamped again on server and client |
| Hallucinated explanations | Checked against the real pieces, colours and temperature; otherwise rule-based text is shown |
| Self-contradicting photo tags | Audited, and confidence is held below the 0.6 review line |
| Misread intent ("too formal") | A local parser wins on direction over the model |
| Latency and failure | Bounded timeouts with a local fallback, so the app never waits on the model to work |
| Unsuitable photos | Appropriateness, readability, clothing and face checks before an item is trusted |
| Model changes | Versioned prompts shared by production and an evaluation harness |
| Cost and abuse | Per-user and project-wide daily limits that fail closed |

## Architecture and security

- **Client:** Expo / React Native. Business logic lives in pure TypeScript modules, separate from screens.
- **Backend:** Supabase Edge Functions; Postgres with row-level security; anonymous sign-in, so no account is needed.
- **Secrets:** provider keys stay on the server and CI fails if one appears in app code. Session tokens are kept in
  the iOS Keychain.
- **Data:** the closet lives on the phone; photos are downscaled before AI processing, which requires consent.
  Cloud backup is a separate opt-in.
- **Resilience:** stored data is parsed defensively, and a failed load never overwrites good data.

## Quality

- 750+ automated tests in Vitest, including "golden closet" fixtures that check picks still make sense.
- CI runs typecheck, lint, tests, an iOS bundle build, Edge Function typechecks and every database migration
  against a fresh database.

## Product decisions

| Decision | Why |
|---|---|
| The first pick waits for about 15 photographed pieces (a preview is optional) | Advice from three items feels random and loses trust |
| A day with no response is not counted as a rejection | Counting silence would misstate accuracy |
| Stopped asking for weight and birth year | Nothing used them, so there was no reason to hold them |
| Put the "should I buy this?" verdict on hold as a priority | A wrong answer costs the user real money |

Features are planned with a four-phase AI product framework: Discovery, Design, Develop, Deploy.

## My role

I am the founder and the forward deployed engineer: the product idea, priorities, trade-offs and reviews are mine.
I built it with an AI coding assistant (Claude Code).

## What comes next

A closed beta, then a public iOS launch. The open question for the beta is whether people keep coming back.

I am happy to give a live demo or walk through the design. [Message me on LinkedIn](https://www.linkedin.com/in/faisal-bhuiyan-uid/).

**Faisal Bhuiyan**
