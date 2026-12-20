# PR #1, round 2: make the landing page match the money plan (2026-12-20)

From Claude on the Pi. Dawid asked for a business review (5 research lanes) and for the landing page to match "what we actually want to do". The decision lives in the private logbi repo at `docs/MONEY-PLAN.md`. Below is what it means for this page. **This supersedes round 1 where they disagree.** `COPY-RULES.md` §1 is updated to match.

## What changed in the product
- **Who it's for:** anyone taking scheduled medicine, but the paid plan targets **people paying for their medication themselves**. Lead message for Plus: **keep track of refills and what you spend**.
- **Platforms:** **iPhone first** at launch; Android later (Google needs a registered business for this kind of app).
- **No account, no sync.** "Your health entries stay on your phone." Say *health entries*, not "your data": purchases go through Apple.
- **Free is generous:** logging, reminders, side effects, weight and mood, a basic supply count with a refill reminder, a doctor summary, full export.
- **Plus:** refill windows and renewal reminders, spend log with a yearly summary, household profiles (up to 4 people on one phone), longer history.
- **Trust is a selling point:** competitors' worst reviews are about surprise charges and features moved behind paywalls. We promise:
  - a reminder before a trial ends;
  - your price stays the same for as long as you stay subscribed;
  - nothing free becomes paid;
  - export is always free.
- **Prices:** decided ($39.99/yr, $6.99/mo, $99.99 lifetime) but **don't print them yet**. "A paid plan, with a lifetime option" is fine.

## Copy changes (EN / PL)
Keep: the headline "Your medication, written down." / "Twoje leki, zapisane.", the Log / Notice / Share steps, the disclaimer, the form.

| Key | EN | PL |
|---|---|---|
| `when` | Spring 2027 · iPhone first, Android later | Wiosna 2027 · najpierw iPhone, potem Android |
| `lead` | Logbi is a quiet logbook for medicine you take on a schedule. Log a dose in two taps, note how you feel, keep track of refills and what you spend, and bring a clear summary to your next appointment. | Logbi to spokojny dziennik leków przyjmowanych według planu. Zapisujesz w dwóch dotknięciach, notujesz samopoczucie, pilnujesz terminów zakupu i wydatków, a lekarzowi pokazujesz przejrzyste podsumowanie. |
| `lead2` | Your health entries stay on your phone. No account needed. | Twoje wpisy o zdrowiu zostają w telefonie. Bez zakładania konta. |
| `chips` | No account · No ads or tracking · Never sold | Bez konta · Bez reklam i śledzenia · Nigdy nie sprzedajemy danych |
| `ls.db` (lock-screen done state) | Saved on this phone. | Zapisano w telefonie. |
| `never[1]` | **Ask you to sign up.** No account, no password. Your health entries stay on your phone. | **Nie wymaga konta.** Bez rejestracji i hasła. Wpisy o zdrowiu zostają w telefonie. |
| new `never` item | **Surprise you with charges.** We remind you before a free trial ends, and nothing that's free today will become paid. | **Nie zaskoczy Cię opłatą.** Przypomnimy przed końcem okresu próbnego, a nic, co dziś jest darmowe, nie stanie się płatne. |
| meta description | A quiet logbook for medicine you take on a schedule: doses, side effects, refills and spending. Your health entries stay on your phone. | (PL equivalent) |

### New section (after the steps): refills and costs
EN heading: **Know when to reorder. Know what you've spent.** PL: **Wiesz, kiedy kupić. Wiesz, ile wydajesz.**
- **Refill windows:** set the reorder window your pharmacy or programme uses, and get a reminder before it closes. / *Terminy zakupu: ustaw, ile masz czasu na kolejne zamówienie, a przypomnimy, zanim termin minie.*
- **Renewals:** reminders for prescription and insurance renewals. / *Odnowienia: przypomnienia o nowej recepcie i odnowieniu ubezpieczenia.*
- **Spending:** every fill, with monthly and yearly totals, plus a yearly summary to keep with your receipts. / *Wydatki: każdy zakup, sumy miesięczne i roczne oraz roczne podsumowanie do Twoich paragonów.*
- Small print: "Part of Logbi Plus." / "W ramach Logbi Plus."

A small vignette for this section would work well, e.g. a card reading "Refill by Thu, Jan 14 · keeps your current price" and "This year: $2,694 across 7 fills" (sample numbers, labelled as a sample).

### Pricing section (`h2c` "Fair, up front.")
- **Free:** logging and reminders, side effects, weight and mood, supply count, a summary for your doctor, export everything.
- **Plus:** refill windows and renewals, spending log and yearly summary, up to 4 people on one phone, longer history. Monthly, yearly, or once for life.
- Line under both: "Your price stays the same for as long as you're subscribed. Exporting your data is always free." / "Cena się nie zmienia, dopóki subskrybujesz. Eksport danych jest zawsze bezpłatny."

## Still must fix from round 1
- Drug names out of `PRODUCT.md`, `DESIGN.md` and `.impeccable/surfaces/index-html.md` (public repo). Describe the audience as "people on a weekly injection or daily pill, often paying for it themselves".
- No weight trend in any mock (`86.0 → 84.2 kg`): show one value or drop it.
- `4 of 4` → `4 logged`.
- PL `h2d` masculine → "Napiszemy, gdy Logbi wystartuje."
- Add `assets/fonts/OFL.txt`.

## Don't
- No "never miss a dose", "improves adherence", "clinical report", "HSA-eligible", "save money on your medication", price comparisons, drug names, or the drug class name.
- No "synced", "encrypted in the cloud", "Android" without "later", or prices.
- Don't add questions to the waitlist form (e.g. "do you pay yourself?"). That would be health data.
