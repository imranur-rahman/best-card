# Best Card: Wallet Card Recommender

*   **Author:** Imranur Rahman
*   **Status:** Proposed
*   **Date:** 2026-11-28

--------------------------------------------------------------------------------

## Overview

Best Card is a web app that tells a person which card in their wallet earns the most reward at a given shop. The user opens the app on their phone at the till, types or says the shop name, and sees one recommended card, a one-line reason, and a backup card.

The users are the author's family and friends. The app is a static PWA (a web app that a phone can install to its home screen). GitHub Pages hosts it at `https://imranur-rahman.github.io/best-card/`. The app has no server, no accounts, and no paid services. Each user's wallet and settings stay on their own device. The author keeps one shared dataset of card reward rules and merchant categories in the repository, and edits it by hand before each quarter.

## The Problem

A person with several reward cards must remember, at the till, which card pays the most at this shop. Today the author does this from memory. Memory fails in three common ways:

1.  **Category rules differ by card.** The issuer decides the reward category from the Merchant Category Code (MCC) that the shop's payment processor assigns. Each issuer applies its own rules to that code. For example, Amex Blue Cash Everyday pays its supermarket rate only at US supermarkets and excludes superstores such as Walmart and Target, while PayPal Debit can count Walmart as grocery. So "which card is best for groceries" has no single answer: it depends on the shop and the card together.
2.  **Rates change over time.** Chase Freedom Flex and Discover it pay 5% on categories that change each quarter, and only after the user activates them. Citi Custom Cash pays 5% on whichever eligible category was the top spend category in the billing cycle. PayPal Debit pays 5% on a category that the user picks each month. Caps (for example, $500 each billing cycle on Citi Custom Cash) end the bonus rate part way through a period.
3.  **Offers are temporary.** Card-linked offers, such as Amex Offers and Chase Offers, give extra value at one merchant for a short time. Nobody remembers them all.

Existing free tools (Kudos, MaxRewards, CardPointers) solve part of this problem, but they ask the user to link bank accounts. Many family members do not want to give a third party their bank login. These tools also do not support the user's own rules, for example "use PayPal Debit for all groceries, including Walmart".

**Proposed solution:** a small, private web app. It holds the reward rules for the cards that the family really owns, applies each card's exclusions to the shop, and ranks the user's own cards. The user's choices (for example, "cap reached on Citi Custom Cash this cycle") change the ranking. Nothing leaves the user's device except an optional share link or backup file that the user makes on purpose.

## Goals

*   **G1. Correct pick.** At least 95% of looked-up purchases get a correct pick. A pick is correct when it earned within 0.1 cents per dollar of the best card in that wallet. The author measures this per purchase, at the end of a period, against statements and a manual MaxRewards comparison.
*   **G2. Fast answer.** The median time from a tap on the installed app icon to the answer on screen is 5 seconds or less. Conditions: a mid-range phone on 4G, warm load (the app was opened before), at most 5 taps or keystrokes.
*   **G3. Works at the till with poor signal.** After the first visit, the app gives an answer with no network connection.
*   **G4. Easy setup for non-technical users.** A new user sets up a wallet on their phone by ticking the cards they own, in under 2 minutes, with no account.
*   **G5. Voice input.** A user can say the shop name. Keyboard dictation works on every supported phone. An in-app microphone button appears where the browser supports the Web Speech API.
*   **G6. Private by default.** No card numbers are stored. The app sends no wallet data to any server. Share links keep the data after the `#` in the URL, so the browser does not send it to the host.
*   **G7. Data survives.** On iOS, a user who installs the app to the home screen and makes a backup file does not lose their wallet when Safari clears site data.
*   **G8. Low upkeep.** The author keeps the shared dataset current in under 1 hour each quarter, with one calendar reminder and hand edits. A CI check rejects a dataset that does not match the schema.
*   **G9. v1 coverage.** The shared dataset covers these 10 cards: Chase Freedom Unlimited, Chase Freedom Flex, Chase Amazon Visa, Chase Sapphire Preferred, Amex Blue Cash Everyday, Capital One SavorOne, Discover it Cash Back, Wells Fargo Active Cash, Citi Custom Cash, and PayPal Debit. It also covers about 150 to 300 merchants where the family shops. Users add any other card as a custom card.

## Non-Goals

*   **No accounts, login, server, or database.** GitHub Pages serves static files only.
*   **No paid APIs or paid services.** This includes paid places APIs, paid speech engines, and a paid Apple Developer account.
*   **No native iOS or Android app.** A native app needs a paid developer account, store distribution to family, and a second codebase.
*   **No spend tracking.** The app does not count spend against caps. Caps are display text, plus a manual "cap reached" toggle.
*   **No automatic fetch of card-linked offers.** They need a login. Users enter offers by hand. Offers show as a badge and do not change the score.
*   **No scraper of issuer sites in v1.** The author edits the dataset by hand.
*   **No bookmarklet** that reads a logged-in offers page.
*   **No GPS or map lookup** of nearby shops in v1.
*   **No reverse engineering** of MaxRewards or any other app.
*   **No MCC database or general rules language.** Each merchant has one default category. Each card rule has include and exclude lists of merchants.
*   **No statement import in v1.** It is a planned later step (see Future Improvements, to be added).
*   **No financial advice.** The app compares reward rates only. It does not advise on which cards to open or how to manage credit.

## Open Questions

*   **Q1. Web Speech API on iOS.** Does the in-app microphone button work in iOS Safari and in the installed iOS app? Check on a real iPhone. If it does not, the app hides the button on iOS and relies on keyboard dictation.
*   **Q2. Platform facts not checked live.** Check that iOS clears site data after about 7 days without a visit, and that the installed home-screen app is exempt.
*   **Q3. Current card terms.** Check each of the 10 cards on the issuer's site when the dataset is written: product names (Chase Amazon Visa, Capital One SavorOne), rates, caps, and exclusions.

## Critical User Journeys (CUJs)

### CUJ 1: Set up a wallet

*   **Given**: A family member opens the app link in a phone browser for the first time. They have no account and no saved data.
*   **When**: The app asks them to add it to the home screen. They do so, open the installed app, and tick the cards they own from the list of 10 cards.
*   **Then**: The app saves the wallet on the device, asks the browser to keep the storage (`navigator.storage.persist()`), and offers to save a backup file. The whole flow takes under 2 minutes.

### CUJ 2: Find the best card at a shop

*   **Given**: The user has a wallet saved and is at the till at Walmart. The phone may have poor signal.
*   **When**: The user opens the app and types "walm", or dictates "I'm at Walmart".
*   **Then**: The app shows the top 3 merchant matches. The user taps "Walmart". The app shows the best card (for example, PayPal Debit at 5%), a reason line ("5% on groceries this month. Amex Blue Cash Everyday excludes superstores."), and a backup card. If an offer exists for Walmart on one of the user's cards, the app shows a badge. The app records merchant, card, and time in the local lookup log.

### CUJ 3: Shop with an uncertain category

*   **Given**: The user is at a shop that is not in the merchant list, or whose category is not certain.
*   **When**: The user searches for it and finds no confident match.
*   **Then**: The app does not show a blank screen. It shows the safe worst-case pick, labeled "Uncertain", the highest possible reward as a second line, and one-tap category buttons (grocery, gas, dining, and others). A tap on a category changes the ranking.

### CUJ 4: Mark a cap as reached or a bonus as activated

*   **Given**: The user spent $500 this billing cycle on gas with Citi Custom Cash, and did not yet activate this quarter's Chase Freedom Flex bonus.
*   **When**: The user turns on "cap reached" for Citi Custom Cash. The user leaves "activated this quarter" off for Freedom Flex.
*   **Then**: The app ranks both cards at their base rate. The "cap reached" toggle resets by itself when the cap period ends. The "activated" toggle resets when the quarter ends.

### CUJ 5: Add a card-linked offer

*   **Given**: The user sees "Spend $50, get $10 back at Home Depot, expires Dec 15" in the Amex app.
*   **When**: The user opens the offer form in Best Card and fills in four fields: merchant (with autocomplete), value, minimum spend, and end date.
*   **Then**: The app saves the offer. Lookups for Home Depot show it as a badge on the Amex card. The app removes it after the end of Dec 15, local time, and lists it under "Expired offers".

### CUJ 6: Add a custom card

*   **Given**: A user owns a card that is not in the shared list.
*   **When**: The user opens "Advanced" and adds a custom card with its reward rules, an optional cap amount and period, and excluded merchants.
*   **Then**: The app stores the card on the device and ranks it with the same rules as the shared cards.

### CUJ 7: Move a wallet to a new device

*   **Given**: The user set up a wallet on a laptop, or is moving to a new phone.
*   **When**: The user taps "Share wallet". The app makes a compressed link, or a backup file if the data is too large for a link. The user opens it on the other device.
*   **Then**: The new device asks "Replace" (the default) or "Merge", then loads the wallet. The app warns that anyone with the link can see the card list.

### CUJ 8: Report a wrong answer

*   **Given**: The app recommended a card, and the statement later showed a lower reward than another card would have paid.
*   **When**: The user taps "Wrong?" on the result.
*   **Then**: The app opens a prefilled text message or email to the author with the merchant, the card shown, the expected category, and the dataset version. The author checks it and fixes the JSON.

### CUJ 9: Quarterly data update (author)

*   **Given**: A calendar reminder fires about 3 weeks before a new quarter.
*   **When**: The author reads the issuers' announcements, edits the shared JSON (new rotating categories with start and end dates, changed rates, "last verified" dates), and opens a pull request.
*   **Then**: CI checks the JSON against the schema and runs the fixed test set of merchants and sample wallets. After the author merges, GitHub Pages publishes the new dataset. Phones load it the next time they have a connection. Each new rotating rule starts on its start date.

## Technical Plan (Architecture)

### Stack

| Part | Choice | Reason |
| --- | --- | --- |
| Language | TypeScript (strict mode) | One language for the app, the dataset schema, and the CI checks. |
| UI | Svelte 5 | Chosen by author. A compiler with almost no runtime, so the phone download stays small. |
| Build | Vite | The standard Svelte build tool. |
| Offline and install | `vite-plugin-pwa` (Workbox) | Makes the web app manifest and the service worker. |
| On-device store | IndexedDB through Dexie | Chosen by author. Dexie gives tables, indexes, and versioned schema upgrades. |
| Schema and validation | Zod | One schema checks the dataset in CI, and checks imported wallets at run time. |
| Merchant search | Fuse.js | Fuzzy text match over merchant names and aliases. |
| Share links | lz-string | Compresses the wallet into a short URL fragment. |
| Tests | Vitest (unit), Playwright (phone-size end-to-end) | Standard tools for Vite projects. |
| Hosting | GitHub Pages at `imranur-rahman.github.io/best-card/` | No server and no DNS work. The author accepted the risk of the shared origin (see Non-Functional Requirements). |

### Components and data flow

```text
                 Author (hand edits, quarterly reminder)
                               |
                               v  pull request
   +---------------------------------------------------------------+
   | GitHub repo                                                   |
   |   data/cards.json  data/merchants.json  data/points.json      |
   |   CI: schema check (Zod) + golden test set + build            |
   +---------------------------------------------------------------+
                               |  merge -> GitHub Actions deploy
                               v
   +---------------------------------------------------------------+
   | GitHub Pages /best-card/: app shell + dataset JSON files      |
   +---------------------------------------------------------------+
                               |  HTTPS (dataset: network first,
                               v         cached copy when offline)
   +================== User's phone (installed PWA) ===============+
   |                                                               |
   |  ui/ (Svelte screens)                                         |
   |    search box (typed, keyboard dictation, optional mic) ---+  |
   |                                                            |  |
   |  merchant/  normalize -> alias match -> Fuse.js -> top 3   |  |
   |                    | Merchant or "uncertain"               |  |
   |                    v                                       |  |
   |  domain/recommend()  (pure function, no I/O)               |  |
   |     inputs: Merchant, dataset, UserProfile, date           |  |
   |     output: ranked cards + reason lines + offer badges     |  |
   |                    ^                                       |  |
   |  storage/  Dexie (IndexedDB): wallet, custom cards,        |  |
   |            overrides, toggles, offers, point values, log   |  |
   |            backup file / share link / migrations           |  |
   |  offers/   offer form, expiry                              |  |
   +===============================================================+
```

The main rule of the structure: `domain/` never imports from `ui/`, `storage/`, or the browser. It takes plain data and returns plain data. This makes the ranking rules easy to test, and the golden test set in CI runs against `domain/` directly.

### Shared dataset (repository)

The author keeps three JSON files in `data/`. Each file has `schemaVersion`, `datasetVersion` (a date string, for example `2026-12-10`), and `minAppVersion`. Ids are lower-case slugs. An id is never renamed or reused. A retired id gets `deprecatedBy` with the new id.

Schema (pseudocode; the real schema is Zod):

```text
Card {
  id: string                        // "chase-freedom-flex"
  name: string
  issuer: string
  network: "visa" | "mastercard" | "amex" | "discover"
  kind: "credit" | "debit"
  currency: string                  // "cash" | "chase-ur" | "amex-mr" | ...
  baseRate: number                  // percent, e.g. 1 or 1.5; 0 allowed
  rules: RewardRule[]
  lastVerified: date
  notes?: string
}

RewardRule {
  id: string                        // unique within the card
  rate: number                      // percent of spend, in the card's currency
  appliesTo:                        // exactly one of:
      { categories: CategoryId[] }
    | { merchants: MerchantId[] }
    | { userSelected: CategoryId[] } // user picks one per period (PayPal Debit)
    | { topOf: CategoryId[] }        // top spend category per cycle (Citi Custom Cash)
  excludeMerchants?: MerchantId[]   // e.g. Amex BCE grocery excludes walmart, target
  includeMerchants?: MerchantId[]   // merchants that count even with another default category
  channel?: "in-store" | "online"
  validFrom?: date                  // rotating categories
  validTo?: date
  requiresActivation?: boolean      // Freedom Flex, Discover it
  cap?: { amount: number, period: "billing-cycle" | "month" | "quarter" | "year", text: string }
}

Merchant {
  id: string                        // "walmart"
  name: string
  aliases: string[]                 // "wal mart", "walmart supercenter"
  category: CategoryId              // default category
  channel?: "in-store" | "online"
  acceptedNetworks?: Network[]      // omitted = all networks; costco = ["visa"]
  hasFrequentOffers?: boolean       // show "check your offers" reminder
}

PointsProgram { id, name, defaultCentsPerPoint }   // cash = 1.0 fixed
CategoryId: fixed list, e.g. grocery, superstore, gas, dining, travel,
            drugstore, streaming, entertainment, online-shopping, other
```

Rules for `topOf` cards: the app cannot know the top spend category, because it does not track spend. So the user sets, in the card's settings, which category they use the card for (for example, "gas"). The app treats that as the card's bonus category.

### On-device data (Dexie)

Dexie database `best-card`, with a versioned schema:

| Table | Content |
| --- | --- |
| `profile` | One row: `schemaVersion`, wallet card ids, preferred card id, last backup date, last dataset version seen, `userRevision` (a counter that each user-data write increases; the ranking table uses it). |
| `customCards` | Cards that the user defined, in the same `Card` format as the shared dataset. |
| `overrides` | Small patches keyed by card id and rule id (for example, a changed rate or an extra excluded merchant). They never copy the shared record. |
| `selections` | The user's chosen category for `userSelected` and `topOf` rules, with the period it applies to. |
| `toggles` | "Cap reached" and "activated" flags, each stored with the period id that it applies to (for example `2026-Q4`, or a billing cycle). |
| `pointValues` | The user's cents-per-point values, by points program. |
| `offers` | Card id, merchant id, type (percent or flat), amount, minimum spend, maximum reward, end date. |
| `merchantAliases` | The user's own aliases and category overrides for merchants. |
| `log` | Lookup log: time, merchant id or typed text, card shown, assumed category, rate, dataset version. Kept for 365 days, then trimmed. |

A toggle counts only when its period id equals the current period. So a toggle "resets" by itself when the period ends, with no timer. For billing-cycle caps, the user can set the card's statement closing day. Without it, the app uses calendar months.

On first launch the app calls `navigator.storage.persist()`. The app shows the last backup date in settings, and reminds the user to back up after each wallet change.

### Recommendation rules (`domain/recommend`)

Input: one `Merchant` (or a category that the user tapped, or "unknown"), the merged dataset, the user profile, and today's date. Steps:

1.  **Merge data in a fixed order:** shared cards, then custom cards, then user overrides. Then apply exclusions. Offers come last and only add badges.
2.  **Filter by network.** Remove wallet cards whose network the merchant does not accept.
3.  **Find each card's rate.** For each card, look at every rule that is active today (`validFrom` ≤ today ≤ `validTo`). A rule matches when:
    *   the merchant is in `merchants` or `includeMerchants`, or the merchant's category is in `categories`, and
    *   the merchant is not in `excludeMerchants`, and the channel matches (if set), and
    *   for `userSelected` and `topOf`, the user's selection for the current period matches the category, and
    *   if `requiresActivation`, the "activated" toggle is on for the current period, and
    *   the "cap reached" toggle is not on for the current period.

    The card's rate is the highest matching rule's rate, or `baseRate` when no rule matches.
4.  **Convert to value.** Value in cents per dollar = rate × cents per point for the card's currency (user value, or the program default, or 1.0).
5.  **Unknown category.** When the category is unknown, compute each card's worst-case value (minimum over all categories) and best-case value (maximum). Rank by worst case. Label the result "Uncertain", and show the best case as a second line.
6.  **Rank and break ties** in this order: higher value, then no cap, then no activation needed, then the user's preferred card, then name in alphabetical order.
7.  **Explain.** Return a reason line for the top card and the backup card, built from the matched rule. For example: "5% on gas (your Custom Cash category). Cap $500 per cycle, not tracked." When a better card lost because of an exclusion, add it: "Amex Blue Cash Everyday excludes superstores."
8.  **Offers.** Add a badge for each active offer that matches the merchant and a wallet card. Offers do not change the order.

### Ranking table (`domain/rankingTable`)

Decided by author: the app builds a ranking table ahead of time, and a lookup only reads it.

*   **Content:** one `Recommendation` for each known merchant, one for each category (for the category buttons), and one for "unknown". With about 300 merchants and 20 categories, the table has about 321 entries.
*   **Where it lives:** in memory only. The app does not save the table in IndexedDB. A build takes tens of milliseconds, so the app rebuilds it at each start, and a saved copy could only add a way for a stale table to survive.
*   **Fingerprint:** the table carries a fingerprint of every input: dataset version, a revision counter that each user-data write increases (wallet, custom cards, overrides, selections, toggles, point values, preferred card, aliases), and today's date. Today's date is in the fingerprint because rules start and end on dates and toggles belong to periods.
*   **Rebuild rule:** the app rebuilds the table after each user-data write and after each dataset load. Before each lookup, the app compares the stored fingerprint with the current one. If they differ (for example, the app stayed open past midnight), it rebuilds first and then answers. So a lookup never returns a result from old inputs.
*   **Offers are not in the table.** The app adds offer badges at lookup time, because offers expire at a time of day and do not change the order.
*   **Merchants that the user adds** (aliases with a category) are part of the user data, so adding one triggers a rebuild.
*   **Tests:** a unit test checks that each table entry equals a direct `recommend()` call with the same inputs, so the table and the function cannot drift apart.

### Merchant matching (`merchant/`)

1.  **Normalize** the input: lower case, remove punctuation, and remove filler words ("i'm", "i am", "at", "the", "in", "on", and street words such as "street", "road", "avenue" with the words after them).
2.  **Exact match** against user aliases first, then shared aliases and names.
3.  **Fuzzy match** with Fuse.js over names and aliases. Keep results above a fixed score.
4.  **Show the top 3** as choices, plus recent merchants when the box is empty. A single result with a very high score is still shown as a choice, not picked by itself, because speech errors make an automatic pick risky.
5.  **No good match:** show "Not sure how cards classify this shop", the uncertain result (rule 5 above), and one-tap category buttons. The user can save the typed name as an alias with a category.

### Voice input

*   **Keyboard dictation** works in the normal search box with no extra code. The search box uses `type="search"` and `autocomplete="off"`.
*   **Microphone button:** the app checks for `SpeechRecognition` or `webkitSpeechRecognition` at startup. It shows the button only when one exists. The result text goes through the same matcher. A short note tells the user that the browser's speech service can send audio to the browser maker (for example, Google in Chrome) and needs a network connection.

### Offers (`offers/`)

A four-field form: merchant (autocomplete from the merchant list), value (percent or flat amount), minimum spend, end date. An offer expires at the end of its end date in local time. On each app start, the app moves expired offers to an "Expired offers" list, which keeps them for 30 days. For merchants with `hasFrequentOffers`, a lookup shows "Check your Amex/Chase Offers" when the user has an Amex or Chase card.

### Dataset loading and staleness

*   The service worker pre-caches the app shell, so the app opens with no network.
*   The app fetches the dataset files network-first. When the fetch fails, it uses the cached copy.
*   The app checks the dataset with Zod. When the dataset fails the check, or its `minAppVersion` is newer than the app, the app keeps the last good cached dataset and shows a small notice.
*   Settings show the dataset version. A card whose `lastVerified` date is more than 100 days old, or whose rotating rule has ended with no new rule, shows a "may be out of date" mark.

### Backup, share, and migration (`storage/`)

*   **Backup file:** JSON with `schemaVersion`, `appVersion`, and all user tables except the log (the log is a separate export). The app saves it through the share sheet (Web Share API with a file) where available, or as a download. On iOS, the user can save it to the Files app.
*   **Share link:** the same JSON without offers and log, compressed with lz-string, placed after `#w=` in the URL. The browser does not send the part after `#` to the server. When the link is longer than 2,000 characters, the app offers the backup file instead.
*   **Import:** the app checks the data with Zod, then asks "Replace" (default) or "Merge". Merge adds cards, custom cards, aliases, and offers that are not present, and keeps the current device's values on a conflict. The app refuses data from a newer `schemaVersion` than it knows, and says why.
*   **Migration:** Dexie version upgrades run in order on open. Each upgrade has a matching function for imported files, so an old backup file goes through the same steps. Before an upgrade, the app saves a copy of the old data in a `snapshot` table, so it can roll back when an upgrade fails.

### Error reports

The "Wrong?" button builds a `mailto:` link (and an `sms:` link on phones) with a prefilled body: merchant, card shown, assumed category and rate, dataset version, and app version. No data goes anywhere until the user sends the message from their own mail or messages app. The link leaves the recipient empty, and the user picks the author from their own contacts. So the author's address never appears on the public site.

### Security

*   Shared origin, accepted by author: other project pages under `imranur-rahman.github.io` can read this app's IndexedDB store. The app uses a unique Dexie database name (`best-card`) and limits the service worker scope to `/best-card/`. See Non-Functional Requirements.
*   A strict Content Security Policy in a `<meta>` tag: scripts and data only from the same origin.
*   No `{@html}` in Svelte components, so imported text is never shown as HTML.
*   Every import and every dataset load goes through Zod before use.
*   No card numbers, names on cards, or amounts are stored.

### Build, test, and deploy

*   **Pull request:** GitHub Actions runs type checks, Vitest unit tests, the Zod check of `data/*.json`, and the golden test set (about 50 real merchants × sample wallets × expected top card).
*   **Merge to main:** GitHub Actions builds the site and deploys it to GitHub Pages.
*   No scheduled workflow exists, so GitHub's rule that disables inactive scheduled workflows does not apply.

## Alternatives Considered

### Alternative A: Go server on the author's website

*   **Pros**: The author's first choice of language. A server could keep wallets for users across devices and run scheduled jobs.
*   **Cons**: Needs a host that runs a process, plus uptime, patches, and a database.
*   **Reason for Rejection**: Rejected by author: the site is on GitHub Pages, which serves static files only.

### Alternative B: Go compiled to WebAssembly

*   **Pros**: Keeps Go as the language while it runs in the browser.
*   **Cons**: The Go WebAssembly runtime adds a download of several MB to each phone. Browser APIs (IndexedDB, service worker, speech) still need JavaScript glue code.
*   **Reason for Rejection**: Rejected by author: a larger download on phones for no gain. TypeScript runs in the browser and in CI, so the data rules exist once.

### Alternative C: Native iOS app

*   **Pros**: Storage that iOS never clears, native speech recognition, and a native look.
*   **Cons**: Needs a paid Apple Developer account and App Store or TestFlight distribution to family. Android users need a second app.
*   **Reason for Rejection**: Rejected by author: cost, distribution work, and a second codebase. An installed PWA plus a backup file covers the storage risk.

### Alternative D: Accounts and synced wallets

*   **Pros**: One wallet on every device with no manual step.
*   **Cons**: Needs a server or a third-party auth and database service, and stores user data off the device.
*   **Reason for Rejection**: Rejected by author: data in the browser on one device, with a share link and a backup file, is enough.

### Alternative E: Existing free tools (Kudos, MaxRewards, CardPointers)

*   **Pros**: Already built, with large card databases and spend tracking.
*   **Cons**: They need the user to link bank accounts. They do not support the user's own rules for cards such as PayPal Debit.
*   **Reason for Rejection**: Rejected in brainstorm: privacy and custom rules. MaxRewards stays a manual benchmark for G1.

### Alternative F: Reverse engineering of MaxRewards

*   **Pros**: Would give a large, current card and offer database.
*   **Cons**: Likely breaks the MaxRewards terms of service, with legal risk. The data sits behind each user's bank login. The app breaks when MaxRewards changes its API.
*   **Reason for Rejection**: Rejected by author: terms-of-service and legal risk.

### Alternative G: Quarterly GitHub Action that scrapes issuer pages

*   **Pros**: Finds term changes without a manual check.
*   **Cons**: GitHub disables scheduled workflows after 60 days with no repository activity. Issuer bot protection often blocks GitHub's servers. Many terms pages need JavaScript. A full-page comparison flags noise (timestamps, A/B tests). Issuers announce rotating categories 2 to 4 weeks before the quarter, so a quarterly run is late.
*   **Reason for Rejection**: Rejected by author for v1: a calendar reminder and hand edits cost less. A monthly Playwright run that compares selected page sections stays an option if hand edits take longer than G8 allows.

### Alternative H: Automatic fetch of card-linked offers, or a bookmarklet

*   **Pros**: No manual offer entry.
*   **Cons**: Both need the user's logged-in session. A bookmarklet breaks when the issuer changes the page, and can be against the issuer's terms.
*   **Reason for Rejection**: Rejected by author: needs a login. The bookmarklet is deferred.

### Alternative I: Spend tracking for caps

*   **Pros**: The app would know when a cap runs out.
*   **Cons**: Needs the user to enter each purchase amount, or a bank link.
*   **Reason for Rejection**: Rejected by author: too much input. A manual "cap reached" toggle covers most of the accuracy loss.

### Alternative J: GPS lookup of nearby shops (OpenStreetMap or a paid places API)

*   **Pros**: The user does not need to type the shop name.
*   **Cons**: Paid APIs cost money. The free OpenStreetMap services have usage limits and can be slow. Indoor GPS is often 20 to 100 m off, which covers several shops. A location prompt adds a step.
*   **Reason for Rejection**: Rejected by author: no paid APIs. For the free option, voice input and recent merchants are faster.

### Alternative K: Web Speech API as the only voice path, or a speech model in the browser

*   **Pros**: A one-tap microphone in the app. An in-browser model (for example, Whisper) works offline.
*   **Cons**: Web Speech API support on iOS is not reliable, and Chrome sends audio to Google. An in-browser model is a download of tens of MB or more.
*   **Reason for Rejection**: Rejected in brainstorm: keyboard dictation works on every phone with no code. The API button is an extra where supported.

### Alternative L: Offers as part of the score

*   **Pros**: One ranked answer that includes the offer.
*   **Cons**: A score needs the purchase amount, because offers have a minimum spend and a maximum reward. Nobody wants to type the amount at the till.
*   **Reason for Rejection**: Rejected by author: offers show as a badge.

### Alternative M: GitHub issues for error reports

*   **Pros**: Reports land next to the data, and an Action could turn them into pull requests.
*   **Cons**: Each family member needs a GitHub account.
*   **Reason for Rejection**: Rejected by author: a prefilled text message or email replaces it.

### Alternative N: One global value of 1 cent per point

*   **Pros**: Simplest setting.
*   **Cons**: Undervalues transferable points (for example, Chase Ultimate Rewards), so the app favors cash-back cards.
*   **Reason for Rejection**: Rejected by author: the dataset ships a default for each points program, and the user can change it.

### Alternative O: A database of the 20 most-used US cards

*   **Pros**: Covers more users without custom cards.
*   **Cons**: Each card adds data work every quarter, and most of them are not in any family wallet.
*   **Reason for Rejection**: Rejected by author: v1 covers the 10 cards that the family holds. Custom cards cover the rest.

### Alternative P: Plain TypeScript or Preact for the UI

*   **Pros**: Plain TypeScript has no framework download or updates. Preact is about 4 KB and uses the well-known React style.
*   **Cons**: Plain TypeScript needs hand-written code to redraw screens, which grows with each form. Preact needs JSX and adds a dependency.
*   **Reason for Rejection**: Rejected by author: Svelte chosen for short form code and a small output.

### Alternative Q: `localStorage` or IndexedDB through `idb-keyval`

*   **Pros**: `localStorage` needs no library. `idb-keyval` is about 0.6 KB.
*   **Cons**: `localStorage` rewrites the whole JSON text on each write and has a limit of about 5 MB. `idb-keyval` has no built-in schema versions, so migrations are hand-written.
*   **Reason for Rejection**: Rejected by author: Dexie chosen for tables, indexes, and versioned schema upgrades.

### Alternative R: Rank at each lookup, with no table

*   **Pros**: Answers can never be stale. Less code: no fingerprint and no rebuild rules.
*   **Cons**: Each lookup runs the ranking. For about 10 cards this takes well under a millisecond, so the cost is small.
*   **Reason for Rejection**: Rejected by author: the brief chose a table built ahead of time, so a lookup is one read. The fingerprint check before each lookup handles the stale-table risk.

### Alternative S: A one-page cheat sheet for each person

*   **Pros**: No software. Covers most decisions for a wallet of 3 to 5 cards.
*   **Cons**: Cannot handle exclusions per merchant, rotating categories with activation, caps, or offers.
*   **Reason for Rejection**: Kept as the baseline that the app must beat, not as a replacement.

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Security and privacy:**
    *   The app stores no card numbers, names on cards, or purchase amounts.
    *   No user data leaves the device unless the user sends a share link, a backup file, or an error report on purpose.
    *   **Accepted risk, shared origin:** the app runs at `imranur-rahman.github.io/best-card/`. Every page under `imranur-rahman.github.io` is the same origin to the browser. So a script on any of the author's other project pages, including a third-party script or an XSS bug there, can read and change this app's IndexedDB data. The author accepted this risk because the author controls all pages on the origin and the stored data has low sensitivity. To limit the effect: unique Dexie database name `best-card`, service worker scope `/best-card/`, and no third-party scripts in this app. If the author adds third-party scripts to another project page later, move this app to its own origin.
    *   Error reports leave the recipient empty, so no contact address is published.
*   **Performance:**
    *   G2: median 5 seconds or less from a tap on the app icon to the answer, warm load, mid-range phone, 4G.
    *   The JavaScript download (gzip) for the first screen is 150 KB or less. Svelte, Dexie (about 25 KB), Fuse.js, and Zod fit in this limit.
    *   `recommend()` takes 5 ms or less on a mid-range phone for a 15-card wallet.
    *   A full ranking-table build takes 100 ms or less on a mid-range phone for 300 merchants, 20 categories, and a 15-card wallet. A lookup that finds a current table takes 1 ms or less.
*   **Offline:** after the first visit, the app opens and answers with no network (G3).
*   **Rollout and rollback:**
    *   Each merge to `main` deploys the site. To roll back, revert the commit, and the next deploy replaces the site.
    *   The dataset and the app are separate files with their own versions. A phone that has a newer dataset than its app can read (`minAppVersion`) keeps its last good dataset.
    *   Dexie upgrades save a snapshot first, so a failed upgrade rolls back on the device.

### Additional Resources

*   [concepts_brief.md](../../concepts_brief.md): the brainstorm brief and its Goldfish review.

### Future Improvements

*   **Statement import:** import a statement CSV in the browser. The issuer's category on each line becomes a local override for that merchant and card, and the same import measures G1. First check, on real files, whether each issuer's CSV category equals the reward category.
*   **Monthly issuer page check:** a Playwright workflow, started by hand or monthly, that compares selected sections of each issuer's terms page and opens an issue. Do this only if hand edits take longer than G8 allows.
*   **Offer text paste:** paste offer text from the issuer app and fill the offer form from it.
*   **Screenshot reader:** read offers from a screenshot with an in-browser OCR library, loaded only on demand.
*   **Own origin:** move to a subdomain if the shared-origin risk grows.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Mechanical decisions

*   Package manager: `npm`, with a committed `package-lock.json`. Node.js 22 LTS in CI.
*   Svelte 5 with runes (`$state`, `$derived`), no SvelteKit. The app is one page.
*   No URL router. The app switches screens with an in-memory state value, because the URL fragment (`#w=`) carries share links.
*   Vite `base` is `/best-card/`. The manifest `start_url` and `scope` are `/best-card/`.
*   All dates are local calendar dates in `YYYY-MM-DD` form. Period ids: `YYYY-MM` for months, `YYYY-Qn` for quarters, `YYYY` for years, and `cycle:YYYY-MM-DD` (the cycle start date) for billing cycles.
*   Category list (fixed in code): `grocery`, `superstore`, `wholesale-club`, `gas`, `ev-charging`, `dining`, `fast-food`, `coffee`, `travel`, `transit`, `rideshare`, `drugstore`, `streaming`, `entertainment`, `home-improvement`, `department-store`, `online-shopping`, `utilities`, `phone`, `other`.

### Target Files to Create/Modify

All files are new. Paths are relative to the repository root.

#### Project and build configuration

##### 1. `package.json` (Create)

*   **Type / Scope**: npm manifest.
*   **Proposed Changes**: Dependencies: `svelte`, `dexie`, `zod`, `fuse.js`, `lz-string`. Dev dependencies: `vite`, `@sveltejs/vite-plugin-svelte`, `vite-plugin-pwa`, `typescript`, `svelte-check`, `vitest`, `fake-indexeddb`, `@playwright/test`, `eslint`, `eslint-plugin-svelte`, `typescript-eslint`, `tsx`. Scripts: `dev`, `build`, `preview`, `check` (svelte-check and tsc), `lint`, `test` (vitest), `test:e2e` (playwright), `check:data` (runs `scripts/check-data.ts`). Field `version` is the app version.

##### 2. `package-lock.json` (Create)

*   **Type / Scope**: lock file, made by `npm install`.
*   **Proposed Changes**: Commit it, so CI installs the same versions.

##### 3. `tsconfig.json` (Create)

*   **Type / Scope**: TypeScript configuration.
*   **Proposed Changes**: `strict: true`, `noUncheckedIndexedAccess: true`, module `ESNext`, target `ES2022`, includes `src`, `tests`, `scripts`.

##### 4. `svelte.config.js` (Create)

*   **Type / Scope**: Svelte configuration.
*   **Proposed Changes**: `vitePreprocess()` for TypeScript in components. Runes mode on.

##### 5. `vite.config.ts` (Create)

*   **Type / Scope**: build, PWA, and unit-test configuration.
*   **Proposed Changes**: `base: '/best-card/'`. Plugins: Svelte, and `VitePWA` with `registerType: 'autoUpdate'`, `scope: '/best-card/'`, manifest (name "Best Card", short name, theme colors, `display: 'standalone'`, icons). Workbox: pre-cache the app shell; runtime rule `NetworkFirst` for `/best-card/data/*.json` with a 3-second network timeout. Vitest block: `environment: 'node'`, setup file that loads `fake-indexeddb/auto`. Defines `__APP_VERSION__` from `package.json`.

##### 6. `playwright.config.ts` (Create)

*   **Type / Scope**: end-to-end test configuration.
*   **Proposed Changes**: Runs against `vite preview` on port 4173 with base `/best-card/`. Projects: iPhone 13 (WebKit) and Pixel 7 (Chromium).

##### 7. `eslint.config.js` (Create)

*   **Type / Scope**: lint configuration.
*   **Proposed Changes**: `typescript-eslint` and `eslint-plugin-svelte` recommended rules. A `no-restricted-imports` rule that blocks `src/domain/**` from importing `src/ui/**`, `src/storage/**`, `dexie`, or browser-only modules. A rule that forbids `{@html}` in Svelte files (`svelte/no-at-html-tags`).

##### 8. `.gitignore` (Create)

*   **Type / Scope**: Git ignore list.
*   **Proposed Changes**: `node_modules/`, `dist/`, `test-results/`, `playwright-report/`.

##### 9. `index.html` (Create)

*   **Type / Scope**: page shell.
*   **Proposed Changes**: Viewport meta, `theme-color`, `apple-touch-icon` link, iOS `apple-mobile-web-app-capable` meta. Content Security Policy meta: `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'self'`. Mount point `<div id="app">`.

##### 10. `public/icons/icon-192.png`, `public/icons/icon-512.png`, `public/icons/maskable-512.png`, `public/icons/apple-touch-icon.png` (Create)

*   **Type / Scope**: app icons.
*   **Proposed Changes**: Simple card icon at the sizes that the manifest and iOS need.

#### Shared dataset

##### 11. `public/data/cards.json` (Create)

*   **Type / Scope**: shared card data, served as a static file.
*   **Proposed Changes**: Header fields `schemaVersion: 1`, `datasetVersion`, `minAppVersion`. One `Card` record for each of the 10 v1 cards (G9), with rules, caps, exclusions, `requiresActivation`, rotating rules with `validFrom` and `validTo`, and `lastVerified`. The author checks every rate against the issuer's site when writing this file (Open Question Q3).

##### 12. `public/data/merchants.json` (Create)

*   **Type / Scope**: shared merchant data.
*   **Proposed Changes**: About 150 to 300 `Merchant` records with aliases, default category, channel, `acceptedNetworks` (for example, Costco: Visa only), and `hasFrequentOffers`. Separate records for merchants whose channels code differently (for example `walmart`, `walmart-com`, `costco`, `costco-gas`).

##### 13. `public/data/points.json` (Create)

*   **Type / Scope**: points programs.
*   **Proposed Changes**: `PointsProgram` records with `defaultCentsPerPoint` (for example `cash: 1.0`, `chase-ur`, `amex-mr`, `capital-one-miles`, `citi-thankyou`). The author sets the defaults.

##### 14. `scripts/check-data.ts` (Create)

*   **Type / Scope**: CI script, run with `tsx`.
*   **Proposed Changes**: Parses the three dataset files with the Zod schemas. Then checks links between records: card, rule, and merchant ids are unique; every merchant id in a rule exists; every `deprecatedBy` points to an existing id; `validFrom` ≤ `validTo`; every card currency exists in `points.json`. Prints each error with its file and record id, and exits with a non-zero code on any error.

##### 15. `docs/data-guide.md` (Create)

*   **Type / Scope**: author documentation.
*   **Proposed Changes**: The quarterly update steps (CUJ 9): when the reminder fires, where each issuer announces rotating categories, how to add a rule with dates, how to change `lastVerified` and `datasetVersion`, how to run `npm run check:data` and the golden tests, and how to add a golden case after a "Wrong?" report.

#### Source: schema and domain (`src/schema/`, `src/domain/`)

##### 16. `src/schema/dataset.ts` (Create)

*   **Type / Scope**: Zod schemas and the types made from them.
*   **Proposed Changes**: `CategoryId`, `Network`, `Cap`, `RewardRule` (with the `appliesTo` union of `categories`, `merchants`, `userSelected`, `topOf`), `Card`, `Merchant`, `PointsProgram`, and file schemas `CardsFile`, `MerchantsFile`, `PointsFile`. Export `SCHEMA_VERSION = 1`. The app, the CI script, and the tests import from this one file.

##### 17. `src/schema/userdata.ts` (Create)

*   **Type / Scope**: Zod schemas for user data and exports.
*   **Proposed Changes**: `Profile` (includes `userRevision: number`), `Override` (card id, rule id or `null`, and partial fields), `Selection`, `Toggle` (card id, rule id, kind `cap-reached` or `activated`, period id), `PointValue`, `Offer`, `MerchantAlias`, `LogEntry`. `BackupFile` (`schemaVersion`, `appVersion`, `exportedAt`, and all tables except the log), `ShareData` (`BackupFile` without offers), and `LogExport`.

##### 18. `src/domain/types.ts` (Create)

*   **Type / Scope**: domain input and output types.
*   **Proposed Changes**: `RecommendInput { target: { merchant: Merchant } | { category: CategoryId } | { unknown: true }, cards: Card[], walletIds: string[], overrides, selections, toggles, pointValues, programs, offers, preferredCardId?, today: string }`. `RankedCard { card, value, rate, ruleId?, reason, capText?, needsActivation, uncertainRange? }`. `Recommendation { ranked: RankedCard[], uncertain: boolean, offerBadges: OfferBadge[], excludedNotes: string[] }`.

##### 19. `src/domain/periods.ts` (Create)

*   **Type / Scope**: pure date functions.
*   **Proposed Changes**: `periodId(period, date, closingDay?)` returns the period id for a date. `isActive(rule, date)` checks `validFrom` and `validTo`. `cycleStart(date, closingDay)` handles short months (a closing day of 31 in February uses the last day of the month). `isExpired(offer, now)` uses the end of the end date in local time.

##### 20. `src/domain/merge.ts` (Create)

*   **Type / Scope**: pure merge function.
*   **Proposed Changes**: `mergeCards(shared, custom, overrides)` returns the effective card list in the fixed order: shared, then custom (a custom card with the same id as a shared card is refused at save time), then overrides applied as patches by card id and rule id. An override whose card or rule no longer exists is skipped and reported, so the settings screen can show "This change no longer applies".

##### 21. `src/domain/recommend.ts` (Create)

*   **Type / Scope**: pure ranking function.
*   **Proposed Changes**: `recommend(input): Recommendation`, as in Technical Plan steps 1 to 8: merge, filter by network, find the matching rule with the highest rate (with activation, cap, and selection checks), convert with cents per point, handle the unknown category with worst case and best case over `CategoryId`, sort with the fixed tie-break order, build reason lines, and add offer badges. No imports from storage, UI, or browser APIs.

##### 22. `src/domain/reason.ts` (Create)

*   **Type / Scope**: pure text function.
*   **Proposed Changes**: `reasonFor(rankedCard, target)` and `exclusionNote(card, rule, merchant)`. Builds lines such as "5% on gas (your Custom Cash category). Cap $500 per cycle, not tracked." and "Amex Blue Cash Everyday excludes superstores." Formats rates with up to 1 decimal place.

##### 23. `src/domain/rankingTable.ts` (Create)

*   **Type / Scope**: pure table builder.
*   **Proposed Changes**: `fingerprint({ datasetVersion, userRevision, today })` returns a string. `buildTable(input, merchants, categories)` returns `{ fingerprint, byMerchant: Map<MerchantId, Recommendation>, byCategory: Map<CategoryId, Recommendation>, unknown: Recommendation }` by calling `recommend()` for each target. Offers are left out of this input. `lookup(table, target)` returns the entry. No I/O.

#### Source: merchant matching and voice (`src/merchant/`, `src/voice/`)

##### 24. `src/merchant/normalize.ts` (Create)

*   **Type / Scope**: pure text function.
*   **Proposed Changes**: `normalize(text)`: lower case, Unicode NFKD with accents removed, remove punctuation and apostrophes ("trader joe's" becomes "trader joes"), remove filler words (`i'm`, `im`, `i am`, `at`, `the`, `in`, `on`, `near`), and remove a street phrase (a number or word followed by `street|st|road|rd|avenue|ave|boulevard|blvd|drive|dr`) and the words after it. Join split brand names from a small list (`wal mart` → `walmart`).

##### 25. `src/merchant/match.ts` (Create)

*   **Type / Scope**: merchant search.
*   **Proposed Changes**: `createMatcher(merchants, userAliases)` builds a Fuse.js index over names and aliases (keys weighted: name 0.6, aliases 0.4; `threshold: 0.35`; `ignoreLocation: true`). `match(text, limit = 3)` returns `{ merchant, score, source: 'user-alias' | 'alias' | 'fuzzy' }[]`, with exact user alias first, then exact shared alias or name, then fuzzy results. Returns an empty list when no result passes the threshold.

##### 26. `src/voice/speech.ts` (Create)

*   **Type / Scope**: browser speech adapter.
*   **Proposed Changes**: `speechSupported()` checks for `SpeechRecognition` or `webkitSpeechRecognition`. `listenOnce(lang = 'en-US')` returns a promise with the final text, or an error for "not allowed", "no speech", or "network". Stops after one result or 8 seconds.

#### Source: storage and data loading (`src/storage/`, `src/data/`)

##### 27. `src/storage/db.ts` (Create)

*   **Type / Scope**: Dexie database.
*   **Proposed Changes**: `class BestCardDB extends Dexie` with name `best-card`. Version 1 tables: `profile` (`&id`), `customCards` (`&id`), `overrides` (`&[cardId+ruleId]`), `selections` (`&[cardId+ruleId]`), `toggles` (`&[cardId+ruleId+kind]`, index `periodId`), `pointValues` (`&programId`), `offers` (`++id`, indexes `merchantId`, `endDate`), `merchantAliases` (`&alias`), `log` (`++id`, index `at`), `snapshot` (`&version`). Exports one shared instance.

##### 28. `src/storage/migrations.ts` (Create)

*   **Type / Scope**: schema upgrades.
*   **Proposed Changes**: A list of steps `{ toVersion, upgradeDb(tx), upgradeFile(json) }`. Version 1 has no steps. Rule for each future step: write a copy of all tables to `snapshot` before the upgrade, and restore it if the upgrade throws. `migrateFile(json)` runs `upgradeFile` steps from the file's `schemaVersion` to the current one, and refuses a newer version with the message "This backup comes from a newer version of Best Card. Update the app first."

##### 29. `src/storage/persist.ts` (Create)

*   **Type / Scope**: storage durability.
*   **Proposed Changes**: `requestPersist()` calls `navigator.storage.persist()` once and records the result in `profile`. `isStandalone()` checks `display-mode: standalone` or `navigator.standalone`, so onboarding can ask iOS Safari users to add the app to the home screen first.

##### 30. `src/storage/backup.ts` (Create)

*   **Type / Scope**: backup file export and import.
*   **Proposed Changes**: `exportBackup()` builds a `BackupFile`, names it `best-card-backup-YYYY-MM-DD.json`, and shares it with `navigator.share({ files })` where `navigator.canShare` allows it, or else downloads it. Changes `lastBackupAt`. `exportLog()` does the same for the log. `importBackup(file, mode: 'replace' | 'merge')` reads, migrates, and checks with Zod, then writes in one Dexie transaction. Merge keeps the current value on a conflict.

##### 31. `src/storage/share.ts` (Create)

*   **Type / Scope**: share links.
*   **Proposed Changes**: `makeShareLink(data)` returns `https://imranur-rahman.github.io/best-card/#w=` + `LZString.compressToEncodedURIComponent(JSON)`, or `null` when the link is longer than 2,000 characters. `readShareLink(location)` reads and checks the fragment. After the import dialog closes, the app clears the fragment with `history.replaceState`.

##### 32. `src/storage/repo.ts` (Create)

*   **Type / Scope**: storage access for the UI.
*   **Proposed Changes**: Functions that read and write each table: `getProfile`, `setWallet`, `saveCustomCard`, `setOverride`, `setSelection`, `setToggle`, `setPointValue`, `addOffer`, `expireOffers(now)` (moves expired offers to an expired state, deletes them 30 days after expiry), `addAlias`, `appendLog`, `trimLog(now)` (deletes entries older than 365 days). Each write to user data (not offers, not the log) increases `profile.userRevision` in the same transaction. The UI calls only this module, never Dexie directly.

##### 33. `src/data/loader.ts` (Create)

*   **Type / Scope**: dataset loading.
*   **Proposed Changes**: `loadDataset()` fetches the three files from `/best-card/data/` (the service worker serves the cached copy when offline), checks them with Zod, and checks `minAppVersion` against the app version. On success, it records the version in `profile`. On failure, it keeps the last good copy that the service worker cached, and returns a notice. `staleCards(cards, today)` returns cards whose `lastVerified` is more than 100 days old, or whose rotating rule ended with no newer rotating rule.

#### Source: offers and reports (`src/offers/`, `src/report/`)

##### 34. `src/offers/offers.ts` (Create)

*   **Type / Scope**: offer logic.
*   **Proposed Changes**: `validateOffer(input)` (value > 0, minimum spend ≥ 0, end date today or later). `activeOffers(offers, now)`. `offerLabel(offer)` builds "Amex Offer: $10 back on $50+, ends Dec 15". `needsOfferReminder(merchant, walletCards)` is true when the merchant has `hasFrequentOffers` and the wallet has an Amex or Chase card.

##### 35. `src/report/report.ts` (Create)

*   **Type / Scope**: error report links.
*   **Proposed Changes**: `reportBody(lookup)` builds the text: merchant, card shown, category and rate assumed, dataset version, app version, and a blank line for "What happened". `mailtoLink(body)` returns `mailto:?subject=Best%20Card%20report&body=…` with no recipient. `smsLink(body)` returns `sms:?&body=…`, the form that works on both iOS and Android.

#### Source: UI (`src/ui/`, `src/main.ts`, `src/App.svelte`)

##### 36. `src/main.ts` (Create)

*   **Type / Scope**: app entry.
*   **Proposed Changes**: Registers the service worker (from `virtual:pwa-register`), mounts `App.svelte`, and calls `requestPersist`, `expireOffers`, and `trimLog` at start.

##### 37. `src/App.svelte` (Create)

*   **Type / Scope**: root component.
*   **Proposed Changes**: Loads the dataset and profile. Shows `Onboarding` when the wallet is empty, else `Lookup`. Holds the current screen in a `$state` value. When the URL has `#w=`, opens `ImportDialog` first. Shows the dataset notice when the loader returns one.

##### 38. `src/ui/state.svelte.ts` (Create)

*   **Type / Scope**: shared UI state with runes.
*   **Proposed Changes**: Reactive state for the dataset, profile, wallet, merged cards, toggles, selections, offers, and the current screen. Each change writes through `repo.ts` and updates the state. Holds the ranking table. Rebuilds it after each user-data write and each dataset load. `currentTable()` compares the fingerprint with the current inputs (including today's date) and rebuilds first when they differ. Also checks on `visibilitychange`, so an app that comes back from the background after midnight rebuilds.

##### 39. `src/ui/screens/Onboarding.svelte` (Create)

*   **Type / Scope**: CUJ 1.
*   **Proposed Changes**: Step 1: on iOS Safari and not standalone, show how to add the app to the home screen, with a "Continue in browser" link. Step 2: a list of the shared cards with check boxes. Step 3: set the category for each `userSelected` or `topOf` card in the wallet (Citi Custom Cash, PayPal Debit). Step 4: offer a backup file.

##### 40. `src/ui/screens/Lookup.svelte` (Create)

*   **Type / Scope**: CUJ 2 and CUJ 3, the main screen.
*   **Proposed Changes**: Uses `MerchantSearch`. On a merchant pick or a category tap, reads the entry from `currentTable()`, adds offer badges for active offers, shows `Result`, and calls `appendLog`. When the matcher finds nothing, shows the uncertain result and the category buttons, with "Save this name as" (alias plus category).

##### 41. `src/ui/components/MerchantSearch.svelte` (Create)

*   **Type / Scope**: search input.
*   **Proposed Changes**: `<input type="search" autocomplete="off" autocapitalize="off" enterkeyhint="search">` with focus on open. Shows recent merchants (the last 5 from the log) when empty, and the top 3 matches while the user types. Contains `MicButton` when speech is supported.

##### 42. `src/ui/components/MicButton.svelte` (Create)

*   **Type / Scope**: voice button.
*   **Proposed Changes**: Rendered only when `speechSupported()` is true. Shows a listening state. Sends the result text to the search box. On the first use, shows the note that the browser's speech service can send audio to the browser maker.

##### 43. `src/ui/components/Result.svelte` (Create)

*   **Type / Scope**: answer display.
*   **Proposed Changes**: Large top card name, value, and reason line. Backup card below. "Uncertain" label and best-case line when `uncertain` is true. Offer badges and the "Check your offers" reminder. Cap text and "not activated" notes. A "Wrong?" button with mail and text choices. A "may be out of date" mark for stale cards.

##### 44. `src/ui/screens/Wallet.svelte` (Create)

*   **Type / Scope**: wallet and toggles (CUJ 4).
*   **Proposed Changes**: List of the cards in the wallet, with add and remove. For each card: "Cap reached this period" and "Activated this quarter" switches where the card's rules need them (switches store the current period id), and the category picker for `userSelected` and `topOf` rules. A link to `CardSettings`.

##### 45. `src/ui/screens/CardSettings.svelte` (Create)

*   **Type / Scope**: overrides for one card ("Advanced").
*   **Proposed Changes**: Shows each rule. Lets the user change a rate, add an excluded merchant, set the statement closing day, and reset to the shared values. Saves through `setOverride`. Lists overrides that no longer apply.

##### 46. `src/ui/screens/CustomCardForm.svelte` (Create)

*   **Type / Scope**: CUJ 6 ("Advanced").
*   **Proposed Changes**: Fields: name, network, credit or debit, currency, base rate, and a list of rules (categories or merchants, rate, optional cap amount and period, excluded merchants, optional dates). Checks the result with the `Card` schema before save. Refuses an id that matches a shared card.

##### 47. `src/ui/screens/OfferForm.svelte` (Create)

*   **Type / Scope**: CUJ 5.
*   **Proposed Changes**: Four fields: merchant (uses `MerchantSearch`), value with a percent or dollar switch, minimum spend, end date. Card picker limited to the wallet. Saves through `addOffer`.

##### 48. `src/ui/screens/Offers.svelte` (Create)

*   **Type / Scope**: offer list.
*   **Proposed Changes**: Active offers sorted by end date, with delete. An "Expired offers" section for the last 30 days.

##### 49. `src/ui/screens/Settings.svelte` (Create)

*   **Type / Scope**: settings and data.
*   **Proposed Changes**: Cents-per-point value for each points program in the wallet ("What is 1 point worth to you?"), with reset to the default. Preferred card. Backup now, last backup date, export lookup log, clear lookup log. Share wallet (link or file). Dataset version and app version. A short privacy note.

##### 50. `src/ui/components/ImportDialog.svelte` (Create)

*   **Type / Scope**: CUJ 7.
*   **Proposed Changes**: Shows what the link or file contains (number of cards, custom cards, offers). Choices "Replace" (default) and "Merge". Shows the "anyone with the link can see your card list" warning on the share screen and here. Shows the migration error text for a newer version.

##### 51. `src/ui/app.css` (Create)

*   **Type / Scope**: global styles.
*   **Proposed Changes**: Phone-first layout, large tap targets (at least 44 px), light and dark themes from `prefers-color-scheme`, safe-area padding for iOS.

#### Tests

##### 52. `tests/setup.ts` (Create)

*   **Type / Scope**: Vitest setup.
*   **Proposed Changes**: Imports `fake-indexeddb/auto` so Dexie runs in Node.

##### 53. `tests/unit/recommend.test.ts` (Create)

*   **Type / Scope**: unit tests for `recommend()`.
*   **Proposed Changes**: Cases: superstore exclusion (Amex Blue Cash Everyday at Walmart falls to base rate); `includeMerchants`; network filter (Costco removes non-Visa cards); rotating rule inside and outside its dates; `requiresActivation` with the toggle on and off; cap toggle for the current and a past period; `userSelected` and `topOf` selections; cents-per-point conversion with user value, program default, and fallback 1.0; unknown category ranks by worst case and returns the best-case range; each tie-break step; offers add badges and do not change the order; empty wallet returns an empty list.

##### 54. `tests/unit/rankingTable.test.ts` (Create)

*   **Type / Scope**: unit tests for the table.
*   **Proposed Changes**: Each table entry equals a direct `recommend()` call with the same inputs. The fingerprint changes when the dataset version, the user revision, or the date changes. A lookup with a changed date rebuilds the table first (a rule whose `validTo` is yesterday no longer applies). Offers do not appear in table entries.

##### 55. `tests/unit/periods.test.ts` (Create)

*   **Type / Scope**: unit tests for dates.
*   **Proposed Changes**: Month, quarter, and year ids; billing cycle with closing day 31 in February and in a leap year; offer expiry at the end of the day in local time.

##### 56. `tests/unit/merge.test.ts` (Create)

*   **Type / Scope**: unit tests for merge.
*   **Proposed Changes**: Override of a rate and of an exclusion list; override for a removed rule is skipped and reported; custom card with a shared id is refused.

##### 57. `tests/unit/match.test.ts` (Create)

*   **Type / Scope**: unit tests for normalize and match.
*   **Proposed Changes**: "I'm at the Trader Joe's on Main Street" → `trader-joes` in the top 3; "wal mart" → `walmart`; "costco gas" → `costco-gas` before `costco`; user alias wins over a shared alias; nonsense text returns an empty list.

##### 58. `tests/unit/storage.test.ts` (Create)

*   **Type / Scope**: unit tests for storage.
*   **Proposed Changes**: Backup export and import round trip (replace and merge); a file with a newer `schemaVersion` is refused; share link round trip; a link over 2,000 characters returns `null`; `expireOffers` and `trimLog` delete the right records.

##### 59. `tests/unit/report.test.ts` (Create)

*   **Type / Scope**: unit tests for report links.
*   **Proposed Changes**: The mail link has no recipient and encodes the body; the SMS link uses `sms:?&body=`.

##### 60. `tests/golden/golden.json` (Create)

*   **Type / Scope**: golden test data (G1 baseline).
*   **Proposed Changes**: About 50 cases. Each case: sample wallet (card ids), toggles and selections, date, merchant id, expected top card id. The cases use real family merchants. The author adds a case for each confirmed "Wrong?" report.

##### 61. `tests/golden/golden.test.ts` (Create)

*   **Type / Scope**: golden test runner.
*   **Proposed Changes**: Loads `public/data/*.json` and `golden.json`, runs `recommend()` for each case, and fails with a table of the cases where the top card differs.

##### 62. `tests/unit/dataset.test.ts` (Create)

*   **Type / Scope**: dataset check in Vitest.
*   **Proposed Changes**: Runs the same checks as `scripts/check-data.ts` on the committed files, so a local `npm test` catches data errors.

##### 63. `tests/e2e/lookup.spec.ts` (Create)

*   **Type / Scope**: Playwright, CUJ 1 to CUJ 3.
*   **Proposed Changes**: Set up a wallet, search "walm", pick Walmart, and see the expected card and reason. Search an unknown name and see the "Uncertain" label and category buttons. Reload offline (`context.setOffline(true)`) and get the same answer. Change the browser clock past a rotating rule's `validTo` (Playwright `page.clock`), and see the answer change without a restart.

##### 64. `tests/e2e/data.spec.ts` (Create)

*   **Type / Scope**: Playwright, CUJ 4, CUJ 5, and CUJ 7.
*   **Proposed Changes**: Turn on "cap reached" and see the ranking change. Add an offer and see the badge. Make a share link, open it in a new context, choose "Replace", and see the same wallet.

#### Continuous integration and deploy

##### 65. `.github/workflows/ci.yml` (Create)

*   **Type / Scope**: GitHub Actions on pull requests and pushes.
*   **Proposed Changes**: Node 22, `npm ci`, `npm run check`, `npm run lint`, `npm run check:data`, `npm test` (unit, dataset, and golden), `npx playwright install --with-deps`, `npm run build`, `npm run test:e2e`.

##### 66. `.github/workflows/deploy.yml` (Create)

*   **Type / Scope**: GitHub Actions deploy on push to `main`.
*   **Proposed Changes**: Runs the CI steps that the build needs, then `actions/upload-pages-artifact` with `dist/` and `actions/deploy-pages`. Permissions: `pages: write`, `id-token: write`. Concurrency group `pages`. The repository's Pages setting uses "GitHub Actions" as the source.

##### 67. `README.md` (Create)

*   **Type / Scope**: project documentation.
*   **Proposed Changes**: What the app does, the site address, how to install it on iOS and Android, how to back up, the privacy notes (including the shared-origin risk), local development commands, and a link to `docs/data-guide.md`.

### Verification Plan

*   **Compilation/Build**: `npm run check` (svelte-check and tsc with no errors), `npm run build`.
*   **Unit Tests**: `npm test` (Vitest: unit, dataset, and golden tests).
*   **Static Analysis & Linting**: `npm run lint`, including the import-boundary rule for `src/domain/` and the `{@html}` ban.
*   **Data check**: `npm run check:data` passes on every pull request.
*   **Test Coverage Requirement**: 90% or more line coverage for `src/domain/`, `src/merchant/`, and `src/storage/`. No coverage target for `.svelte` files; the Playwright tests cover them.
*   **E2E/Integration**: `npm run test:e2e` on WebKit (iPhone 13) and Chromium (Pixel 7).
*   **Size check**: the build output for the first screen is 150 KB or less of JavaScript, gzip.
*   **Manual checks on real devices**:
    *   Install the app on an iPhone and an Android phone. Turn on airplane mode, open the app, and get an answer (G3).
    *   Measure the time from a tap on the icon to the answer for 10 lookups, and take the median (G2).
    *   Try the microphone button in iOS Safari, in the installed iOS app, and in Chrome on Android (Open Question Q1).
    *   Save a backup to the iOS Files app, remove the app, reinstall it, and restore (G7).
*   **Accuracy (G1)**: at the end of each period, export the lookup log. For each logged purchase, compare the shown card with the statements and MaxRewards, and count the purchases where the shown card earned within 0.1 cents per dollar of the best card. Target 95% or more. Turn each miss into a dataset fix and a golden case.

--------------------------------------------------------------------------------

<!-- Provenance: Indicates initial structural drafting via EGM. -->

*Drafted with EGM*
