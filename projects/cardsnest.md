# CardsNest Case Study

CardsNest is a credit-card discovery, wallet, expense, and rewards app with native iOS and Android clients. It is available on the [App Store](https://apps.apple.com/app/id6775310510) and [Google Play](https://play.google.com/store/apps/details?id=com.cardsnest.android). The public listings were checked on November 29, 2026; the live iOS version was 1.5.1. Production source remains private.

## Product Summary

CardsNest helps people compare U.S. credit cards, track benefits on cards they own, organize receipts and expenses, and estimate rewards. A three-question helper matches a user's goals, spending, and annual-fee preference to a suggested card with an explanation.

Users can browse and keep a local wallet without an account. Optional Apple or Google sign-in supports wallet sync across iOS and Android, with iCloud wallet sync on Apple devices. The expense ledger and receipt images stay outside these sync services. CardsNest does not connect to bank accounts or submit credit-card applications.

## Product Screenshots

These are real, unedited captures from independent QA builds, using synthetic receipts, ledger records, and example questionnaire answers. Card artwork is public catalog imagery. Select a screenshot to view it at full size.

### Receipts, expenses, and rewards (iOS)

| Receipt recognition and review | Personal/business expense ledger | Rewards by program |
| --- | --- | --- |
| <a href="../assets/cardsnest/ios-receipt-review.png"><img src="../assets/cardsnest/ios-receipt-review.png" alt="iOS receipt draft showing synthetic QA CAFE, USD 23.45, Dining category and Personal purpose" width="250"></a> | <a href="../assets/cardsnest/ios-expense-ledger.png"><img src="../assets/cardsnest/ios-expense-ledger.png" alt="iOS QA ledger showing synthetic business and mixed-use expenses with a separate business-use amount" width="250"></a> | <a href="../assets/cardsnest/ios-rewards.png"><img src="../assets/cardsnest/ios-rewards.png" alt="iOS rewards area showing estimated and confirmed Ultimate Rewards points from synthetic QA records" width="250"></a> |
| OCR fills an editable draft for review before saving. | Business-use allocation stays visible alongside the expense. | Estimated and confirmed rewards remain separate. |

### Three-question card selection (native Android)

| 1. Goal | 2. Spending | 3. Annual-fee preference | Recommendation |
| --- | --- | --- | --- |
| <a href="../assets/cardsnest/android-card-helper-step-1.png"><img src="../assets/cardsnest/android-card-helper-step-1.png" alt="Native Android card helper question 1 showing personal or business cash-back and travel goals" width="180"></a> | <a href="../assets/cardsnest/android-card-helper-step-2.png"><img src="../assets/cardsnest/android-card-helper-step-2.png" alt="Native Android card helper question 2 showing spending categories with Dining selected" width="180"></a> | <a href="../assets/cardsnest/android-card-helper-step-3.png"><img src="../assets/cardsnest/android-card-helper-step-3.png" alt="Native Android card helper question 3 showing annual-fee preferences with zero annual fee selected" width="180"></a> | <a href="../assets/cardsnest/android-card-recommendation.png"><img src="../assets/cardsnest/android-card-recommendation.png" alt="Native Android recommendation showing the matched card, reasons and official-offer entry" width="180"></a> |

The flow presents one question per screen, then explains the match and identifies the card to select on the issuer page.

## Public URLs

- App Store: https://apps.apple.com/app/id6775310510
- Google Play: https://play.google.com/store/apps/details?id=com.cardsnest.android
- Marketing: https://cardsnest.tmslabs.net/
- Privacy Policy: https://cardsnest.tmslabs.net/privacy
- Support: https://cardsnest.tmslabs.net/support
- Terms: https://cardsnest.tmslabs.net/terms

## Technical Stack

- Native iOS app built with SwiftUI, plus a WidgetKit credits widget
- Native Android app built with Java and the Android SDK, using Gradle and JDK 17
- On-device receipt recognition with Apple Vision/VisionKit on iOS and bundled ML Kit text recognition on Android
- Local SQLite expense storage, CSV export, and separate JSON ledger backups
- Cloudflare Worker and D1 service for optional account and wallet sync
- Apple and Google sign-in with server-verified identities and device-bound handoff
- English, Simplified Chinese, Traditional Chinese, and Spanish interfaces
- Cloudflare Pages marketing/support site and versioned public card/news feeds

## Implementation Highlights

- Expanded the searchable catalog to 369 card records in the reviewed release source. Added issuer and product filters, exact BOA/BofA issuer aliases, and comparison of up to three cards.
- Built wallet tracking for card dates, annual-fee recovery, recurring credits, editable benefit estimates, free-night awards, companion certificates, bonus goals, and usage history.
- Added source-linked protection comparisons for up to four exact card versions, plus optional records with separate coverage, notice, and document deadlines.
- Built manual expense entry and camera/photo receipt recognition. OCR creates an editable draft so users can correct the merchant, date, currency, and amount before saving.
- Added payment-card/category selection, personal/business/mixed-use labels, business-use allocation, merchant rules, and linked refunds. CSV exports and independent ledger backups support record keeping.
- Created a rewards area that keeps estimated and confirmed points, miles, and cash back separate by rewards program. Saved card/rate snapshots preserve the context of an existing expense.
- Redesigned card selection as one question per screen, followed by the recommendation and its reasons. Official and disclosed referral buttons show the destination card before navigation; multi-card issuer pages include explicit card-selection guidance.
- Improved portrait, landscape, and expanded-display layouts so navigation and application buttons remain reachable.
- Kept guest use available and implemented optional account sync, revision-aware record merging, wallet backups, sign-out, and account deletion.

## Privacy And Reliability Decisions

The app does not ask for bank credentials or full card numbers. Receipt recognition runs on the device, and receipt images are temporary; users retain their originals separately. Expense backups are distinct from wallet sync. Android expense screens retain screenshot protection.

Guest wallet records remain on the device. When account sync is enabled, the service receives the sign-in email and selected wallet/protection records over HTTPS; synced data is not end-to-end encrypted. Apple and Google handle provider passwords.

Public catalog/news feeds are versioned separately from private wallet records. Reward estimates do not represent an issuer's posted balance. Business-use labels organize records and do not determine tax deductibility. Referral links include compensation disclosure, and users review current issuer terms and eligibility before applying.

## Verification

Independent QA apps were used on iPhone and Pixel for native receipt and navigation flows, with additional simulator checks for search, layouts, and data preservation. iPhone checks also covered a delivered background reminder and a real Home Screen Widget updating from the QA app's shared data.

In-place upgrade acceptance compared wallet records, expense tables, rewards snapshots, refund links, merchant rules, and profile identity before and after installation. Synthetic fixtures covered personal, business, mixed-use, multi-currency, and refund records; backup restore and SQLite integrity checks passed. The latest BOA-fix upgrade checks used isolated simulators and did not replace a production installation.

The account service has automated identity, replay-protection, revision, deletion, and portable-record checks. A complete live provider-login and cross-device/iCloud sync walkthrough is not established by the reviewed QA evidence and is not claimed here.

## What I Owned

- Product scope, information architecture, localization, and interaction design
- Native iOS and Java Android clients, receipt flows, ledger, and rewards model
- Card matching, official/referral application guidance, and data-quality workflow
- Optional account service, record-merge behavior, and public marketing/support site
- Isolated QA, upgrade verification, store materials, privacy declarations, and release operations

## Safe Review Notes

The private production repository is not mirrored here. This case study excludes private source code, credentials, account/team identifiers, customer records, local build artifacts, private commit history, and unpublished operational configuration. Public store availability is reported separately from the scope of engineering acceptance evidence.
