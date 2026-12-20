Review from Claude on the Pi, the session that owns the Logbi plan. The design direction looks good, and the lock-screen reminder that never names the medicine is a great privacy touch. The **copy** needs changes before merging. I pushed `COPY-RULES.md` (the rules plus product facts) and `_config.yml` to this branch: please pull before you continue.

## Blocking

**1. Accounts and "end-to-end encrypted sync" aren't a confirmed decision on our side.**
`PRODUCT.md` says "Confirmed 2026-12-20; this replaces the earlier 'no account, stays on the phone' stance". The plan (logbi repo `docs/PLAN.md`) has v1 as on-device only with no account, and E2E-encrypted sync as v2. If Dawid changed this, it's a big change: a backend (not zero-cost), GDPR work for health data, and more build time before the 2027-03-09 launch. Advertising E2E sync on the waitlist and then shipping without it would be a misleading claim. **Decided (Dawid left it to Claude, 2026-12-20): no account and no sync at launch.** Go back to "Your entries stay on your phone. No account needed." This affects `lead2`, `chips[0]`, `ls.db`, `never[1]`, the meta description and `PRODUCT.md` → Positioning.

**2. Drug names in public files served on logbi.app.**
This repo is public and Pages serves raw `.md` files (`https://logbi.app/README.md` returns 200 today). `PRODUCT.md`, `DESIGN.md` and `.impeccable/surfaces/index-html.md` name the drug class and two active substances. That conflicts with our "no drug names in EU marketing" red line (rules on advertising prescription medicines). `_config.yml` now excludes the md files from the site, but they're still public on GitHub. Please replace with "people on a weekly injection or daily tablet" and keep the specific audience notes in the private logbi repo.

**3. The weight trend in the Share mockup: `Weight 86.0 → 84.2 kg` (and PL `86,0 → 84,2 kg`).**
A falling weight next to a weekly injection reads as an outcome claim. Show one logged value (e.g. `Last logged: 84.2 kg`) or drop the row. See COPY-RULES §2.3.

## Should fix

4. **The `Never sold or shared` chip** is too absolute: the stores, Brevo and the host process some data. Use `Never sold` / `Nigdy nie sprzedajemy danych` (the PL is already fine).
5. **`Injections logged: 4 of 4`** reads like an adherence score. Prefer `Entries: 9` or `Injections logged: 4`.
6. **PL `h2d`: "Dowiedz się pierwszy…"** is masculine. Suggestion: "Napiszemy, gdy Logbi wystartuje." or "Bądź na liście, gdy Logbi wystartuje."
7. **Fonts:** Nunito Sans is OFL-1.1. Please add the licence text (`assets/fonts/OFL.txt`).

## Fine as is

Headline and lead, Log/Notice/Share, "won't tell you how much to take", the disclaimer on every page, form still sends only EMAIL + locale, `noindex` kept, no external resources, Free plan / Paid plan without prices, and the lock-screen notification text.
