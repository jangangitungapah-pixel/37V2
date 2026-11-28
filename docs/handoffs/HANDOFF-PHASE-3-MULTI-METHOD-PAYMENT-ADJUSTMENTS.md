# PHASE 3 HANDOFF — MULTI-METHOD PAYMENT, STAFF CASH & PRICE ADJUSTMENTS

**Project:** 37 Music Studio (`37V2`)  
**Repository:** `https://github.com/jangangitungapah-pixel/37V2`  
**Phase:** `3` — Multi-Method Payment, Staff Cash & Price Adjustments  
**Branch:** `feature/phase-3-multi-method-payments-staff-cash-adjustments`  
**Base Accepted Phase 2 SHA:** `d9125b9446b53871f062f2f0d5b37ab6db73b1b3` (`feature/phase-2-offer-revisions-deposit-hold-engine`)  
**Handoff Status:** **READY FOR LOCAL REVALIDATION** (latest Firestore Rules helper-localization change committed; lint/Vitest/Rules Emulator/build have NOT yet been rerun on this exact HEAD; Owner acceptance pending)  
**Runtime Baseline Used:** Node `v26.13.0`, npm `11.20.0` (matches `package.json` `>=26.0.0`)

---

## 1. Executive Summary

Phase 3 delivers the complete domain engine, transactional persistence, security rules, Admin & Client Portal UI, Factory Reset coverage, and automated verification for:

1. **Multi-Method Payments & Staff Studio Desk Cash (`AD-03`, `OD-06`):**
   - Independent, immutable per-transaction `paymentMethod` (`cash`, `transfer`, `qris`, `other`) supporting multiple installments/methods against a single invoice.
   - Added `PAYMENT_SOURCE.STAFF_CASH_DESK = 'staff_cash_desk'` and `recordStaffCashPayment()` (`src/features/admin/payment/services/payment-service.js`), allowing Staff/Owner to record Studio Desk Cash payments even on Client Portal invoices flagged `clientPaymentEvidenceRequired === true` while preserving strict fail-closed rejection (`payment/client-evidence-required`) for non-cash manual bypasses.
   - Enforced atomically in `firestore.rules` (`isValidPaymentTxPolicyAfter`) and surfaced in Admin UI (`RecordPaymentDialog.jsx`, `InvoiceDetailDrawer.jsx`, `InvoiceDirectoryTable.jsx`, `AdminPaymentAndBillPage.jsx`).

2. **Client Payment Evidence Rules, Multi-Pending & URL Harmonization (`OD-05`):**
   - Excluded `'cash'` specifically on new Client Portal `paymentEvidence` submissions across `CLIENT_PORTAL_PAYMENT_METHODS` (`['transfer', 'qris', 'other']`), `clientEvidenceSubmissionInputSchema`, `submitClientPaymentEvidence()`, `ClientPaymentEvidenceForm.jsx`, and `isValidClientEvidenceCreate` in `firestore.rules` — while preserving `'cash'` on historical records and optional `admin_manual` Studio cash attachments.
   - Harmonized `PAYMENT_EVIDENCE_FIELD_LIMITS.secureUrlMax = 500` on new uploads (`payment-evidence-config.js`) with `firestore.rules` (`isValidPaymentEvidenceAsset`), while retaining `PAYMENT_EVIDENCE_LEGACY_SECURE_URL_MAX = 600` in read/preview helpers (`normalizePaymentEvidenceAsset`, `PaymentEvidencePreview.jsx`).
   - Removed the single-pending UI lockout in `ClientPaymentEvidencePanel.jsx`: Clients can submit multiple concurrent proofs (e.g., installments or split digital methods) up to `PAYMENT_EVIDENCE_MAX_PENDING_PER_INVOICE = 50`, with pending claimed totals, over-balance warnings, and duplicate asset/reference alerts across Client & Admin review UIs (`ClientPaymentEvidencePanel.jsx`, `ClientPaymentEvidenceForm.jsx`, `PaymentEvidenceReviewDrawer.jsx`).

3. **Append-Only Price Adjustment Subcollection Engine (`AD-06`, `OD-11`):**
   - Implemented `invoices/{invoiceId}/adjustments/{adjustmentId}` (`adj_{24hex}`, exact 13 contract keys; fixed `BOOKING-LIFECYCLE-DATA-CONTRACTS.md` label `12 -> 13` keys) with strictly append-only Firestore Rules (`allow update: if false`, delete only during active Factory Reset).
   - Added `src/features/admin/payment/services/adjustment-service.js` (`applyInvoiceAdjustmentInTransaction`, `createInvoiceAdjustment`) keeping `financialSnapshot` and `minimumDepositAmount` immutable while atomically maintaining `adjustmentTotal`, `effectiveTotalAmount >= 0`, `balanceDue`, `overpaidCreditBalance`, `paymentStatus` (including `'overpaid_credit_pending'` and reversal recovery), `lastAdjustmentId`, `adjustmentCount`, and `clientReservations` synchronization.
   - Added Admin `InvoiceAdjustmentDialog.jsx`, Admin & Client adjustment timelines (`InvoiceDetailDrawer.jsx`, `ClientInvoiceDetailDrawer.jsx` stripping `approvedByUid`/`createdByUid`), printables/WhatsApp formatting (`InvoicePrintable.jsx`, `ClientInvoicePrintable.jsx`, `invoice-format.js`), Client billing cards/lists (`ClientInvoiceCard.jsx`, `ClientInvoiceList.jsx`), `CustomerDetailDrawer.jsx`, and `calculateBookkeepingMetrics()` (`effectiveTotalAmount`).

4. **Calendar `applyUpdatedPricing` Closure (`DISC-07`), Rules Fixes & Factory Reset Coverage:**
   - Updated `updateOrRescheduleBooking()` and `BookingFormDialog.jsx` so scope/duration price changes on an issued invoice atomically record an `/adjustments` document requiring a non-empty `pricingAdjustmentReason` (`3..300` chars) and preserving `financialSnapshot`, instead of overwriting invoice totals directly (`booking/invoice-not-issued-for-adjustment`, `booking/adjustment-reason-required`).
   - Added `isValidInvoiceDraftIssueUpdate` (`draft -> issued`) in `firestore.rules` + `issueDraftInvoice()` in `invoice-service.js`.
   - Updated `reviewInvitations.update` and `customerReviews.create` in `firestore.rules` to `(request.auth == null || isActiveClient())` so signed-in active Clients can submit post-session reviews.
   - Historical AST/inlining pass reduced the Rules source to `208,757` LF bytes but did not establish an acceptable backend compiled size. A newer match-local helper-graph pass is recorded in Section 4 below; it is the current unverified source.
   - Extended Factory Reset v1 (`factory-reset-config.js`, `factory-reset-repository.js`, `factory-reset-service.js`, `FactoryResetResult.jsx`, `factory-reset.test.jsx`) to `29` manifest targets with `invoices_adjustments` (`order: 9.5`) deleted cleanly before parent `invoices`.

---

## 2. Modified & Added Files

### Added Files
- `docs/handoffs/PHASE-2-OWNER-ACCEPTANCE-RECORD.md`
- `docs/architecture/PHASE-3-MULTI-METHOD-PAYMENT-ADJUSTMENT-IMPLEMENTATION.md`
- `docs/handoffs/HANDOFF-PHASE-3-MULTI-METHOD-PAYMENT-ADJUSTMENTS.md`
- `docs/architecture/FIRESTORE-RULES-SCOPE-OPTIMIZATION.md`
- `scripts/audit-firestore-rules-scope.mjs`
- `src/lib/firestore/rules-scope-audit.test.js`
- `scripts/run-phase-3-gate-diagnostics.mjs`
- `src/features/admin/payment/services/adjustment-service.js`
- `src/features/admin/payment/components/InvoiceAdjustmentDialog.jsx`
- `src/features/admin/payment/phase3-payment-adjustments.test.jsx`

### Modified Files
- **Rules & Verification Infrastructure:** `firestore.rules`, `package.json`, `scripts/test-firestore-rules.mjs`
- **Documentation:** `docs/architecture/BOOKING-LIFECYCLE-DATA-CONTRACTS.md`, `docs/handoffs/HANDOFF-PHASE-2-OFFER-REVISIONS-DEPOSIT-HOLD-ENGINE.md`, `docs/project/37V2-PROJECT-CONTEXT.md`
- **Admin Payment & Adjustments:** `src/features/admin/payment/utils/invoice-status.js`, `payment-calculation.js`, `invoice-format.js`, `src/features/admin/payment/schemas/payment-schema.js`, `src/features/admin/payment/repositories/payment-repository.js`, `src/features/admin/payment/hooks/useInvoiceDetail.js`, `src/features/admin/payment/services/payment-service.js`, `invoice-service.js`, `src/features/admin/payment/components/RecordPaymentDialog.jsx`, `InvoiceDetailDrawer.jsx`, `InvoiceDirectoryTable.jsx`, `InvoicePrintable.jsx`, `PaymentEvidenceReviewDrawer.jsx`, `src/features/admin/payment/pages/AdminPaymentAndBillPage.jsx`
- **Payment Evidence:** `src/features/payment-evidence/config/payment-evidence-config.js`, `schemas/payment-evidence-schema.js`, `services/payment-evidence-service.js`, `utils/payment-evidence-utils.js`, `components/PaymentEvidencePreview.jsx`, `payment-evidence.test.jsx`
- **Client Portal Billing:** `src/features/client-portal/billing/components/ClientPaymentEvidenceForm.jsx`, `ClientPaymentEvidencePanel.jsx`, `ClientInvoiceCard.jsx`, `ClientInvoiceList.jsx`, `ClientInvoiceDetailDrawer.jsx`, `ClientInvoicePrintable.jsx`, `src/features/client-portal/billing/hooks/useClientInvoiceDetail.js`, `repositories/client-billing-repository.js`, `utils/client-billing-utils.js`
- **Calendar, Bookkeeping, Customer & Factory Reset:** `src/features/admin/calendar/components/BookingFormDialog.jsx`, `repositories/calendar-booking-repository.js`, `services/calendar-booking-service.js`, `src/features/admin/bookkeeping/utils/bookkeeping-calculation.js`, `src/features/admin/customer/components/CustomerDetailDrawer.jsx`, `src/features/admin/settings/danger-area/config/factory-reset-config.js`, `repositories/factory-reset-repository.js`, `services/factory-reset-service.js`, `components/FactoryResetResult.jsx`, `factory-reset.test.jsx`

---

## 3. Verification Results (Observed Locally)

All checks ran locally after final code, rules, scope-localization, and test edits (`git diff --check`: `exit=0`):

1. **Firestore Rules Scope Audit (`npm run audit:rules:scope`) — PASS (`exit=0`)**
   - Validated `43` collection-level matches + `4` nested subcollection matches (`47` non-root matches), `201` total helpers (`28` cross-collection helpers retained at root, `173` collection/subcollection-localized helpers, `0` localizable root candidates remaining, `0` unused helpers, `0` scope/wildcard resolution errors) after restoring `isInventoryCanArchive`.
   - Current Rules source after inventory helper restoration: `209,123` LF-normalized UTF-8 bytes, strictly below the `262,144`-byte source limit. The recorded `gFn`/`eFn` AST proxy deltas (`-27.3%` / `-20.9%`) are from the pre-restoration snapshot and have not yet been recomputed.

2. **`npm run verify:phase1` — PASS (`4/4` stages at Phase 3 baseline `47c3a5e` prerequisites)**
   - Recorded prior Phase 1 baseline gate on `feature/phase-3-multi-method-payments-staff-cash-adjustments`: `32/32` test files (`270/270` tests), Real Rules Emulator `PASS`, Vite `PASS` (`logs/phase1/phase1-gates-2026-11-28T07-12-24-948Z.txt`).

3. **`npm run verify:phase2` — PASS (`4/4` stages at Phase 3 baseline `47c3a5e` prerequisites)**
   - Recorded prior Phase 2 regression gate on `feature/phase-3-multi-method-payments-staff-cash-adjustments`: `32/32` test files (`270/270` tests), Real Rules Emulator `PASS`, Vite `PASS` (`logs/phase2/phase2-gates-2026-11-28T07-13-55-356Z.txt`).

4. **`npm run verify:phase3` (Previous Complete Gate, Before Inventory Helper Restoration) — PASS (`4/4` stages; historical snapshot superseded by Section 5 latest diagnostics)**
   - **ESLint (`npm run lint`):** `PASS` (`exit=0`, `0` errors)
   - **Vitest (`npm run test:run`):** `PASS` (`exit=0`, `33/33` test files, `273/273` tests passed, `53.18s`, including `rules-scope-audit.test.js` and `public-availability.test.jsx`)
   - **Real Firestore Security Rules Emulator (`npm run test:rules:diagnostics`):** `PASS` (`exit=0`, `21/21` suites — `ALL FIRESTORE SECURITY RULES TESTS PASSED (REAL EMULATOR)!`; log `logs/firestore-rules/rules-diagnostics-2026-11-28T12-14-16-121Z.txt`)
   - **Production Build (`npm run build`):** `PASS` (`exit=0`, `4277` modules transformed, `11.92s`; known Vite large-chunk warning preserved)
   - **Gate Log:** `logs/phase3/phase3-gates-2026-11-28T12-12-47-696Z.txt`

---

## 4. Production Rules Compiled-Size Incident & Local AST/Scope Remediation

- **Owner Review Status:** Phase 3 remains **READY FOR OWNER REVIEW** (unless separately accepted by the Owner).
- **Production Release Incident (`studio37classic`):**
  - Last confirmed active production release before the latest attempt: `projects/studio37classic/releases/cloud.firestore` was on Ruleset **`2ca8e80a-50ee-4a5d-8d6d-913d3c91cab9`** (`updateTime: 2026-11-24T15:26:52.373102Z`). The latest failed PATCH did not report successful activation, so do not assume the active release changed.
  - Phase 3 Ruleset **`65f12907-04f3-40e8-9ff2-278ac527da9d`** (`47c3a5e:firestore.rules`) was rejected at `331,716` compiled bytes, and scope-localization-only commit **`13beb82`** was subsequently rejected at **`331,195` compiled bytes** (`HTTP 400 INVALID_ARGUMENT: Total size of compiled executables must be smaller than 256000 bytes`), proving scope localization alone saved only `521` backend bytes due to Firebase's AST helper inlining.
- **Latest Rules-only Production Attempt (Owner log, 2026-11-28):** Firebase created candidate Ruleset `d80a44bd-c404-47b3-8ecf-ed1a6b703767`, then rejected the release PATCH with `HTTP 400 INVALID_ARGUMENT: Total size of compiled executables must be smaller than 256000 bytes (actual: 286492 bytes)`. CLI's subsequent POST fallback printed HTTP 409 because the release already existed. Root cause is the **286,492-byte compiled executable**, not the fallback 409. At least `30,493` bytes must be removed to get strictly below the `256,000`-byte limit.
- **Local Scope + AST-Compression Remediation Executed:**
  - Follow-up remediation (`docs/architecture/FIRESTORE-RULES-SCOPE-OPTIMIZATION.md`) compressed inlined rule expressions across root auth/ownership (`hasVerifiedGoogleEmail` localized, `isClientUidOwner` + `getFactoryResetOperation` removed, `hasEligibleClientToken` separated from email regex provisioning), merged strictly symmetric `get, list` / `create, update` rules (`197 -> 184` allow rules), removed redundant `isValidBookingFocusedPricingUpdate` (`796` tokens) while keeping `bookings` within the `1,000` runtime expression limit, modularized `inventoryItems`/`galleryItems`/`clientProfiles`/`clientAccounts`/`reviewInvitations`/`customerReviews` update shapes, and consolidated `clientReservations` canonical sync queries.
  - At the pre-restoration snapshot this reduced grouped AST size by **`-27.3%` (`gFn: 75,041 -> 54,582`)** and per-op AST size by **`-20.9%` (`eFn: 83,234 -> 65,856`)**. Current source after restoring the inventory helper is `209,123` LF bytes and retains all `47` collection/subcollection scopes (`28` root, `173` localized, `0` localizable candidates, `0` unused helpers). AST proxy totals need a fresh post-restoration run.
  - The latest production Rules-only attempt measured **`286,492` compiled executable bytes** and was rejected (`256,000` is a strict upper bound). The newer Factory Reset centralization has not yet been measured by Firebase's backend compiler; after current local gates pass, retry only `firebase deploy --only firestore:rules --project studio37classic --debug`.

---

## 5. Latest Owner Deploy Attempt & Remediation Follow-Up (2026-11-28)

- The Owner attempted another full `firebase deploy` after AST optimization. The CLI still returned HTTP 409 for the existing `cloud.firestore` release.
- New compiler warning: `isInventoryCanArchive` is referenced by `isValidInventoryArchiveOrReactivateUpdate` but its declaration was dropped during AST refactoring. This is a real inventory archive/reactivation regression.
- Restored the legacy helper semantics in the Phase 3 Rules source: consumable archive requires `onHandQuantity == 0`; equipment archive requires `availableQuantity == 0`, `maintenanceQuantity == 0`, and `damagedQuantity == 0`; retired quantity may remain. Staff may archive; only Owner may reactivate.
- Added a real Firestore Rules Emulator regression case for active-stock archive denial, Staff archive with retired-only equipment, Staff reactivation denial, and Owner reactivation approval. All four assertions executed successfully in the latest local Rules Emulator diagnostics (`exit=0`).
- The optimized Rules backend compiled executable size remains unmeasured. Source size, local AST proxies, and emulator passes do not prove Firebase's 256,000-byte production compiled executable limit.


### 5.1. Latest Local Gate Diagnostics — Corrected Run PASS (2026-11-28)

- The latest owner-run `npm run verify:phase3` used Git HEAD `67fb050d58d8889f3a7187e404b669bd256cb73a`, with a clean working tree.
- **ESLint:** `PASS` (`exit=0`).
- **Vitest:** `PASS` — `33/33` test files and `273/273` tests (`48.49s`); includes the corrected scope-audit expectations (`173` localized helpers, `201` total with `28` root).
- **Real Firestore Rules Emulator:** `PASS` (`exit=0`); all suite assertions completed, including Phase 3 payment/evidence/adjustment/reset and the inventory archive/reactivation regression assertions.
- **Production build:** `PASS` (`exit=0`); `4277` modules transformed in `14.54s`. Vite large-chunk warning remains non-fatal.
- **Overall:** `4/4` stages passed; log `logs/phase3/phase3-gates-2026-11-28T17-04-27-269Z.txt`.
- Current Rules source remains `209,123` LF-normalized UTF-8 bytes. These gates do **not** measure Firebase's production compiled executable size. That size remains **NOT MEASURED** and must be verified using the controlled Rules-only production deployment; do not run a full deployment.

### 5.2. Latest Compiled-Size Remediation & Verification Status (2026-11-28)

- Owner's Rules-only deployment compiled to **286,492 bytes** and Firebase rejected activation (`HTTP 400 INVALID_ARGUMENT`). CLI fallback POST then surfaced HTTP 409 because `cloud.firestore` release already existed. Candidate Ruleset: `d80a44bd-c404-47b3-8ecf-ed1a6b703767`. No successful production release activation was reported.
- New commit chain after the previously tested local gate:
  - `2a2200fd` — centralize manifest-scoped Factory Reset delete authorization.
  - `40f46e4e` — update scope-audit root-match baseline to `44` collection-level + `4` nested matches.
  - `88fc13e0` — add Emulator denial test for unlisted nested delete under a whitelisted collection.
  - `46d8e18c` — retain explicit null guard in `isFactoryResetLocked()`, preserving the behavior that a missing reset singleton is treated as unlocked.
- The central Factory Reset rule allowlists only the 25 top-level collections in `FACTORY_RESET_DELETION_MANIFEST`; four explicit nested subcollection delete rules remain. It does not use a recursive wildcard. Existing Staff delete predicates remain on the three special collections with ordinary delete behavior.
- Repeated auth/reset helper accesses were simplified, while positive document field checks remain fail-closed. The explicit null guard in `isFactoryResetLocked()` was restored intentionally.
- Added a Rules Emulator regression for `/bookings/reset_guard/unlistedSubcollection/unlisted_doc`; Owner deletion must return `403` even while reset is running.
### 5.3. Rejected Match-Local Helper Experiment & Rollback (2026-11-29)

- On Git HEAD 328480ebef73f0089429ed9d9fa848b8b334751e, the Owner reran npm run verify:phase3 with a clean working tree:
  - ESLint: PASS.
  - Vitest: FAIL — 32/33 test files and 272/273 tests passed. The only failure was src/features/public-availability/public-availability.test.jsx:363. Its source-contract regex expected allow read directly after match /bookings/{bookingId}; the temporary local helper copies inserted declarations before the allow statement.
  - Real Firestore Rules Emulator: PASS — all suite assertions completed, including Phase 3 payments, cash restrictions, evidence, adjustments, Factory Reset and identity linking.
  - Production build: PASS.
  - Overall verify:phase3: FAIL because Vitest exited 1.
- The subsequent Rules-only backend attempt created candidate Ruleset d0b0c7f3-eb84-4255-a8af-52b014a465eb. Compiled executable size was **325,142 bytes**, rejected with HTTP 400 INVALID_ARGUMENT. This is **38,875 bytes larger** than the prior 286,267-byte failure. The CLI fallback POST returned 409 ALREADY_EXISTS; it is not the primary failure.
- Conclusion: copying shared root helpers into multiple collection match scopes increased the backend compiled size and was rejected. This helper-localization experiment is rolled back; do not reuse it.
- Rollback commit ebf8ce8634d1337512fef89b255dd75c194fdecc restored firestore.rules to blob 355c269baeb30281423b81e4bedff92fb4a3fab8 (209,201 LF-normalized UTF-8 bytes) and retained the Factory Reset manifest-scoped delete hardening and explicit null guard in isFactoryResetLocked().
- Rollback commit 87b793f54516be8b5e7814a734b7c2a5a23cae7c restored src/lib/firestore/rules-scope-audit.test.js to the corresponding 28 root + 173 localized = 201 helper inventory, which also restores the public availability source-contract match layout.
- The Owner subsequently validated the rollback baseline at HEAD `a1f8a5878655d297b1b7fa8d97a6bb61dae737fe`: `npm run verify:phase3` passed **4/4** (lint PASS, 33/33 Vitest files and 273/273 tests PASS, real Firestore Rules Emulator PASS, production build PASS). Exact log: `logs/phase3/phase3-gates-2026-11-28T18-12-34-994Z.txt`. This gate predates the new helper-caching candidate described below.
- Current source candidate is now at HEAD `6a5724f8b11f3cc6a172a3a633a3e9e07980fef2`, with helper-caching changes in commits `a3098fd9e329ab5dd0240b4a18bd588037f1b7a0` and `6a5724f8b11f3cc6a172a3a633a3e9e07980fef2`. These latest changes have not yet been locally gated or measured by Firebase's production compiler. The previous 286,267-byte measurement belongs to the pre-optimization source; the candidate compiled size is **NOT MEASURED**.
- The last confirmed active production release remains `2ca8e80a-50ee-4a5d-8d6d-913d3c91cab9`.
- Hosting and Firestore indexes were successfully deployed by the earlier full deploy. Do not repeat a full firebase deploy.


---

## 5. Deployment History, Non-Executed Actions & Owner Next Step

- **Executed / Not Executed (strict boundaries preserved):**
  - A Rules-only attempt created candidate Ruleset `d80a44bd-c404-47b3-8ecf-ed1a6b703767` and failed at 286,492 compiled bytes (earlier attempt).
  - On 2026-11-28 at 17:40 UTC, the Owner ran a full `firebase deploy`: Firestore indexes deployed successfully and Hosting deployed 18 files successfully. Firestore Rules failed. The Rules PATCH at 17:45 UTC was rejected at **286,267 compiled bytes**; the CLI fallback POST returned `409 ALREADY_EXISTS`. Candidate Ruleset `63ad1405-9b1b-4b44-8298-433317866503` was created but not activated.
  - **No successful Firestore Rules release activation was reported.** The last confirmed active Ruleset remains `2ca8e80a-50ee-4a5d-8d6d-913d3c91cab9`. Hosting and indexes have changed from the full deploy; do not repeat a full deploy during this Rules remediation.
  - No production data backfill, no production `clientReservations` migration, and no Factory Reset execution against live data.
  - No merge into `main`, no PR opened, and no Phase 4 or Phase 5 code written.
- **Recommended Owner Action (current state):** The current candidate at HEAD `9cd18c810d317ab207c54bc937b739b36a76b9e6` has passed all 4 local Phase 3 gates. The next step is one controlled `firebase deploy --only firestore:rules --project studio37classic --debug` attempt to measure backend compiled executable size. Do not run full `firebase deploy`. If Firebase rejects compiled size, do not retry until another specific optimization is made and all four gates pass again. Keep Phase 4 blocked until the backend accepts the Rules release.


### 5.4. Rollback Revalidation & Helper-Caching Candidate (2026-11-29)

The rollback baseline was validated successfully at HEAD `a1f8a5878655d297b1b7fa8d97a6bb61dae737fe`:
- Lint: PASS.
- Vitest: 33/33 files, 273/273 tests PASS.
- Firestore Rules Emulator: PASS across all diagnostic suites.
- Production build: PASS; 4,277 modules transformed, with a non-fatal large-chunk warning (main JS chunk about 3.72 MB).
- Overall Phase 3 gate: **PASS 4/4**.

After that gate, the current branch received:
- `a3098fd9e329ab5dd0240b4a18bd588037f1b7a0`: local snapshot reuse in staff profile, client account/link, Factory Reset, and identity audit helpers.
- `6a5724f8b11f3cc6a172a3a633a3e9e07980fef2`: local reuse of the auth token/provider map in `hasEligibleClientToken()`.

These are source-level candidate optimizations only. They do not change match scopes or grant additional permissions by design, but must be verified by the Emulator on the latest HEAD. Firebase's compiled byte count has not been measured for this candidate. **Do not deploy until all 4 local gates pass on current HEAD.**


### 5.5. Helper-Caching Candidate Gate — PASS 4/4 (2026-11-29)

The Owner ran `npm run verify:phase3` against Git HEAD `9cd18c810d317ab207c54bc937b739b36a76b9e6`, with a clean working tree:
- ESLint: **PASS** (exit 0).
- Vitest: **PASS** — 33/33 test files, 273/273 tests.
- Firestore Rules Emulator: **PASS** — all diagnostic suites passed, including Staff Cash Desk, Client Cash restriction, payment evidence, adjustments, Factory Reset manifest/nested-path protections, and identity-link coverage.
- Production build: **PASS** — 4,277 modules transformed in 15.05s; known non-fatal large-chunk warning remains (main chunk about 3.72 MB, gzip about 1.005 MB).
- Overall: **PASS, 4/4**. Diagnostic log: `logs/phase3/phase3-gates-2026-11-28T19-17-11-179Z.txt`.
- This gate covers the helper-caching changes in commits `a3098fd9e329ab5dd0240b4a18bd588037f1b7a0` and `6a5724f8b11f3cc6a172a3a633a3e9e07980fef2`, because the tested HEAD includes both.
- Firebase production compiled executable size is still **NOT MEASURED** for this candidate. The historical 286,267-byte result is from the pre-optimization source.
- **Next action:** one controlled Rules-only attempt using `firebase deploy --only firestore:rules --project studio37classic --debug`. Do not run full `firebase deploy`; do not retry if the backend rejects compiled size without a further gated source change.


### 5.6. Latest Rules-only compiler result — REJECTED (2026-11-28)

The Owner ran the authorized Rules-only deployment command after the 4/4 gate:
`firebase deploy --only firestore:rules --project studio37classic --debug`.

Observed backend result:
- Ruleset created: `bb5ff8a0-69a7-4164-a436-a98468a816ab`.
- Release PATCH rejected with HTTP 400 `INVALID_ARGUMENT`: compiled executable **285,715 bytes**, while Firebase requires **strictly below 256,000 bytes**.
- CLI fallback POST returned HTTP 409 `ALREADY_EXISTS`; this is secondary to the failed 400 PATCH.
- Required reduction from this exact measurement: **at least 29,716 bytes** to reach 255,999.
- No successful Rules release activation is shown. The last separately confirmed active release remains `2ca8e80a-50ee-4a5d-8d6d-913d3c91cab9`.
- The helper-caching source changes produced only a **552-byte** improvement versus the previous measured 286,267-byte candidate. Do not repeat cache-only variations and do not redeploy this exact source.
- Rules source blob tested: `34a47c6a11c916e12af06eb596c3ded0ea3621d2`. The complete local gate passed 4/4 at HEAD `9cd18c810d317ab207c54bc937b739b36a76b9e6`; docs-only commits after that gate did not alter `firestore.rules`.
- **Next session:** investigate a materially different reduction of the expanded Rules expression tree. Keep the existing security invariants, match-scope/nested-path boundary, and all regression coverage. After a source change, rerun all 4 local Phase 3 gates; only then request one controlled Rules-only deploy to measure the backend executable. Never run full `firebase deploy` for this remediation.
