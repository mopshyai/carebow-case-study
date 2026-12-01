# CareBow

> AI-assisted in-home care coordination for families and home-care teams

**Built by [Manvendra Kumar](https://manvendrakumar.com) · Founder & Product Lead**

## The problem

When a family needs help at home, the care team may have to piece together details from calls, forms, and messages before it can make a plan. CareBow is designed to make that handoff clearer: capture the family's needs once, give the care team a structured summary, and show the family what happens next.

## The workflow

1. **Structured intake:** A family shares its needs, preferences, and availability.
2. **AI-assisted summary:** The system drafts a summary and flags missing information for the care team.
3. **Human review:** A coordinator checks the summary, resolves uncertainty, and confirms the next action. AI output is a draft, not a clinical decision or a confirmed placement.
4. **Family follow-through:** The team communicates the confirmed next action, such as a callback or a scheduling step.

## Architecture

The [mobile app](https://github.com/mopshyai/carebowapp) uses React Native and TypeScript. The [backend](https://github.com/mopshyai/carebow-main) separates the mobile client from the Next.js API and its Prisma/PostgreSQL data layer.

## Product decisions

- **Define the outcome before building the screens.** The initial PR/FAQ framed success as a family knowing its next confirmed care action.
- **Make human review part of the workflow.** The coordinator stays responsible for the decision and the handoff. The AI helps organize intake, not approve care.
- **Measure the handoff.** The proposed pilot would measure the share of referrals complete on first review and the elapsed time from intake to a confirmed next action.

## Status

CareBow is pre-launch and pre-revenue. I’ve reported **1,000+ waitlist sign-ups** and **40+ partnership leads**. These are early signals, not paying customers, signed partnerships, or pilot outcomes. The pilot measures above are proposed, not results.

[Portfolio](https://manvendrakumar.com) · [CareBow](https://www.carebow.com)
