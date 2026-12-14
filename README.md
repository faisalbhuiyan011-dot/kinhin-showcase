# Kinhin

**An AI closet stylist for men.** Photograph your clothes once. Each morning Kinhin picks an outfit for the
weather and the day ahead, from what you already own.

Status: pre-launch, iOS first. The source code is private; this page describes the product and how it was built.

## The problem

Most men own enough clothes and still wear the same few combinations. Style apps tend to push shopping or
guess confidently from very little. Kinhin starts from your own closet and earns trust before it gives advice.

## What it does

- **Builds your closet from photos.** AI suggests the category, colour and name; you correct or confirm.
- **Picks today's fit** using the weather, the kind of day and your style.
- **Takes feedback.** "Try another", say why, and later picks adjust.
- **Adjusts in plain words**, for example "warmer" or "dressier".
- **Dresses for occasions** such as an interview, a wedding, a date night or Thanksgiving, and names what is missing.
- **Plans trips** with a packing list from your closet.
- **Works without AI.** You name the pieces yourself and on-device rules pick the outfit.

## Product decisions I care about

| Decision | Why |
|---|---|
| Rules decide what is allowed; AI only chooses among approved outfits | A clever sentence is not worth a winter coat in July |
| The first pick waits for about 15 photographed pieces (a preview is optional) | Advice from three items feels random and loses trust |
| A day with no response is not counted as a rejection | People forget to tap; counting silence would misstate accuracy |
| Stopped asking for weight and birth year | Nothing used them, so there was no reason to hold them |
| Put the "should I buy this?" verdict on hold as a priority | A wrong answer costs the user real money |
| Say plainly when there is no new outfit left | Repeating a rejected look as if it were new is worse |

## Keeping AI honest

- The AI's explanation is checked against the pieces and weather it describes. If it does not match, plain
  rule-based text is shown instead.
- Uncertain photo tags wait for the user's review and are left out of outfits.
- Photos that are explicit, unreadable or not clothing are screened when AI is on.
- AI is optional and asks for consent. A downscaled copy of a photo is sent to Google's Gemini to identify it.

## How it is built

- **App:** Expo (React Native) and TypeScript, with an iOS home screen widget and share extension.
- **Backend:** Supabase Edge Functions and Postgres with row-level security. AI keys stay on the server.
- **Quality:** more than 700 automated tests, including a set of fixed closets that check the picks still make sense,
  and continuous integration on every push.
- **Planning:** a four-phase AI product framework: Discovery, Design, Develop, Deploy.

## My role

I am the founder and product manager: the product idea, priorities, trade-offs and reviews are mine. I built it
with an AI coding assistant (Claude Code).

## What comes next

A closed beta, then a public iOS launch. The open question I want the beta to answer is whether people keep
coming back.

## More

I am happy to give a live demo or walk through the product decisions.

**Faisal Bhuiyan**
