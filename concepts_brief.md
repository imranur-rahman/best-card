# Best Card: Wallet Card Recommender

* **Author:** Imranur Rahman
* **Date:** 2026-11-28

## Overview

Best Card is a static web app on GitHub Pages. Family and friends use it mostly on their phones. At a shop, the user types the merchant name. The app then shows the card from the user's own wallet that gives the most reward for that shop, with a one-line reason and a backup card.

The app has no server, no database, no accounts, and no paid APIs. Each user's wallet, custom cards, point values, and offers stay in their own browser. The author keeps one shared dataset in the repository: the reward terms for each card and a list that maps merchants to categories. The site changes only when the author merges a change.

The main value is privacy and fit. Free tools such as Kudos, MaxRewards, and CardPointers need users to link their bank accounts. Best Card needs no login, costs nothing, and supports custom and debit cards (for example, PayPal debit) with the user's own rules.

## Analysis

### The hard problem: category is decided per card, not per merchant

The issuer, not the merchant, decides the reward category. The issuer uses the Merchant Category Code (MCC). The merchant's bank or payment processor (the acquirer) assigns this code. Amex often acts as its own acquirer and uses its own classification. Each issuer then applies its own rules to the code. For example, one card counts Walmart as grocery, and another card excludes "superstores" such as Walmart and Target.

No reliable public database maps merchants to MCCs. Therefore the shared data must store, for each card rule, a list of included and excluded merchants. Each merchant has one default category. The app does not try to model MCCs or a general rules language.

The best evidence of the real category is the user's own statements. A later version can import a statement CSV in the browser. The issuer's category on each line then becomes a local override for that merchant and card. The same import also measures accuracy. One caveat applies: the category in a Chase or Amex export is the issuer's spending category, and it does not always equal the reward category. Check this on real files before you build on it.

When the app is not sure of the category, it ranks cards by their worst-case reward and labels the answer "Uncertain". It shows the highest possible reward as a second line. A card that wins under every possible category is right even when the category guess is wrong.

### Blockers that the reviewers found

1. **The 95% accuracy target cannot be measured yet.** The concept does not define "right", and the app keeps no record of what it showed. MaxRewards is a second opinion, not the truth. Proposed fix:
   - Keep a local log of each lookup: merchant, card shown, assumed category and rate, dataset version, and time. The log stores no amounts. The user can export it.
   - **Decided by author:** accuracy counts per purchase, not per dollar. A purchase counts as correct when the statement category matched the prediction, or when the pick earned within about 0.1 cents per dollar of the best card. (The second half of this rule is the reviewers' proposal. The author did not confirm it yet.)
   - Keep a fixed test set of about 50 real family merchants with sample wallets. Run it in CI before each release.
2. **There is no data model for reward rules.** Everything depends on it. Write a versioned JSON Schema before any code. The entities are Card, RewardRule, Merchant, Offer, and UserProfile. Custom cards use the same RewardRule format as shared cards, so the app has one code path.
3. **iOS Safari can delete the wallet.** Safari removes a site's stored data after about 7 days of Safari use without a visit. A home-screen app (PWA) does not lose data this way, but its storage is separate from the Safari tab. So the app must guide users to "Add to Home Screen" before setup. It must also call `navigator.storage.persist()`, show the date of the last backup, and offer a one-tap restore link. A backup file saved through the share sheet to the iOS Files app (On My iPhone or iCloud Drive) gives a second copy that survives the deletion of the app's own storage. A native iOS app was considered and rejected: it needs a paid Apple Developer account, App Store or TestFlight distribution to family members, and a second codebase for Android users.
4. **A quarterly GitHub Action will stop and give noise.** GitHub disables scheduled workflows after 60 days with no repository activity. Major issuer sites use bot protection that often blocks GitHub's servers. Many terms pages need JavaScript, and a full-page comparison flags timestamps and A/B tests. Also, issuers announce rotating categories 2 to 4 weeks before each quarter, so a quarterly run is late. **Decided by author:** cut the scraper Action from v1. The author uses a calendar reminder about 3 weeks before each quarter, and edits the JSON by hand. Rotating categories carry start and end dates, so the author can merge them early and they switch on by themselves.
5. **No order decides which data wins.** Use one fixed order: shared base data, then user overrides, then exclusions, then offers. Store user changes as separate small records, keyed by card id and rule id, so a dataset update never wipes them out.

The reviewers took the GitHub 60-day rule, the iOS 7-day rule, and the Nominatim policy from their own knowledge. Check them before you rely on them.

### Other major risks

- **Versioning.** Saved data, export files, and share links live a long time. Never rename or reuse an id. Put `schemaVersion` and `datasetVersion` in storage and in every export. Run ordered migrations on load and on import. Validate the dataset in CI with Zod or ajv.
- **Ranking rule.** Score = effective rate × cents per point, after exclusions. Break ties in this order: higher value, no cap, no activation needed, the user's preferred card, then alphabetical.
- **Caps and activation.** Caps such as Citi Custom Cash ($500 each billing cycle) and Chase Freedom Flex ($1,500 each quarter) run out. Rotating 5% categories pay only after the user activates them. **Decided by author:** add a manual "cap reached" toggle and an "activated this quarter" toggle on each card. The "cap reached" toggle resets when the cap period ends. The app ranks a capped or unactivated card at its base rate. This fixes most of the problem without spend tracking. An expired rotating rule falls back to the base rate.
- **Card acceptance.** Costco stores in the US take only Visa, and some shops do not take Amex or Discover. Each merchant needs an "accepted networks" field.
- **Merchant identity.** Walmart, Walmart Neighborhood Market, and Walmart.com can code differently. Give each merchant a canonical id, aliases, and a channel (in-store or online). Match names by exact alias first, then a fuzzy match (Fuse.js), then show the top 3 as choices.
- **Voice input.** Requested by author: the user can say where they are instead of typing. Two layers:
  1. **Keyboard dictation (no code).** The microphone key on the iOS and Android keyboards works in any normal text box. This is the primary path, because it works everywhere, including the installed iOS home-screen app.
  2. **Microphone button (optional).** The Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`) gives a one-tap microphone button. The app shows the button only when the browser supports the API. Chrome sends the audio to Google's servers, so the feature needs a network connection and a short privacy note. Support in iOS Safari, and in the installed iOS app in particular, is not reliable. Check it on real devices before you rely on it.

  Either way, the spoken text is noisy: "I'm at the Trader Joe's on Main Street" or "Costco gas". So the merchant matcher must remove filler words ("I'm at", "the", street names), match each word against merchant aliases, and accept spelling variants that speech produces ("trader joes", "wal mart"). Always show the top 3 matches as choices, because speech errors make a single automatic pick risky.
- **Unknown merchants.** Never show a blank screen. Show the best flat-rate card and one-tap category buttons.
- **Offers.** "Spend $50, get $10" has a minimum, a maximum, and one use. Show it as a separate badge, not as part of the score, so the user does not have to enter a purchase amount.
- **Share links.** Put the wallet data after the `#` in the URL, so browsers do not send it to GitHub. Compress it with lz-string. Above about 2,000 characters, share a file through the phone's share sheet. Anyone who has the link can see the card list, so warn the user.
- **Shared storage on github.io.** All project pages under one `username.github.io` share one browser storage area. **Decided by author:** other project pages exist under the author's `username.github.io`, so the app needs its own origin: a custom domain or subdomain, or a separate GitHub account. Also add a prefix to storage keys and never show imported text as HTML.
- **Stale data.** Give each card a "last verified" date. Flag a card when the date is older than about 100 days or when its rotating category belongs to an earlier quarter. Load the JSON network-first, and show the dataset version.
- **Setup effort.** Onboarding is "tick the cards you have". Custom cards, exclusions, and caps go behind an "Advanced" option.
- **Speed target.** Define the 5 seconds, for example "median time from app open to answer, on a mid-range phone over 4G, in at most 5 taps or keystrokes".

### Inventive contradictions and the Ideal Final Result

The Ideal Final Result: the phone answers at once from a ranking table that it built ahead of time and stores on the device. The app corrects itself from statements that the user already downloads. Family members report errors through prefilled messages, so the author only reviews and merges.

| Contradiction | Resolution |
| --- | --- |
| Accurate category per card, but no MCC data and no backend | Statement CSV import gives local overrides. Worst-case ranking when unsure. |
| Fresh data, but one unpaid maintainer | Rules carry start and end dates, so the author can merge early and they switch on by themselves. A "Wrong?" button opens a prefilled GitHub issue or text message. |
| Easy offer entry, but no login | Show a "Check your Amex/Chase Offers" reminder for merchants that often have offers. Keep a 4-field form. Defer screenshot OCR. |
| Fast at checkout, but many inputs | Build the ranking for every known merchant when the wallet or data changes. At checkout, only look it up. Show recent merchants first. |
| Local-only storage, but use on more than one device | Installed PWA, `persist()`, and a compressed share link with backup reminders. |

### Smaller points

- Citi Custom Cash pays 5% on the user's top eligible category each billing cycle. PayPal debit lets the user pick a 5% category each month. Model these with a "category selected for this period" field, and record whether each cap is per billing cycle, quarter, or year.
- One 1 CPP default undervalues transferable points and favors cash-back cards. Store the value per points currency (for example, Chase UR), not per card. Ship a default for each program, with 1 CPP as the fallback.
- Tag each card as debit or credit. Allow a rate of 0.
- Expire offers at the end of the expiry day in local time. Show a short "Expired offers" list.
- Make the app work offline with a manifest and a service worker, because many shops have poor signal.
- Useful libraries: name-suggestion-index (seed merchant list), Fuse.js, idb-keyval, vite-plugin-pwa, lz-string, Zod or ajv, chrono-node, Playwright.

### Proposed code structure

- `data/`: the shared JSON and its schemas.
- `domain/`: a pure `recommend()` function with no access to the screen or storage.
- `merchant/`: name matching.
- `storage/`: storage, import, export, and migration.
- `offers/`: offers.
- `ui/`: the phone interface.

`domain/` never imports from `ui/` or `storage/`.

## Goals vs. Non-Goals

* **In-Scope Goals:**
  - A static TypeScript PWA on GitHub Pages that works offline and installs to the home screen.
  - A wallet picker ("tick the cards you have") with custom cards behind "Advanced". Custom cards support a cap value and excluded merchants.
  - Merchant search with autocomplete over about 150 to 300 merchants, plus recent merchants.
  - Voice input: keyboard dictation in the search box, plus an optional microphone button where the Web Speech API is available. The matcher handles spoken phrases.
  - A ranked card list (rate × cents per point, after exclusions and network filters) with a reason line and a backup card.
  - A category fallback for unknown merchants.
  - Points value per points currency: a default for each program in the dataset, editable by the user, 1 CPP when no default exists.
  - A "Wrong?" button that opens a prefilled text message or email to the author.
  - A local lookup log (merchant, card, time; no amounts) to measure accuracy.
  - Manual offer entry with a short form, shown as a badge, removed after expiry.
  - Rotating categories with start and end dates.
  - Manual "cap reached" and "activated this quarter" toggles on each card.
  - Hosting on its own origin (custom domain or subdomain), not under the shared `username.github.io`.
  - Wallet export and import by compressed link, with a file fallback.
  - A shared JSON dataset, with a versioned schema, that the author keeps.
  - A way to measure accuracy (local lookup log and a CI test set).
* **Out-of-Scope Non-Goals:**
  - Accounts, login, a server, or a database.
  - Paid APIs.
  - A GPS or OpenStreetMap lookup of nearby shops.
  - Offers as part of the score (they show as a badge only).
  - An automatic scraper of issuer pages (v1 uses a calendar reminder and hand edits).
  - Spend tracking against caps (caps are display-only, plus the manual "cap reached" toggle).
  - Automatic fetch of card-linked offers.
  - A bookmarklet that reads logged-in offer pages.
  - Reverse engineering of MaxRewards or any other app.
  - Storage of card numbers or other sensitive data.
  - An MCC model or a general rules language.

## Alternatives Weighed

- **Go server on the author's site:** Rejected by author: GitHub Pages serves only static files.
- **Go compiled to WebAssembly:** Rejected by author: a larger download on phones for no gain. TypeScript runs in the browser and in GitHub Actions, so the data rules exist once.
- **Paid places API for location:** Rejected by author: no paid APIs.
- **Free OpenStreetMap GPS hint:** Rejected by author for v1: voice input and recent merchants are faster than a location prompt plus an indoor GPS fix, and the free service has usage limits.
- **GitHub issues for error reports:** Rejected by author: family members will not make GitHub accounts. A prefilled text message or email replaces it.
- **One global 1 CPP value:** Rejected by author: it undervalues transferable points and favors cash-back cards.
- **Reverse engineering of MaxRewards:** Rejected by author: terms-of-service and legal risk, and the data sits behind each user's bank login. MaxRewards stays a manual benchmark only.
- **Automatic scraping of card-linked offers:** Rejected by author: needs a login.
- **Bookmarklet on the logged-in offers page:** Deferred by author: fragile, and a possible terms-of-service issue.
- **Spend tracking for caps:** Rejected by author: too much input. Caps stay display-only, with a manual "cap reached" toggle.
- **Quarterly GitHub Action that scrapes issuer pages:** Rejected by author for v1: GitHub disables scheduled workflows after 60 days with no repository activity, issuer bot protection often blocks GitHub's servers, and a quarterly run is late for rotating categories. A monthly Playwright run stays an option if hand edits become painful.
- **Accuracy per dollar:** Rejected by author: accuracy counts per purchase.
- **Web Speech API as the only voice path:** Rejected in brainstorm: iOS support is not reliable, and Chrome needs a network connection. Keyboard dictation works on every phone with no code, so it is the primary path, and the API button is an extra.
- **Paid or on-device speech engine (for example, Whisper in the browser):** Rejected: no paid APIs, and an in-browser model is a download of tens of MB or more for each phone.
- **A database of the 20 most-used cards:** Changed by author to a manual list that the author keeps, with custom cards for the rest.
- **Accounts and synced wallets:** Rejected by author: browser storage on one device, with export and import, is enough.
- **Free tools (Kudos, MaxRewards, CardPointers) as a replacement:** Rejected in review: they need account linking. Kept as a benchmark.
- **One cheat sheet for each person:** Kept in review as the baseline that the app must beat.
- **Screenshot OCR for offers:** Deferred in review: the library adds several MB and makes mistakes.

## Key Decisions & Staging for Next Steps

**Decided:**

- Stack: TypeScript static PWA on GitHub Pages. No backend, no paid APIs.
- Users: family and friends, from their phones. Each user's data stays in their browser.
- The author alone keeps the shared card and merchant data.
- Custom cards support caps (display-only) and excluded merchants.
- Card rules support issuer-specific exclusions.
- Points value is editable, default 1 CPP.
- Offers are entered by hand.
- MaxRewards is used only as a manual end-of-period check.
- Accuracy counts per purchase.
- No scraper Action in v1. A calendar reminder before each quarter, and hand edits of the JSON.
- Manual "cap reached" and "activated this quarter" toggles on each card.
- The app needs its own origin (custom domain or subdomain), because other project pages share the author's `username.github.io`.
- Voice input: keyboard dictation first, with an optional Web Speech API microphone button where the browser supports it.

- **Accuracy test:** a purchase counts as correct when the pick earned within 0.1 cents per dollar of the best card in the wallet. A category miss is recorded as a data-fix signal, not as the test.
- **Lookup log:** the app keeps a local log of merchant, card, and time, with no amounts. The user can export or clear it.
- **Uncertain category:** the app shows the safe worst-case pick first, labeled "Uncertain", and the highest possible reward as the second line.
- **v1 card list:** v1 covers only the cards that family and friends hold. Custom cards cover the rest.
- **Offers:** a badge only, never part of the score.
- **GPS hint:** cut from v1. Voice input and recent merchants replace it.
- **Import of a shared wallet:** the app asks each time, with "Replace" as the default and "Merge" as the other choice.
- **Error reports:** a "Wrong?" button opens a prefilled text message or email to the author. The author copies the fix into the JSON.
- **Point values:** the dataset ships a default value for each points program. The user can change each value. Any program with no value uses 1 CPP.
- **Setup:** setup works fully on the phone. A desktop also works, and a share link moves the wallet to the phone.
- **Speed target:** median time from a tap on the installed app icon to the answer on screen, on a mid-range phone over 4G, warm load, in at most 5 taps or keystrokes, is 5 seconds or less.

- **v1 dataset (10 cards), given by author:**
  1. Chase Freedom Unlimited
  2. Chase Freedom Flex (rotating quarterly 5%, needs activation)
  3. Chase Amazon Visa (check the current product name, for example Prime Visa, and whether Prime membership changes the rate)
  4. Chase Sapphire Preferred (Chase Ultimate Rewards points)
  5. Amex Blue Cash Everyday (US supermarket rate excludes superstores such as Walmart and Target: a real test case for exclusions)
  6. Capital One SavorOne (check the current name; Capital One renamed some Savor products)
  7. Discover it Cash Back (rotating quarterly 5%, needs activation)
  8. Wells Fargo Active Cash (flat rate: the usual fallback card)
  9. Citi Custom Cash (5% on the top eligible category each billing cycle)
  10. PayPal Debit (debit card; 5% on a category that the user picks each month)

  Check each card's current terms on the issuer's site when you enter the data. The notes above come from memory, not from a live check.

**Input still needed before `/egm-draft`:**

1. A check, on real devices, of Web Speech API support in iOS Safari and in the installed iOS app.
2. A check of the platform facts that the reviewers did not fetch live: the GitHub 60-day rule (now less important, because the scraper is cut), the iOS 7-day storage rule, and what each issuer's CSV export contains.
