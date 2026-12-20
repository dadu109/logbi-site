# Copy rules for logbi.app

Read this before changing any words on the site. It sits next to `PRODUCT.md` and wins where they disagree.
**This repo is public, and GitHub Pages serves every file in it**, so nothing here names a medicine, and internal strategy stays in the private app repo.
Maintained by Dawid and Claude. When a rule changes, change it here with a date.

## 1. What the product is (as of 2026-12-20)

| Topic | Current decision | Notes |
|---|---|---|
| What it is | A logbook: record, remind, display, export. | Not an advisor, coach or calculator. |
| Who pays | People paying for their medication themselves. Plus leads with **refills and spending**. | Free still serves everyone on a schedule. |
| Where data lives | **On the phone only. No account.** Say "your **health entries** stay on your phone". | No sync at launch. Sync will never use iCloud (Apple 5.1.3(ii)). Don't mention sync. |
| Free | Logging, reminders, side effects, weight and mood, a basic supply count with a refill reminder, a doctor summary, full export. | Never put someone's own records or export behind a paywall. |
| Plus (paid, at launch) | Refill windows and renewal reminders, spend log with a yearly summary, household profiles (up to 4 on one phone), longer history. | Prices are decided but **not on the site yet**. "Monthly, yearly, or once for life" is fine. |
| Trust promises | We remind you before a trial ends; your price stays the same while you're subscribed; nothing free becomes paid; export is always free. | These are commitments. Don't add others. |
| Platforms | **iPhone first** (spring 2027), Android later. | Don't say "iPhone & Android" without "later". |
| Who publishes | Dawid as a private person in Poland (no company). | Don't write "our company" or invent an address. |

## 2. Never on the site (legal red lines)

These protect us from being classed as a medical device and from EU rules on advertising prescription medicines.

1. **No medicine names, brand names, or the drug class.** That covers headings, alt text, meta tags and this repo's docs. Say "medicine you take on a schedule", "weekly injection", "daily tablet".
2. **No dosing language that advises.** Never "how much to take", "your dose", "the right dose", "titrate", "increase", "missed-dose advice". Only "Logbi won't tell you how much to take" is allowed.
3. **No outcome or weight claims.** No "lose weight", no before/after, no falling-weight trend in mockups, no "results", "progress toward goal", "works better". Weight may appear as a **single logged value**, never as a change over time.
4. **No medical claims.** No "safe", "safer", "clinically", "doctor-approved", "diagnose", "treat", "manage your condition", "improve adherence/outcomes".
5. **No promises we can't keep at launch.** Every feature claim has to be true on day one: sync, encryption, platforms, free tier. "Coming later" is fine if labelled.
6. **No absolute privacy claims beyond the truth.** "We never sell your data" is fine. "Never shared with anyone" is not (stores, email provider and host all process some data). "Only you can read it" is only fine if it's technically true.
7. **No social proof we don't have:** no testimonials, user counts, ratings, press logos or "trusted by".
8. **Every page carries the disclaimer:** a personal diary, no medical advice, follow your prescriber.

## 3. Voice

- Calm, plain, short sentences. No hype words ("revolutionary", "effortless", "game-changer", "supercharge").
- "Logbook" / "diary" (PL "dziennik"); "entries" (PL "wpisy"/"zapisy"); "summary for your doctor".
- **Polish:** use gender-neutral forms where you can. Avoid "Dowiedz się pierwszy" (masculine) and "zalogowany/a". Prefer "Napiszemy, gdy Logbi wystartuje", "Dostaniesz wiadomość…".
- **Mockups count as copy.** Sample entries must also follow §2 (no medicine names, no weight trend).

## 4. The waitlist form

- Send only the email and the language. Never add health questions ("which medication?", "what's your goal?") without a GDPR basis and a privacy-notice update.
- Keep the consent checkbox unticked by default, linked to `privacy.html`.
- Keep `noindex` until Dawid says the page is final.

## 5. Open questions (ask Dawid, don't decide in copy)

- ~~Accounts and E2E sync at launch?~~ Decided 2026-12-20: no. See §1.
- ~~Free/paid split~~ Decided 2026-12-20: see §1 and `reviews/pr-1-claude-2-money-plan.md`.

- When to show prices on the site.
- German version: written, paused until there's revenue.

## 6. Words to avoid (from the 2026-12-20 legal check)
"never miss a dose", "improves adherence", "clinical report", "HSA-eligible" (say "a spending summary to keep with your receipts"), "save money on your medication", price comparisons.
