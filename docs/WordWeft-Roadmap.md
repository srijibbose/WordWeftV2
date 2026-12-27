# WordWeft product and growth plan

[Open the 20-page PDF](./WordWeft-Roadmap.pdf)

_PRODUCT PLAN / DECISION SUMMARY · PDF page 1_

**Restore reliable reading first.** Then pilot a paid catalog where readers can see the full cost of a story before starting and writers can earn from their first engaged readers. Keep free reading and the existing writing tools available throughout.

The proposed India-first pilot offers two, five or ten new book unlocks each month. Readers can also buy a complete book. A writer can enter the subscription catalog on editorial merit, qualify for direct sales through readership, or negotiate a contract for a particular title.

## Four decisions for the pilot

| Decision | Recommendation |
| --- | --- |
| **Reader value** | Test ₹79, ₹149 and ₹249 monthly plans. Show the full-book price before any paid chapter and credit eligible purchases toward that price. |
| **Writer earnings** | Test a 65% writer pool for subscriptions. Keep direct-sale terms separate and reserve exclusivity for specific works with a clear benefit. |
| **Growth** | Reward sustained reading or original writing. Pay partners for settled conversions. Keep registration and comment counts out of the payout formula. |
| **Release readiness** | Resolve the public page outage, verify payments and permissions, and reconcile a sample royalty statement before opening paid access. |

## Inside this plan

| Section | Pages |
| --- | ---: |
| [Current product and the iOS and Android experience](#what-wordweft-already-supports) | 2–3 |
| [Reader plans, purchases and the spending cap](#a-monthly-allowance-of-whole-books) | 4–5 |
| [Writer eligibility, royalties, payments and payouts](#a-writer-can-choose-different-terms-for-each-book) | 6–9 |
| [Referrals, partnerships and additional features](#reward-sustained-reading-and-original-writing) | 10–12 |
| [Release sequence, measures and decisions](#sequence-the-work-around-launch-risks) | 13–14 |
| [Production incident and all 28 corrective actions](#public-pages-failed-before-the-reader-loaded) | 15–20 |

Planning basis. Production commit c4311a64, audited 26 December 2026 UTC. All prices, percentages, eligibility thresholds and rewards are proposals for testing. No launch date, commercial offer or contract term is implied.

## What WordWeft already supports

_CURRENT PRODUCT / SOURCE INVENTORY · PDF page 2_

The web application combines a reader, a writing studio and a community. This inventory reflects the audited source. Availability depends on content rights, roles, configuration and the status of the live service.

| Area | Capabilities in the audited build |
| --- | --- |
| **Discovery** | Featured stories, novels and poetry, categories, genres, tags and filters. Search offers autocomplete, author and book results, related titles, author portfolios and a personalized feed of story openings. |
| **Reader access** | Public book summaries, eligible first-chapter previews, sign-in continuation, age preferences, content warnings, AI labels, disclaimers and separate published versions. |
| **Reading tools** | Chapter navigation and search, themes, fonts, layout, reading lamp, atmosphere effects, spoiler reveals, images, tables, code and footnotes. Readers can bookmark passages, take notes, consult story references and share quotes. |
| **Library and goals** | Custom shelves, privacy controls and bulk organization. Readers can resume, sync or reset progress, join reading challenges and browse events. Writers can submit eligible stories. |
| **Writing studio** | Quick start, demo, dashboard, covers and metadata. Rich-text editing includes mentions, tables, images, smart paste, footnotes, autosave and draft recovery. Authors can preview and import text, Markdown or DOCX files. |
| **Planning and release** | Characters, portraits, aliases, scenes, notes, world-building entries, timeline and story bible. Authors can reorder chapters, restore revisions, compare drafts with published text, review release impact and schedule updates. |
| **Reader feedback** | Likes, paragraph discussions, reviews and writer replies. Analytics cover unique readers, views, completion, chapter drop-off, traffic sources, trends and release comparisons. |
| **Accounts and social tools** | Email verification and resend, Google sign-in, password recovery, onboarding, profiles, avatars, links, preferences, follows, live notifications and unread counts. Circles support posts, polls, attachments, reactions, replies, saves and badges. |
| **Operations** | Reports, support requests, feedback and grievances, policies, Founding Writer submissions, staff review and private downloads. Admin tools cover metrics, restrictions, story removal and restoration, event management and audit records. |

The web stack uses React and Vite, Spring Boot and MongoDB. Vercel serves public HTML, canonical links, previews, sitemaps and search guides. Render hosts the API. ImageKit handles covers and portraits. A Cloudflare Worker handles R2 chapter images and submission files. The site also includes advertising, support and analytics components.

## One library across web, iOS and Android

_PROPOSED PRODUCT / MOBILE · PDF page 3_

A reader should be able to start on a shared web link, continue on a phone and return to the same passage on another device. Start with reading and payments. Introduce the full writing studio after testing offline recovery on both platforms.

### First mobile release

| Experience | What the app should do |
| --- | --- |
| **Sign in and open links** | Use the existing account and onboarding flow. Open shared author, book, chapter and discussion links in the installed app. Preserve the destination through sign-in and fall back to the web. |
| **Discover and read** | Bring over the personalized home, search, previews and warnings. Support typography, brightness, themes, scrolling, lamp and atmosphere settings, notes, discussions and accessible controls. |
| **Continue offline** | Download eligible titles, show storage use and let readers remove local copies. Sync shelves, bookmarks, notes and reading position. Explain offline expiry before download. |
| **Stay connected** | Let readers follow authors, share stories and receive opt-in alerts for releases, replies and announcements. Include category preferences and quiet hours. |
| **Pay and recover** | Show subscription balance, permanent purchases and eligible ways to support an author. Restore purchases on a new device without duplicate billing. |
| **Manage privacy** | Provide account deletion, active-device controls and an optional biometric app lock. Explain what happens to purchases, subscriptions and unsynced drafts before deletion. |

### Mobile writing and later additions

Start with a writer dashboard, draft capture, comments, reviews, earnings and withdrawal status. Add story creation, full editing, offline drafts, conflict resolution, revision recovery, imports, planning tools, scheduling, analytics and free or paid release controls after editor testing.

Later additions include reading statistics, streaks, home-screen widgets and text-to-speech for works whose permissions allow it.

Technical direction. Evaluate React Native with Expo, shared TypeScript business rules and the existing Spring API. Prototype rich-text round trips, screen-reader navigation and interrupted edits on real devices before committing to the editor.

## A monthly allowance of whole books

_READER PRICING / PROPOSED PILOT · PDF page 4_

One unlock covers an eligible book or a clearly labelled volume. Readers choose a plan by how many new titles they expect to start each month. Reopening an unlocked title costs nothing during an active membership while catalog rights remain in effect.

| Plan | Monthly | New titles | Carry limit | Cost per title¹ |
| --- | ---: | ---: | ---: | ---: |
| **Free** | ₹0 | 0 | 0 | — |
| **Basic** | ₹79 | 2 | 1 | ₹39.50 |
| **Plus** | ₹149 | 5 | 2 | ₹29.80 |
| **Premium** | ₹249 | 10 | 4 | ₹24.90 |

¹ Monthly price divided by the new allowance, assuming every unlock is used. Carry limits count unused unlocks. A one-cycle rollover with the oldest unlock spent first is proposed for the pilot.

### What each plan includes

Every plan includes unlimited access to free books. The free tier retains advertising, standard customization and limited eligible downloads. Paid plans remove ads, add premium reader settings and allow offline access to eligible titles. Plus and Premium also offer early access where the writer has opted in.

### From preview to renewal

- **Before unlocking.** Show a free sample, review scores, word count, estimated reading time, completion status, last update and expected release schedule. Identify the included volume, full purchase price and available free alternatives.
- **At confirmation.** Display the remaining allowance before and after the action. A preview never spends an unlock. A retry on another device must not consume a second one.
- **On renewal.** Add the new allowance and eligible carryover. Include future chapters in the same unlocked volume. A separate volume must be clearly identified before purchase.
- **On cancellation.** Keep access through the paid period. Preserve progress, notes and permanent purchases. Explain the treatment of unused unlocks, reactivation and any catalog removal before enrollment.

### Example for a Plus reader

A reader unlocks three titles in April and keeps two unused unlocks. At renewal in May, the reader can start seven new books and continue the original three. A new chapter in one of those books leaves the seven available unlocks intact.

## A visible ceiling on the cost of finishing

_READER PRICING / PURCHASE OPTIONS · PDF page 5_

If the first 20 chapters of a 500-chapter serial are free, finishing it costs ₹960 at ₹2 per paid chapter or ₹2,400 at ₹5. Show the full price upfront and offer an affordable way to finish.

### Offer these choices in order

| Access option | Reader experience |
| --- | --- |
| **Subscription** | Spend one monthly unlock on an included title. Display the precise book or volume covered before confirmation. |
| **Complete purchase** | Buy continuing access to a clearly defined book or volume. It stays in the purchased library when the subscription ends. Display what future releases are included. |
| **Early access** | For eligible serials, release chapters to subscribers first. For example, chapters 1–100 are free and 101–110 become free gradually. Show the next public release date. |
| **Wait and read** | With the writer’s agreement, unlock one additional chapter every 12 or 24 hours after the sample. Readers can wait or buy immediate access. Agree on funding for these reads first. |
| **Chapter bundles** | Offer small bundles for readers who prefer installments. Display the amount already spent and the remaining cost to own the title. Stop charging at the cap. |

### Prices to test

| Book format | Full price | Bundle size | Price |
| --- | ---: | --- | ---: |
| **Short story or novella** | ₹29–₹79 | 5 chapters | ₹9 |
| **Standard novel** | ₹79–₹199 | 20 chapters | ₹29 |
| **Long novel** | ₹149–₹299 | 50 chapters | ₹59 |
| **Extended novel** | ₹249–₹499 | 100 chapters | ₹99 |

Full-book ranges and bundle sizes are independent examples. Writers select prices within approved bands. Review exceptions, short formats and unusually long serials separately.

### How the spending cap works

If a book costs ₹199 and the reader has paid ₹120 in eligible chapter purchases, the maximum remaining price is **₹79**. Reduce the final charge to that amount and grant permanent access. Where a store cannot offer the exact remainder, hide the higher-priced offer until a compliant alternative is available.

Apply the cap across devices to the same edition. Exclude subscription fees, tips and refunded transactions. Decide price-change protection and refunds before selling bundles. Show real currency and defer virtual coins.

## A writer can choose different terms for each book

_WRITER EARNINGS / PARTICIPATION · PDF page 6_

Separate three decisions for every title. Does it qualify for paid distribution? Is it included in the subscription catalog? Which rights, if any, are exclusive to WordWeft? A writer may keep one book free, license a second non-exclusively and sign an exclusive deal for a third.

| Route | Entry decision | Available earnings |
| --- | --- | --- |
| **Standard writer** | Publish eligible free work and complete payout checks to receive money. | Voluntary tips. The core writing tools and free release workflow remain available. |
| **Subscription writer** | Pass a rights and quality review. No audience threshold applies. | Reader-based subscription royalties and eligible tips. Direct sales require separate approval. |
| **Independent paid title** | Apply to charge for chapters or a whole book after meeting readership criteria. | Sell approved titles and chapter bundles after editorial review. Catalog enrollment is optional. |
| **Non-exclusive agreement** | Confirm the writer retains the right to distribute the same work elsewhere. | Negotiated paid access, promotion, tips and optional catalog inclusion. |
| **Exclusive agreement** | Select the work through editorial and commercial review. Agree on a free sample and paid remainder. | Higher proposed direct-sale share, promotion and possible editorial, cover, advance or bonus support. |

### Proposed direct-sale split

| Route for this title | Writer share | WordWeft share |
| --- | ---: | ---: |
| **Exclusive contract** | 85% | 15% |
| **Non-exclusive contract** | 75% | 25% |
| **Independent approval** | 70% | 30% |

Use eligible net receipts from each sale after agreed deductions. Apply a single rate to the title. On ₹100 net, an independently approved sale pays ₹70 to the writer. A paid writer-tools plan does not change the split.

### What an exclusive agreement must clarify

Define the work, edition, language, territory, formats, term, release schedule, free chapters, ownership and rights reversion. Specify what happens to existing customers on exit. Offer a time-limited commitment backed by concrete promotion or editorial support. Approve any guarantee or advance against a separate budget.

## Two ways to qualify without a contract

_WRITER EARNINGS / ELIGIBILITY AND DISCOVERY · PDF page 7_

### 1. Earn direct-sale eligibility through readership

Start with the following test criteria for serialized fiction. Give writers a dashboard showing progress, the measurement period and the reason for each unmet condition. Review poetry, short stories and completed novellas under format-specific criteria.

| Measure | Proposed starting point |
| --- | --- |
| **Published work** | 10 chapters or 20,000 published words, with at least 30 days of publishing history. |
| **Reach** | 500 distinct qualified readers and 100 genuine library additions. Remove duplicate and invalid activity. |
| **Retention** | 25% of first-time qualified readers return to the same work in the next 14 days. Count only readers with a full observation window. |
| **Trust and quality** | Verified account, rights and originality review, accurate labels and no unresolved serious policy violations. |

**Application workflow.** Show eligibility, accept an application and verify the activity record. An editor approves, declines with reasons or requests changes. Offer a review route. The writer accepts terms, chooses pricing and sees a preview of the reader experience before publication.

**Protect existing readers.** If 100 chapters were previously free, preserve existing readers’ access to those chapters. Explain any future paywall and its start date. Save a record of prior access before changing the release settings.

### 2. Enter the subscription catalog on editorial merit

Accept submissions without a follower or view minimum. Check rights, originality, editing, cover, synopsis, genre, warnings and a meaningful amount of work for the format. Ask for a credible schedule when the book is unfinished. Reject copied or artificially padded submissions with a clear explanation.

### Give new titles a chance to find readers

Reserve trial placements in genre shelves, rising-writer sections, weekly editor picks and hidden-gem recommendations. Rotate titles and measure impressions, sample starts, completion and return visits. Separate sponsored placements from editorial selections.

Views alone do not establish demand. Readership quality should reflect progress, completion, return visits, saves and genuine engagement. A reader can qualify without posting a public comment.

## Each reader funds the writers they read

_WRITER EARNINGS / SUBSCRIPTION ROYALTIES · PDF page 8_

For the pilot, calculate a writer pool for each subscriber each billing month. Distribute it among eligible titles that the subscriber meaningfully reads, including older unlocks. Opening a book or leaving the app idle earns no royalty on its own.

### Worked example for one Plus subscriber

| Monthly calculation | Amount |
| --- | ---: |
| **Reader payment** | ₹149.00 |
| **Illustrative deductions** | ₹29.00 |
| **Eligible net receipts** | ₹120.00 |
| **Writer pool at 65% of net receipts** | ₹78.00 |
| **WordWeft share at 35%, before operating costs** | ₹42.00 |

The ₹29 deduction is hypothetical. Use actual fees, applicable taxes and agreed refund adjustments from the relevant payment channel. The WordWeft share still needs to cover operating costs.

| Eligible book | Reading share | Writer royalty |
| --- | ---: | ---: |
| **Book A** | 40% | ₹31.20 |
| **Book B** | 30% | ₹23.40 |
| **Book C** | 20% | ₹15.60 |
| **Book D** | 10% | ₹7.80 |
| **Total** | 100% | ₹78.00 |

### Measure meaningful reading fairly

Combine new reading progress, active reading, completed portions and return visits. Compare behavior within similar formats so a short story can earn fairly alongside a novel. Filter idle sessions, duplicate sync events and abnormal repetition. Test accessibility and offline usage before fixing any weights.

### Show the calculation on the writer statement

For each title show the period, qualified reading, allocation, adjustments, amount held and amount payable. Preserve the formula version and an appeal route. Keep individual readers anonymous to writers.

Open decisions include months with no eligible reading, repeated reads, offline events received late, rounding, refunds and rights expiry. Hold unresolved amounts for reconciliation under an agreed policy. Never credit a sale and a subscription royalty for the same paid access event.

## Payments, purchase recovery and writer payouts

_PAYMENTS / CHECKOUT AND SETTLEMENT · PDF page 9_

Use one account record for purchases, active plans, unlocks and refunds across the website and both apps. Keep creator money, platform revenue, promotional rewards and affiliate commissions in separate ledger entries.

### From checkout to payout

| Stage | Required behavior |
| --- | --- |
| **Checkout** | Support eligible web methods such as UPI, cards and digital wallets. Show currency, total price, renewal terms, deductions where applicable and exactly what access the customer receives. |
| **Confirmation** | Verify payment with the provider. Match each event to an order, apply it once and show pending, completed or failed status. Issue a receipt or invoice and retain transaction history. |
| **Recovery** | Restore purchases on a new device. Handle renewal failure, cancellations, grace periods, refunds and chargebacks. Reverse affected ledger entries while preserving unrelated purchases. |
| **Writer onboarding** | Verify identity, payment details, ownership and payout eligibility. Capture the accepted terms and the edition covered. Route exceptions and disputed claims to staff. |
| **Settlement** | Show sales, tips, royalties, deductions, holds, adjustments and withdrawal history. Test monthly payouts with a ₹500 minimum, balance carry-forward and an exception process for closing accounts. |
| **Finance controls** | Reconcile orders, provider settlements and payouts. Let authorized staff investigate mismatches, approve adjustments, retry failed transfers and review an audit trail. |

### Tips without an access requirement

Offer ₹10, ₹20, ₹50, ₹100, ₹250, ₹500 or a custom amount from an author profile or after reading. Allow a short message and a publicly anonymous display. Provide tip history and author notifications. A tip never unlocks content, visibility or a badge.

Aim for zero WordWeft commission and full receipt by the writer. Confirm how provider fees are funded before promising this. If a channel cannot support the intended arrangement, defer tips on that channel or use an approved billing approach.

Before processing real money, review provider availability, taxes, invoices, refund rights, creator agreements, eligibility by age and country, and payout procedures with qualified advisers.

## Reward sustained reading and original writing

_GROWTH / MEMBER REFERRALS · PDF page 10_

Give each member an invite link, code and QR code with WhatsApp and social sharing. The dashboard shows pending, qualified, released and reversed rewards. Registration only creates a pending referral. An invitee qualifies through one activity path.

| Reader step | Qualifying behavior after verification | Points |
| --- | --- | ---: |
| **Activation** | Read on three different days and complete introductory reading. | 10 |
| **Engagement** | Finish five qualifying chapters across at least two books. | 20 |
| **Retention** | Read on seven different days in the first 14 days. | 30 |
| **Loyalty** | Read on 12 different days in the first 30 days and meet a meaningful progress threshold. | 50 |
| **Conversion** | Complete a qualifying paid transaction after the refund window. | 100 |

### Alternative qualification for writers

| Writer milestone | Points |
| --- | ---: |
| **Complete a profile and save a substantive original draft.** | 10 |
| **Publish a first qualifying chapter.** | 20 |
| **Publish 5,000 verified original words.** | 30 |
| **Remain active over 30 days, with work on distinct days.** | 50 |
| **Receive monetization approval for an eligible title.** | 100 |

**Example.** A verified reader who completes the first three milestones earns the referrer 60 points. A silent reader qualifies through genuine reading. Comments, follows, reviews and saves can support quality checks. Requiring a comment count would encourage spam.

### Redemption and cost control

Test 100 points for three Basic days, 250 for one eligible book unlock, 500 for 15 Plus days, 1,000 for a month of Plus and 2,500 for premium benefits and profile customization. Keep points non-cash. Fund author compensation from the promotional budget.

Proposed controls. Credit each milestone once, exclude self-referrals and duplicate activity, cap payouts and provide an appeal route. Define an active day using meaningful progress or creative work. Set equivalent completion rules for short forms. Do not stack the reader and writer tracks.

## Pay partners for verified conversions

_GROWTH / INFLUENCERS AND AFFILIATES · PDF page 11_

Create a separate application and dashboard for influencers, authors and ambassadors. Collect audience size, engagement, niche, primary language, geography and channels. Approve, decline or negotiate the campaign before issuing a link and discount code.

### Subscription commission to test

| Partner tier | Settled conversions per month | Commission rate |
| --- | ---: | ---: |
| **Starter** | 1–25 | 10% |
| **Growth** | 26–100 | 15% |
| **Premium** | 101–500 | 20% |
| **Strategic** | 501 or more | Negotiated |

Calculate the commission on the platform share after the writer allocation. Set the tier and attribution rules in advance. Pilot a maximum of three billing months per new subscriber, including the first payment.

**Illustration.** If the platform retains ₹42 before operating costs and a partner earns 10% of that share, the commission is ₹4.20. The writer allocation stays ₹78. Review whether that payout can attract partners before opening enrollment.

### Campaign rules

- **Attribution.** Record clicks and signups without paying for them. Set a window for matching a code or link to a first purchase. Credit one partner per order and define precedence over member invites.
- **Settlement.** Release earnings after the refund period. Reverse invalid transactions. Limit book-sale commissions to WordWeft’s own share. Test a separate bonus for a verified reader active after 30 days only within a funded campaign.
- **Partner tools.** Provide landing pages, share assets, exclusive codes, campaign dates and audience discounts. Show clicks, verified registrations, active readers, paid conversions, rate, pending and approved earnings, withdrawals and reversals.
- **Other partnerships.** Budget fixed-fee promotions, sponsored contests, author campaigns and college ambassador programs separately. Require appropriate sponsorship disclosures and review suspicious activity before payment.

Approve the commission base, tier calculation, attribution window, renewal period and spending limit for every campaign. Compare retained customers and contribution after payouts across partners.

## Additional features and superseded proposals

_PRODUCT OPTIONS / LATER RELEASES · PDF page 12_

Keep the first paid release simple enough to explain on one book page. Expand when readers can distinguish catalog access, permanent purchases and direct author support, and when statements reconcile across those products.

### Options retained for later testing

| Feature | Proposed scope and timing |
| --- | --- |
| **Author memberships** | Test ₹49, ₹99 and ₹199 monthly tiers for early chapters, exclusive stories, bonus chapters, behind-the-scenes posts, subscriber discussions and Q&A. Show catalog overlap before checkout. Model an 85% writer and 15% platform split separately. |
| **Writer Pro** | Explore advanced analytics, additional planning tools and extended revision history at ₹199 monthly or ₹1,999 yearly. Preserve current free tools. Keep writer payout rates independent of purchasing this plan. |
| **Writer profiles** | Add verification badges, an author storefront and clear earnings reports. Verification should describe identity or ownership checks, without implying editorial endorsement. |
| **Reader offers** | Introduce gifting, coupons, preorders and reading streaks. Set delivery, cancellation, expiry and refund rules before selling preorders or gifts. |
| **New audiences** | Test writing competitions, multilingual discovery and localization, improvements to personalized recommendations and a promotional campaign dashboard. Evaluate audiobooks separately from text-to-speech and obtain suitable rights. |
| **Invite milestones** | An optional alternative to points would offer 7 or 15 Plus days at 5 or 10 successful referrals, 1 or 3 months at 25 or 50, and ambassador review at 100. Cost this separately before allowing any combination. |

### Earlier choices replaced by the current proposal

The original ₹99 monthly or ₹999 annual reader plan gives way to monthly book allowances. Defer annual and unlimited paid reading until usage is understood. Retain free publishing. Drop the proposed 90% sales share tied to Writer Pro.

Replace signup bonuses and mandatory interactions with retained activity. An invitee welcome trial or first-purchase discount can be tested separately after activation. Do not fund referral benefits from royalties or offer lifetime partner commissions.

## Sequence the work around launch risks

_DELIVERY / RELEASE PLAN · PDF page 13_

Mobile prototypes can begin alongside the payment foundation. Open paid access progressively, with the same catalog and account rules across channels. Each phase has an explicit release decision.

| Phase | What to deliver | Evidence to proceed |
| --- | --- | --- |
| **0. Stabilize** | Restore public pages. Address the priority reliability and security findings. Establish deployment checks, monitoring and a rollback procedure. | A clean deployment preview passes page tests. Production monitoring confirms recovery. Investigate the browser timeout independently. |
| **1. Foundation** | Define title rights, reader activity, author onboarding, order history, purchase restoration and royalty records. Prototype mobile editing. | Reconcile a complete test month, including refunds, offline reading and duplicate events. Verify that a reader cannot be charged twice. |
| **2. Web pilot** | Enroll a limited catalog. Offer book allowances, full purchases and eligible tips. Open editorial applications and writer statements. | Readers can understand prices, cancel and restore access. Writers can reconcile payouts. Review retention, support cases and net contribution. |
| **3. Mobile and growth** | Launch iOS and Android reading, offline sync, deep links and push alerts. Pilot member referrals, then approved partner campaigns. | Test store purchases and refunds, conflict recovery and reinstalls on both platforms. Verify reward qualification and campaign cost. |
| **4. Expansion** | Introduce eligible early access, timed free reading, capped bundles, author memberships and advanced mobile writing. Test later opportunities separately. | Demonstrate demand, sustainable payouts and acceptable reader support volume before widening each offer. |

### Mobile billing and store review

Plan store billing for in-app digital purchases. Check storefront-specific exceptions and alternative billing programs before offering external checkout, promotional redemption or purchase links. Confirm how the subscription allowance and restored purchases are presented on each platform.

For digital purchases and optional gifts, see the [Apple App Review Guidelines, sections 3.1 and 3.2](https://developer.apple.com/app-store/review/guidelines/#business), [Google Play Payments policy](https://support.google.com/googleplay/android-developer/answer/9858738?hl=en) and [Google Play’s creator tipping guidance](https://support.google.com/googleplay/android-developer/answer/10281818?hl=en). The direct-gift exceptions depend on a voluntary payment reaching the recipient in full without digital benefits. Recheck each launch market.

## How to decide whether to expand

_MEASUREMENT / PILOT DECISIONS · PDF page 14_

Measure whether readers finish more stories at a predictable cost, whether smaller writers gain real readers and whether the service can keep paying creators. Establish a baseline before enrollment and compare cohorts by plan, acquisition source and format.

| Question | Measure | Decision it informs |
| --- | --- | --- |
| **Do readers stay?** | Track 7-day and 30-day return rates, sample-to-unlock rate, completed volumes per active member and renewal by tier. | If readers routinely leave allowances unused, test a smaller plan or clearer previews before expanding the catalog. |
| **Is reading affordable?** | Track the median and upper range of net spend per completed title, cost-related cancellations and cap violations. | Any charge beyond the applicable cap requires correction. Check the experience of long-serial readers separately. |
| **Who earns?** | Measure time to first royalty, median earnings by format, share of new writers receiving a payout and earnings concentration. | Adjust discovery exposure and reading weights if new or short-form works consistently receive less opportunity. |
| **Does the model pay for itself?** | Compare eligible receipts with writer allocations, rewards, commissions and variable operating costs. Track refunds and payout discrepancies. | Model light, typical and heavy usage. Limit promotions before reducing agreed writer payments. Reconcile the ledger before expanding. |
| **Do referrals add value?** | Compare retained invitees and paid conversions with organic cohorts. Divide campaign cost by newly retained members. Track invalid claims. | Pause a campaign if payouts exceed its budget, fraud rises or retained activity fails to justify acquisition costs. |
| **Is the service reliable?** | Monitor HTML error rate, page load times, API latency, publication delay, crash-free mobile sessions, sync failures and restore success. | Set thresholds by route and device. Investigate drops by release version and keep rollback available. |

### Decisions still needed before charging readers

Confirm the launch market and catalog, final pricing, volume boundaries, rollover and lapse treatment, permanent purchase rights, royalty rules and provider fees. Agree the refund and dispute process, referral budget, privacy safeguards and commercial terms. Keep a dated record of each approval and how it will be reviewed.

## Public pages failed before the reader loaded

_ENGINEERING REVIEW / PRODUCTION INCIDENT · PDF page 15_

**WW-01   P0   Public HTML outage.** On 26 December 2026 UTC, direct visits to the homepage and About page returned HTTP 500 with FUNCTION_INVOCATION_FAILED. Google sign-in was unnecessary to reproduce it. The public error points to a [Vercel function failure](https://vercel.com/docs/errors/function_invocation_failed).

| Public request | Observed | Interpretation |
| --- | --- | --- |
| **wordweftstudio.com** | 308 | The apex redirected to the www homepage. |
| **www homepage and About** | 500 | Both HTML pages failed, including a route that needs no catalog API. |
| **robots.txt** | 200 | The static file was reachable. |
| **Render health endpoint** | 200 on retry | The API answered a simple greeting. Database health was unverified. |

### Strongest explanation and recovery

The build copies the renderer into the Vercel function without its dependency tree. The handler imports that renderer before routing. In isolation, the production package failed to load html-react-parser, added to the renderer in commit 731af351. Tests inside the repository could find it in the parent dependency folder.

A separate test build bundled the renderer using esbuild. All ten isolated cases then passed. Confirm the deployed exception in Vercel logs, use a known healthy release if needed, and verify the corrected package in preview and production. The audit did not deploy the change.

Source files. scripts/build-seo.mjs, line 38. seo/handler.mjs, line 2. seo/render.mjs, line 1. Match the homepage log at 20:28:27 UTC using request ID bom1::n5hq8-1798316906808-2928b9d34942.

### Evidence and remaining checks

The audit inventoried 1,459 tracked files, including 36 page components, 33 Spring controllers and 162 route mappings. The production build and both TypeScript checks passed. Frontend tests passed 328 of 329, then 329 of 329 after a test-only correction. Java passed 327 tests and skipped 69 that require MongoDB.

Two mobile Chrome runs with JavaScript disabled timed out on /writing-tools after the homepage checks. Direct handler tests returned 200 three times. Investigate that navigation separately. Full database, provider, load and browser verification remain open.

The register contains 1 critical finding (P0), 12 high priorities (P1), 13 medium priorities (P2) and 2 lower priorities (P3). It records the audited commit and does not assert current deployment status.

## Startup, network requests and notifications

_CORRECTIVE ACTIONS / CLIENT AND NOTIFICATIONS · PDF page 16_

These defects can persist after the server starts returning pages. Test the first visit, interrupted connections and multiple sessions before relying on the same flows in mobile applications.

### WW-02   P1   Browser storage can block startup

A simulated browser that denied session storage raised a SecurityError during analytics initialization, before the React error boundary mounted. Guard reads and writes. Allow memory-only analytics or disable tracking. Verify the homepage and reader remain interactive when storage is denied.

Sources. utils/analyticsService.ts, lines 105–120 and 339. App.tsx, line 53.

### WW-03   P1   Response bodies can outlast their timeout

The API helper clears its 30-second deadline when headers arrive. A caller signal can bypass that deadline. With a 25 ms test limit and a 150 ms body delay, the request was still pending after 85 ms. Keep cancellation active through body consumption and test retries after both a stall and a user cancellation.

Source. api/client.ts, lines 39–59.

### WW-04   P1   A second tab can interrupt live alerts

The notification service stores a single stream per account. Completing an older stream can also remove its replacement. Track each open connection separately and remove only the one that closes. Verify two tabs, reconnection and closing either tab while the other receives an alert.

Source. NotificationService.java, lines 34–78.

### WW-05   P1   Analytics retries can stall permanently

A failed batch of 20 events rejoined the queue. After one more event, the client tried 21 twice and all 21 remained queued. The API accepts at most 20. Send bounded chunks, limit the backlog and separate invalid records from temporary failures. Verify that a recovered service drains the queue.

Sources. utils/analyticsService.ts, line 266. AnalyticsController.java, validation near line 73.

### WW-06   P2   Session length duplicates the page count

The analytics export assigns page count to both duration and page count. Calculate elapsed seconds from validated timestamps and label the unit in reports. Test that a two-page, 90-second visit records the values 2 and 90 in the correct fields.

Source. AnalyticsService.java, lines 108–109.

## Configuration, downloads and release checks

_CORRECTIVE ACTIONS / OPERATIONS AND TESTS · PDF page 17_

The site-wide outage exposed a gap in release checks. Exercise the production output outside the source tree, and verify that the public website, the browser API and the storage providers work independently.

### WW-07   P2   Manuscript downloads can appear to do nothing

The admin download flow requests a signed address before opening a new window. The browser can block it after the original click expires. Show an explicit download link when ready or use the current tab. Test with popups blocked, a delayed response and an expired link.

Sources. api/client.ts, lines 716–724. FoundingWriterAdminPage.tsx, line 145.

### WW-08   P2   Browser and server API settings can diverge

The client defaults to /api while server rendering has a separate fallback. The generated Vercel routes do not forward that client path to Render. Validate both production addresses during the build and exercise an actual browser API read on preview. This is separate from the HTML outage.

Sources. api/client.ts, line 10. scripts/build-seo.mjs, line 18 and generated routes.

### WW-09   P2   Monitoring can miss a public outage

The scheduled job runs every five minutes despite a 20-minute comment. Its curl command can succeed on an HTTP error, and its target returns a constant greeting. Check the real homepage status and a page marker, monitor a lightweight API read separately and simulate an outage to verify alerts.

Sources. .github/workflows/main.yml, lines 5–13. TestController.java, line 10.

### WW-10   P2   The search session test stops early

A JavaScript Map in the test uses remove() instead of delete(). The test stops before its signed-out checks. Correcting that one call in a separate copy brought the suite to 329 passes. Retain the signed-in and signed-out assertions. This test error alone does not establish a search defect.

Source. tests/apiReadCoalescing.test.mjs, line 167.

### WW-11   P3   A legacy upload path relies on local disk

The active chapter editor provides a book ID and uses R2. A fallback without a book ID still writes to server storage, which may disappear when an instance is replaced. Retire the unused path or require durable storage. Verify that an image survives a service restart.

Sources. RichTextEditor.tsx, line 789. FileService.java, line 18.

## Protect account access and minimize personal data

_CORRECTIVE ACTIONS / SECURITY AND PRIVACY · PDF page 18_

These are defensive findings from the code and configuration. They do not establish a breach. Verify the production settings and document the result of each control test.

| Priority and area | Evidence in the source | Correction and verification |
| --- | --- | --- |
| **WW-12   P1<br>Stream credentials** | The notification URL contains a session token. The authentication filter accepts a query token on other routes too.<br>API client 1756, AuthTokenFilter 71. | Use an authenticated stream or a short-lived stream-only ticket. Retire broad query-token handling. Check redaction in access logs and telemetry. |
| **WW-13   P1<br>Session storage** | The client saves a bearer token in local storage. The default lifetime is 30 days.<br>API client 224, application.properties 11. | Shorten access lifetimes and support revocation and rotation. Evaluate secure HttpOnly sessions with appropriate cross-site request protections. Test sign-out across devices. |
| **WW-14   P1<br>Account recovery** | Reset and verification values are directly usable. Reset validation and clearing use separate operations.<br>AuthController 120, 291–338. | Store protected verification digests, limit attempts and consume valid credentials in a single conditional update. Verify expiry and one-time use. |
| **WW-15   P1<br>Rate limiting** | Instance-local maps have no visible eviction. Client identity depends on the first forwarded address.<br>RateLimitInterceptor 17–60. | Confirm trusted proxy behavior. Bound idle entries and coordinate sensitive limits across instances. Measure memory and consistent enforcement. |
| **WW-16   P2<br>Diagnostics** | Security logging defaults to DEBUG. Email logs include recipients. Google sign-in can return exception text.<br>EmailService 155, AuthController 284. | Use production log levels, mask sensitive fields and return stable messages with reference IDs. Inspect a sanitized sample of failures. |
| **WW-17   P2<br>Analytics data** | The external analytics export includes account email and username alongside activity.<br>AnalyticsService 101–109. | Remove unnecessary identifiers. Establish purpose, access restrictions and retention at the destination. Verify the exported fields. |
| **WW-18   P2<br>Allowed origins** | Credentialed browser access includes development, staging and live origins.<br>SecurityConfig 61. | Separate environment allowlists. Keep required origins and methods only. Verify production behavior with the chosen session model. |

Control references. [OWASP guidance on browser storage](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#local-storage) and [logging and sensitive data](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html#data-to-exclude).

## Reduce delays on the busiest journeys

_CORRECTIVE ACTIONS / PERFORMANCE · PDF page 19_

The source identifies where work can grow with traffic. Production latency and database plans still need measurement. Capture typical and high-percentile timings before and after each change, using representative catalog sizes and audience counts.

### WW-19   P1   Featured content delays the homepage

The server waits for the featured catalog under a 12-second upstream deadline. The browser requests it again. Give optional content a shorter deadline, keep the fallback and reuse public data only where access rules match. Measure time to first byte and requests per homepage visit with a slow upstream.

Sources. seo/render.mjs, line 893. seo/handler.mjs, line 12. HomePage.tsx, line 997.

### WW-20   P1   Publishing performs work for every follower

After saving a release, the service checks preferences and recent notifications and saves notices one follower at a time. Queue durable, repeat-safe work after persistence. Test an interrupted notification batch, verify one alert per eligible account and compare publish times at different follower counts.

Sources. ChapterPublishingService.java, line 278. NotificationService.java, line 123.

### WW-21   P1   Full search counts expensive matches

The service counts substring matches across several fields before retrieving a page. Indexed fuzzy search follows zero literal results. Compare indexed ranking and query plans, preserve visibility filters and test cursor pagination. Measure documents examined and response time for common and deep searches.

Source. SearchService.java, lines 85–130.

### WW-22   P1   Writer reports load extensive history

The service can read 400 days of events plus all progress for the selected books into memory. It scans events repeatedly for a 14-day trend. Aggregate by day and book, restrict the trend window and compare totals with the original report. Measure peak memory and time for a high-traffic author.

Source. WriterGrowthService.java, lines 35–60 and 197–205.

### WW-23   P2   The entry budget omits important assets

The entry imports 257 stylesheets. The generated main CSS was about 797 kB and the lazy editor script about 769 kB before compression. Initial JavaScript passed at 206.85 KiB gzip against a 350 KiB limit. Consolidate overrides, load route styles selectively and budget CSS, fonts and scripts together. Retest public pages without JavaScript.

Sources. index.tsx, line 5 onward. scripts/check-entry-bundle.mjs. Production build output.

## Bound background work and storage growth

_CORRECTIVE ACTIONS / RESOURCE USE · PDF page 20_

### WW-24   P2   Unread counts create avoidable work

Every signed-in tab polls once a minute, including when the live stream works. Mark-all-read loads and saves individual records. Reduce polling while connected or hidden, reconcile on return and update matched unread records in bulk. Test arrivals during mark-all-read and count requests per active account.

Sources. useNotifications.ts, line 312. NotificationService.java, line 170.

### WW-25   P2   Catalog listings carry chapter details

The public catalog builds full metadata for every published chapter per book. Sitemap counts repeat grouping work. Project compact catalog cards and reuse counts only where publication changes invalidate them promptly. Compare response size and database time. Verify that withdrawn material disappears immediately.

Source. PublicSeoService.java, lines 108, 143–168 and 215–229.

### WW-26   P2   External services can occupy workers

Email, analytics and spreadsheet integrations create HTTP clients without explicit deadlines in those classes. Set connection and read limits, bounded queues and retry policies. Prioritize account mail. Simulate a slow provider and verify that other jobs continue and that emails are not duplicated.

Sources. EmailService.java, line 24. AnalyticsService.java, line 27. FoundingWriterSheetService.java, line 29.

### WW-27   P2   Data expiry needs deployment verification

Earlier index tests reported ordinary indexes for two fields intended to expire. The annotations still use the same form. Inspect deployed index settings and counts of expired records. Confirm the intended retention period and approve a migration plan before changing data expiry. The audit did not inspect production collections.

Sources. docs/PERFORMANCE-INDEXES.md. ChapterReadEvent.java, line 29. CommunityQuota.java, line 26.

### WW-28   P3   Uploads are buffered before size checks

The Worker reads each request into memory before enforcing the actual file-size limit. Reject oversized declared lengths early and enforce the 5 MB limit while reading. Test concurrent valid uploads, missing length headers and oversized files. Measure peak memory and verify that failed uploads leave no partial files.

Source. worker/src/index.ts, lines 89–90, 224 and 310.

### Close each finding with evidence

Record the release, responsible team, regression result and production verification for each correction. Keep a finding open when a supporting environment, provider or measurement is still unavailable.
