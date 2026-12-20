# Copy rules for logbi.app

Read this before changing any words on the site. It sits next to `PRODUCT.md` and wins where they disagree.
**This repo is public, and GitHub Pages serves every file in it**, so nothing here names a medicine, and internal strategy stays in the private app repo.
Maintained by Dawid and Claude. When a rule changes, change it here with a date.

## 1. What the product is (as of 2026-12-20)

| Topic | Current decision | Notes |
|---|---|---|
| What it is | A logbook: record, remind, display, export. | Not an advisor, coach or calculator. |
| Where data lives (v1) | **On the phone only. No account.** | **Decided 2026-12-20.** **Plus (paid) ships at launch**, bought through the App Store / Google Play, so no account needed. Sync between devices comes later (method open; leaning towards iCloud / Google Drive, where we never hold the data). Don't advertise it on the site yet. Switching phones is covered by an encrypted export/import. |
| Free | Logging, reminders, exporting your own data. | Never put someone's own records behind a paywall. |
| Paid ("Plus") | Extras, e.g. the doctor summary (first one free), cost and refill log, supply counts, household profiles, longer history. | Don't print prices on the site yet. "A paid plan" / "small subscription or one-time purchase" is fine. |
| Launch | Spring 2027, iPhone and Android. | No exact date on the site. |
| Who publishes | Dawid as a private person in Poland (no company). | Don't write "we're a team", "our company", or invent an address. |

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

- ~~Accounts and E2E sync at launch?~~ Decided 2026-12-20: no. See §1. Site copy: "Your entries stay on your phone. No account needed."

- Exact free/paid split and prices.
- German version: written, paused until there's revenue.
