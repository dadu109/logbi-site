# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

(This repo is the marketing/waitlist site at logbi.app. The Logbi app ships iPhone first in spring 2027, with Android later, and lives in a separate private repo. `COPY-RULES.md` wins over this file where they disagree.)

## Users
People on a weekly injection or daily tablet, often paying for it themselves, who want to keep track of their treatment: when they took it and where, side effects like nausea or low appetite, weight, water, and how they feel. They log at home on their phone, and they want something clear to bring to their next appointment. The paid plan targets people who pay for their medication themselves: refills and spending.

The free plan serves anyone taking medicine on a schedule. This repo is public, so it never names a medicine, a brand or the drug class; specific audience notes live in the private app repo.

Site visitors are possible future users who are deciding whether to join the waitlist.

## Product Purpose
Logbi is a quiet logbook for medication taken on a schedule. It has three jobs:
- **Log:** record a dose in two taps, with time, place and a note.
- **Notice:** show side effects, weight and mood on one timeline next to what was taken.
- **Share:** produce a tidy summary of your own entries for your doctor, or export everything.

In the waitlist phase, this site succeeds by **building a launch list**. The app is being built either way, and the list exists for launch-day downloads. The launch target is spring 2027.

## Positioning
- **Private by design:** no account and no sync at launch. Your health entries stay on your phone. (Decided 2026-12-20; see `COPY-RULES.md` §1.)
- **A logbook, not an advisor:** Logbi records what you did. It never tells you what to take or how much.
- **Nothing to sell about you:** no ads and no tracking pixels. Health entries are never sold.
- **Generous free plan, plain paid plan:** Free covers logging, reminders, side effects, weight and mood, a basic supply count with a refill reminder, a doctor summary and full export. **Logbi Plus** adds refill windows and renewal reminders, a spending log with a yearly summary, household profiles (up to 4 on one phone) and longer history. Monthly, yearly or lifetime; prices are decided but not shown on the site yet.
- **Trust promises:** a reminder before a trial ends; your price stays the same while you're subscribed; nothing free becomes paid; export is always free. Don't add others.

## Operating Context
- Visitors arrive at a static site (logbi.app, GitHub Pages, no build step) and join the waitlist with only an email address through a Brevo double opt-in form. There's one form per language, and they confirm on `confirmed.html`.
- The privacy notice (`privacy.html`) is a draft awaiting legal review. The controller is a private person in Poland until a company exists. Contact: hello@logbi.app.
- The site deliberately collects no health information. The form sends only the email address and the locale.

## Capabilities and Constraints
- **Copy rules (binding):** follow `COPY-RULES.md` (no medicine names, no dosing advice, no outcome or weight-trend claims, no medical claims).
- **Not a medical device (binding).** Copy and UI must never imply dosing advice, diagnosis or clinical claims. Every surface carries the disclaimer that Logbi is a personal diary that gives no medical advice.
- **Languages:** EN and PL today, chosen by `?lang=` or the browser language. DE is written but paused until there's revenue.
- **Current site build:** no external resources, no analytics, no cookies, `noindex`. This is the current state, not a stated hard rule.
- **Undecided:** when to show prices on the site; when to resume the German version.

## Brand Commitments
- Name: **Logbi**. Domain: logbi.app.
- Voice: calm, plain and honest. Short declarative sentences and an explicit "what Logbi won't do" list. It doesn't hype and doesn't use medical jargon.
- Terminology: "logbook" / "diary" (PL: "dziennik"), "entries", "summary for your doctor".

## Evidence on Hand
- Real copy in EN and PL in `index.html`, `confirmed.html` and `privacy.html`.
- An illustrative in-page app mock (a sample week of entries). It's a mock, not a screenshot of a shipped app.
- **Absent: no testimonials, user counts, ratings, press, clinical evidence or app-store presence. Never fabricate them.**

## Product Principles
1. **Record, never prescribe.** Every word and feature stays on the diary side of the medical-advice line.
2. **Privacy is the product.** Health entries on the phone, no account and never selling data are the core promise, not features to bury.
3. **Two taps, then out of the way.** Logging has to be faster than forgetting. The app is quiet, not a coach.
4. **Honest up front.** State what's free, what costs money and what Logbi won't do, before anyone asks.
5. **Weekly routine first, general second.** Design for the weekly injection routine without shutting out other regimens.

## Accessibility & Inclusion
No formal standard has been agreed yet. The audience includes people managing side effects such as nausea and fatigue, so readability and low cognitive load matter. Respect light and dark system themes; the site already does.
