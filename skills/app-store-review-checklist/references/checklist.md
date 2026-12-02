# App Store release audit checklist

Apply only relevant items. A check can be evidence-backed pass, issue, unverified or not applicable (with reason). Record candidate version/build, archive identity, device/OS, test date, distribution regions and evidence. Confirm facts in current Apple documentation, not this checklist alone.

## Build and device behavior

- Verify current minimum SDK, Xcode, deployment targets, signing/team, bundle ID, version/build and entitlements. Check dependencies, release endpoints and configuration in the actual archive.
- Test the candidate distribution build on relevant device classes via TestFlight or equivalent. For a first release use an isolated clean install; for updates test upgrading over a previous version and retaining data/session. Check cold launch, onboarding, core task, persistence and supported sync.
- Exercise Wi-Fi/cellular, poor/offline connections, denied permission, background/foreground and interruptions. Check accessible error recovery. For iPad where distributed, test orientation, safe areas, keyboard, sheets and text sizes. iPhone compatibility-mode availability depends on the app and system.

## Review access and information

- Determine whether core features require an account. Test the review account on a clean device and different network, without inaccessible one-time codes or expiring credentials, and keep required services reachable. Provide any required account types, permissions, setup, location restrictions and exact path through the main flow. Use App Store Connect's designated fields for credentials; do not expose them in reports, repositories or chat.
- Provide suitable sample data for features requiring history; test first-use empty states too. For subscriptions, determine whether the reviewer needs a demo account with an expired subscription to test purchase. A short real-device recording is useful evidence if it helps or Apple requests it; don't portray it as universally mandatory.
- Review Notes should state purpose, audience, business model, test paths, purchase and account-deletion entry points where applicable, and tested device/OS. For Sign in with Apple, test account creation, returning login, and Hide My Email where applicable.

## Privacy, permissions, accounts

- Compare actual data collection and third-party SDK behavior with privacy policy, App Privacy disclosures and runtime consent. Verify policy links work both in app and App Store Connect and cover relevant collection, uses, sharing, retention/deletion. Consider region-specific law separately; don't make unsupported legal conclusions.
- Inspect direct and transitive dependencies, final archive privacy manifests and SDK signatures where required; check required-reason API declarations and whether reasons match actual use. A manifest's presence alone does not verify correctness or actual data practices.
- Check purpose strings and test allow/deny paths for each permission. Inspect tracking behavior, including SDK startup, and ATT authorization where applicable.
- If account creation is supported, test initiating complete account deletion in the app with an expendable account; if completion is on the web, verify the direct link. Check data handling and subscription messaging. Review whether login is needed for the app's account-based features and apply current equivalent-login rules and exceptions.

## Purchases and subscriptions

- Identify digital versus physical goods, applicable storefront, exceptions and payment/link entitlements. Verify current §3.1 requirements for the actual offering, not a blanket rule for all regions.
- Inspect product identifiers, prices, availability, localization, review screenshots, active agreements, tax and banking status. Confirm which first products, app version and subscription groups must be in the same submission.
- Use actual App Store Connect product records and an appropriate sandbox account to test candidate paywall, purchase, cancellation, entitlements and restore; include server validation where used. Distinguish local StoreKit tests from sandbox and production behavior. Test renewal and expiry when relevant.
- Verify price, billing period, auto-renewal, trial conversion and purchase terms are clear, with the billed total appropriately prominent. Open Terms of Use and Privacy Policy links. Assess ongoing subscription value and appropriate product type under current rules.

## Store listing and distribution

- Compare app name, subtitle, description, category, localizations, promoted features and screenshots against the submitted build. Identify paid features. Test public support and privacy URLs without relying on a logged-in session. Check screenshots represent the actual app and device family; obtain current size requirements from Apple and App Store Connect.
- Check age rating against actual shipped functionality, encryption/export declarations, regional availability and relevant trader or other documentation. Check current country-specific rules and rights to names, marks and third-party content.
- If users publish content, examine filtering, reporting, blocking and contact mechanisms under applicable rules. If similarity or template concerns arise, evaluate distinctive functionality and rights; identify facts still requiring human judgment.
- Verify the intended tested build, review information and applicable purchases are in the draft. Confirm actual submission status rather than treating Add for Review as submission.

## Rejection and resubmission

- Record Apple’s exact message and guideline, build, device/OS and all rejected items, including in-app purchases. Reproduce where possible. Differentiate a metadata-only change from code/entitlement/archive changes that require a new tested build.
- Draft an honest reply describing what changed and exact verification steps, with screenshots, recordings or logs if useful. Ask Apple for missing reproduction information when necessary. Check all items and the current submission status before any separately authorized resubmission.
