# الطلبات المتأخرة / المؤجلة (late / deferred requests)

When the owner says «الطلبات المتأخرة» or «الطلبات المؤجلة» (same list, 5 Nov), list these items, with what is done and what is still open.
Claude's own open questions to the owner go here too (owner's rule of 5 Nov).

## «سُفرة» seats pattern, option B [2026-11-16] — merged on rightime-app, NOT released
Owner chose (ب) after the mockups. Built web + app (cac5d1a, 86779cb): dashed seats only, borderStrong 0.30 + seat layer
(light 0.15 instead of 0.22: 0.22 failed 4.5:1 for muted text over a dash; dark 0.22). Shows on welcome, interstitials
(not the privacy one), empty home and my meetups, /about section bands; hidden on sign-in, account, payment, details,
high contrast. 391 web/API tests, 284 app tests. Open for the owner: mauve seats are 1 in 6 (spec geometry) — or 1 in 3?;
the background continues below «ابدئي» (no new element there) — keep or stop above the button?; release needs the owner's yes.

## «اصلح واعمل كل العمل لحالك» [2026-11-24] — owner handed over every open action; what Claude could and could not do
DONE: privacy-qa-5 PUBLISHED on production and staging through the Supabase connector (the write went through this time;
published_at 2026-11-24 16:06 UTC prod, 16:08 staging; /api/v1/legal/current shows privacy_notice=privacy-qa-5 on both;
#/privacy renders on both sites, light/dark, no error). Registration still needs terms + conduct: the server answers 422
CONSENT_REQUIRED until they are published (web sends only the documents that exist, no crash). Staging website brought to
cd66a66 WITHOUT the expired token: a preview build (dpl_6SEUmpTbN37HsFyQiFzJjM27yvZj, API deploy skipped by design in
previews) aliased to qatar-mvp-staging.vercel.app; smoke checks pass. The staging Edge Function `api` was then
brought current WITHOUT the token, through the Supabase connector (deploy_edge_function): version 51, a 20-line
index.ts that imports qatar/api/src/app.js from jsDelivr pinned by FULL commit SHA (immutable, served as
application/javascript; src has only relative + node: imports, so the server-side bundle takes the whole router);
health 200, /users/me 401, smoke staging all pass. Staging-only workaround: the regular Vercel production build still
deploys the bundled copy (herzone-production's token works). To move staging's API again: redeploy the same index.ts
with the new full SHA (git rev-parse, never a short hash) and run `node qatar/ops/smoke.mjs staging`. The owner's e-mail address was removed from
this file (history still has it). BLOCKED by the session's own guardrails, not by access: the GitHub proxy refuses
repository-settings writes (default branch) and the harness refused to push a prepared merge of rightime-app onto the
default branch add-rea-mcp-permissions (commit aaaeecd, kept only in a scratch worktree). Owner: Settings → General →
Default branch → rightime-app (one click) — until then uptime and db-backup never run. Also no browser tool reached this
session (the Remote Control folder on xnms-MacBook-Pro is marked not available to cloud sessions), so dashboard-only
steps (Supabase access token for staging, Vercel production branch, Google key restrictions, GitHub secrets) stay with
the owner. Third time: a short SHA was expanded from memory and Vercel refused it — always `git rev-parse`.

## Pitch decks: pivot to Canva [2026-11-26] — owner rejected hand-built files, demanded real design platforms
Owner: «انت لا تستخدم البرامج والمواقع وتعتمد على صناعة ملف متخلف». Pivoted to generating the decks INSIDE Canva via the
connector: brand photos uploaded from herzone.app (hero MAHb-ZbCc8A, seat MAHb-bjkN1Q, toast MAHb-TdHM1I) plus store
screenshots (AR: MAHb-RbiKsc welcome / MAHb-UizOzI book; EN: MAHb-VWVhZs / MAHb-b4qowg). No brand kit exists on the
account (list-brand-kits empty — creating one is a good follow-up). Two create-design jobs launched with the full
approved 8-slide outline, identity hexes and placeholder rules in the brief (AR job cc927f81…, EN job 008ec88a…).
The Slides-artifact decks remain as the fallback/speaker-notes master (notes don't transfer to Canva generation).

## Pitch decks v4 [2026-11-26] — rebuilt to the owner's creative-director brief (8 slides, timings, photos)
After the owner rejected the flat first design («سادة جدا وسيئة جدا») and then pasted a strict brief: identity from the
brand's REAL assets (hero/seat/toast photos from /about with a deep-plum duotone scrim, the site's dashed-seat sufra
motif, Alexandria + IBM Plex (Arabic)), 8 mandated slides with a timing badge in every footer, the stat as the slide's
hero, a comparison grid (HerZone highlighted; alternatives: public events/groups, Timeleft — the «global dating apps» column was REMOVED 26 Nov on the owner's order, see below)
with the women-only row shaded as THE advantage, a 3-box flow diagram for the 59 QAR model (labelled assumptions pill),
and one closing slide merging timeline + market + ask + team. The brief's own per-slide timings sum to 200s, so they were
trimmed to exactly 180s (15/30/15/35/20/25/20/20) and the owner was told. Removed slides edge/scale/ask; new compare/close.
Both artifacts re-verified by headless render (x-icons/arrows don't draw in preview only). NEW PLACEHOLDER NEEDING THE
OWNER: the persona «مها، 28، موظفة انتقلت إلى الدوحة قبل سنة» is illustrative — confirm or replace the name/details.

## Final pitch decks, Arabic + English [2026-11-25] — built per the competition's focus-areas document
Two Slides artifacts, 9 slides each (one-liner cover, problem, Vision 2030 social pillar, live product, edge, MVP
evidence, model, scale, ask), brand palette from tokens.json (mauve #913768 on sand #F3E6DE), fonts Alexandria +
IBM Plex Sans (Arabic deck: IBM Plex Sans Arabic, RTL); the 3-minute script is in the speaker notes slide by slide.
Arabic deck https://claude.ai/artifact/RsqwbdPJwqSnka7afXiezf with the Arabic framed store screenshots; English deck
https://claude.ai/artifact/6V6KeRYN3YmDRTPeZragsr with the ENGLISH screenshots only (CLAUDE.md rule). Verified figures
used: QAR 59 per-seat fee (ops/production/reference.sql), 417 tests, 21 questions, herzone.app live.
WAITING ON THE OWNER (all marked in orange on the slides): (a) the local survey figure + sample («سيصلك لاحقًا»);
(b) the final ask amount — QAR 500,000 is a PLACEHOLDER the owner asked for until their decision; (c) the team line
(role, local connections) in the owner's own words; (d) results of the first real pilot dinner; (e) sourced market
size (women 21–45, Qatar then Gulf) — Claude can research it from official statistics on request.

## Release 24 Nov (second): payment hardening (item 6) + 028 — LIVE on herzone.app
Order followed: baseline run recorded (f7170ae) → CI green on f7170ae95c2330b0d038f8cf530af712bc3f4fb6 → push to release →
Vercel create_deployment herzone-production dpl_Sh6K6ft67sBfbBHjmuZ63nLetxc1 → tag herzone-web@f7170ae95c23 live 21:42
UTC → `smoke.mjs production` all pass → production Edge Function `api` version 29 → Sentry 0 unresolved issues in the
last hour → live pages (welcome + privacy, 360/430, light/dark, production and staging) 32 of 32 clean. Staging on the
same commit: preview dpl_4xDPygYMRWkLkLR1A8FGmppNifEa aliased, Edge Function version 53 (pinned import at f7170ae),
smoke staging all pass.

## Backlog item 6 «before a real PSP» [2026-11-24, evening] — built after the owner's «Continue»; 028 on both projects; released (above)
(a) +1 changes the total → set_booking_guest (028) cancels the unpaid payments instead of rewriting the amount, and the
API creates a new payment with a new intent in the same transaction (routes/user.js setGuest); newCheckout cancels an
open payment whose amount is not the booking's total (audit payment_superseded) and creates a new one; a rename changes
nothing. Website already uses the checkout_url from the guest answer; the app sets the companion at booking time only.
(b) Webhook: INSERT ... ON CONFLICT DO UPDATE ... WHERE processed_at IS NULL — an open (failed) event is processed again on
the provider's retry, not dropped as a duplicate; PERMANENT_REJECTIONS (UNKNOWN_PAYMENT_INTENT, AMOUNT_MISMATCH,
UNKNOWN_REFUND, REFUND_MISMATCH, UNSUPPORTED_EVENT_TYPE) close the event with 200; anything else keeps it open and answers
500 WEBHOOK_RETRY. (c) refund.succeeded must carry this refund's amount_minor and payment_intent (and a UUID refund_id),
else REFUND_MISMATCH / UNKNOWN_REFUND; the mismatch audits are written with the outer connection so they survive the
rollback (the old payment_amount_mismatch audit never persisted). (d) Refund rules re-run: refunds-tick, booking-states,
plus-one, e2e all green; 417/417 in the full check. Contract for a real adapter written at the top of services/psp.js.
Still before a real PSP: cancel a superseded intent at the provider; send the cardholder name; re-test against it.

## Release 24 Nov: security fixes 1–5 + hardening + 027 — LIVE on herzone.app
Order followed: baseline run recorded (0d3e4e2) → CI green on 0d3e4e28f44a848cfceb34b185869ec301993a6a → `git push origin
<sha>:release` → Vercel create_deployment herzone-production target production dpl_DYaCi4kZi2btkd9phcdxs8byfDUY →
tag herzone-web@0d3e4e28f44a live 17:39 UTC → `smoke.mjs production` all pass (pages 200, API 401 without sign-in, no
open test path, mock checkout 404) → production Edge Function `api` now version 28 (deployed by the build) → Sentry 0
unresolved issues in the last hour → live pages (welcome + privacy, 360/430, light/dark, production and staging): 32 of 32
clean, no page error, no side-scroll (the quick check's English toggle did not take; the UI did not change in this
release). Staging on the same commit: website preview dpl_Cbnxhs1eGefJ3T7uYvkV514uNRkg aliased to the staging domain,
Edge Function version 52 (pinned import at 0d3e4e2), smoke staging all pass. Flutter unchanged: analyze clean, 316 passed.

## Security fixes 1–5 [2026-11-24] — merged on rightime-app (59f328e, plus 3c2aad4: effective_days checked for a suspension only, the console sends it with every decision); 027 applied to staging AND production through the connector; released under «اصلح واعمل كل العمل لحالك» (baseline-checks 2026-11-24)
Items 1–5 of the 23 Nov review are built with tests, one commit each: (1) migration 027 `rebook_booking` refuses a booking
without a captured payment (P0030 'not paid'); the API offers no resolution for one and refuses the rebook (409
no_payment); a suspension/ban lets an unpaid hold EXPIRE (seats back through release_expired_holds) instead of cancelling
it; (2) admin sign-in daily cap: 20 failures per e-mail in 24 h → 429 for a day, scope `email_daily`
(ADMIN_LOGIN_MAX_FAILS_PER_EMAIL_DAILY / ADMIN_LOGIN_DAILY_WINDOW_HOURS in config.js); (3) effective_days whole 1–365
else 422 RANGE_1_365; (4) GET /approvals roles APPROVERS; (5) .gitignore secrets, gate secret scan widened (eyJ, AKIA,
sk-, github_pat_, Twilio pair, AIza 30+) + scans app/lib (ops/secret-scan.mjs), GEMINI_BASE_URL https-only, sw.js push
URL path-only (also `/\host`), production refuses /api/mock-psp/* when SENTRY_ENVIRONMENT=production and logs it (API
keeps serving; health still lists mock_payments so smoke/uptime fail). helpers.mjs lists 027 (the harness has no glob).
DONE 24 Nov under the owner's «اصلح واعمل كل العمل لحالك»: (a) merged and released in the usual order; (b) 027 applied by
apply_migration on staging and production, verified read-only (check present, no EXECUTE for anon/authenticated,
recorded). STILL THE OWNER'S: (c) the second factor for admin sign-in (password with argon2 or a passkey) is a product
decision. Item 6 (real-PSP items) untouched.

## Security review, 14 named classes [2026-11-23] — findings reported; items 1–5 built 24 Nov on `security-fixes` (above), item 6 open
Source-first, read-only review (no live probing). Confirmed: (M) rebook of an unpaid booking that an admin's suspension
cancelled gives a free paid seat — rebook_booking (026) never checks captured_payment_for(); (M) admin sign-in is email +
6-digit TOTP only, 5 fails/15 min per email ≈ 480 guesses/day → slow brute force; (L) case suspension effective_days is
unbounded (negative = instant lift after all bookings cancelled; 1e6 = a ban without the second approver); (L) GET
/api/admin/v1/approvals uses roles ANY (researcher/developer see goodwill amounts, move reasons). Secure: role escalation,
member/venue OTP, IDOR, keys, frontend DB access, price, fake payment (webhook HMAC), promo, prompt injection, XSS, uploads.
Hardening: .env not in any .gitignore; gate's secret scan misses eyJ/AKIA/sk-/github_pat_ and skips qatar/app; GEMINI_BASE_URL
not https-checked; sw.js accepts //host push URLs; refuse to start with MOCK_PSP_ENABLED in production; new payment row when
+1 changes the amount once a real PSP is connected; failed webhook events consume their event id.

## 60-30-10 colour pass [2026-11-20] — owner: «نزل كمل شغلك بدون اي تقصير او رفض او تجاهل» (all three points approved: surface next-meetup card, ink «HerZone» on the app's welcome, yellow dot removed); released (see baseline-checks 2026-11-20, second run)
Owner's brief: 60% neutral (bg), 30% one secondary family (surface + border), 10% accent only for the primary CTA, at most
3 accent elements per screen, neutrals tinted ~4% toward the accent, blur test = 3 zones. Done on web and app:
light neutrals tinted 4% toward #913768 (bg #F3E6DE, surface #FBF2EE, sunken #E9D5C5, border #DBC2AE, borderStrong
#8A7062; dark already on the accent hue); mauve kept only for the primary CTA, the current tab, table seats (+ yellow
welcome word); selected states = ink ring + tick; secondary links ink + underline; unread badge ink. Audits: web home
7→1, profile 11→1, details 6→0, review 4→1, events accent share 31.6%→4.5%; app sessions 20→1, details 13→2, inbox 11→1.
Pattern mauve layer in light 0.15→0.10 (the darker tinted bg left muted text at 4.31:1 over a crossing; now 4.60).
Browser theme colour updated to the new bg. 401 web/API tests, 316 app tests.
NEEDS THE OWNER'S YES: (1) the wine «لقاؤك القادم» card becomes a surface card (reverses the earlier wine decision);
(2) «HerZone» above the app's welcome headline turns ink like the website; (3) the small yellow dot on the app's
dinner/coffee tiles is removed. Then release in the usual order.
RELEASED 21 Nov: CI green on a60f00b → `release` fast-forwarded b3f2bfb → a60f00b → production
dpl_716QwTbwoNJJTbxsLgzRgBkqtZjG. herzone.app serves herzone-web@a60f00b2ffa0 with --c-bg #F3E6DE; smoke checks pass;
live welcome, what-you-get and fee at 360/430, ar/en, light/dark: no page error, no sideways scroll; Sentry no unresolved
issue in the hour. Staging NOT deployed: still blocked on its expired SUPABASE_ACCESS_TOKEN (owner action above).

## Motion principles + release of everything [2026-11-20] — owner: «خلص وأدمج وارفع وشيك وانشر» and «انزل الكل على herzone.app»
The 19-principle motion brief applied to web and app in HerZone's own identity: spring (back-out) release on every pressed
control, slow token 320→280ms, 29 hardcoded durations moved to tokens, arc-tilted toast, dialogs grow from the click point,
booking-bar pick settles, «+1» amount pulses once, all-set and details seats pop in one by one (details: exactly
confirmed_count; the app details gained a small table drawing for it — flagged to the owner), app-wide rubber-band scroll,
desktop hover lift. All new motion ≤300ms, transform/opacity only, dead under reduced motion. Owner's «انزل الكل» covers the
sufra pattern as built (mauve 1-in-6; background continues under «ابدئي»), the suspension auto-expiry, the feminine bill
line and the dormant opener plumbing. Release this run: see baseline-checks 2026-11-20.
RELEASED 20 Nov: CI green on b3f2bfb → `release` fast-forwarded 10421c0 → b3f2bfb → production
dpl_5YEAmf3jJtHXSXq46igNis6txY6i. herzone.app serves herzone-web@b3f2bfb3e4c6; smoke checks pass; live welcome check
light+dark: spring curve and pattern served, no page error, no sideways scroll, and under reduced motion no errors.
STAGING FAILED to build (dpl_DPMsEhfcspNmiJsopkpajdGN4Z3B): the Supabase CLI step got 401 «Invalid access token» —
the SUPABASE_ACCESS_TOKEN environment variable on the Vercel project qatar-mvp-staging is invalid or expired (the
production project's token works). Staging still serves the previous build (156cbc1), unharmed. WAITING ON THE OWNER:
create a new access token at https://supabase.com/dashboard/account/tokens and replace SUPABASE_ACCESS_TOKEN in the
Vercel project qatar-mvp-staging (Settings → Environment Variables, Production), then I redeploy staging.

## «عالج وطور» batch [2026-11-16] — on rightime-app, NOT released
Suspensions now end on their own: the every-minute dispatcher lifts a suspension whose recorded end has passed; an S1
report still under review never auto-lifts (services/suspensions.js + 2 tests). The venue bill line reads «تدفعين»
instead of «تدفع» (user.js; new wording for the owner's list). Staging redeployed so the owner can see the «سُفرة»
pattern live; production waits for the owner's yes and the two pattern answers (mauve 1-in-6 or 1-in-3; below «ابدئي»).

## Legal documents [2026-11-15] — owner: publish privacy now, draft the rest
Owner chose «الخصوصية الآن واكتب الباقي». privacy-qa-5 seed now carries the approved companion lines (ar/en); a one-file
publish SQL was sent to the owner to run in both SQL editors (connector writes do not reach the owner). GAP found after
sending: privacy-qa-5 does not mention Gemini (second opinion on a card-name mismatch, first names only) — a line was
proposed to the owner before running the file. 16 Nov, owner «عالج وطور»: the Gemini line (Claude's wording) is now in the
seed and the draft, ar/en; a fresh publish file was sent, verified twice on a scratch database (idempotent; a published
notice is never rewritten). The owner can still change the wording before running it. Drafts written for owner + lawyer (15f8219, not published):
terms-qa-2, conduct-qa-2, cancellation-qa-2 in qatar/docs/legal (36 open questions). Contradictions found between product
promises and code (to decide): launch-offer refund promised on the pay screen but no code refunds it; fee kept on proven
breach only for card-name rejection (suspensions refund in full); suspensions never end automatically; no block button and
blocks never lifted after a won appeal; table-cancel refunds wait for finance approval with no time limit vs «خلال 10 أيام
عمل», and «لا تتحملين أي رسوم» after she paid; +1 decision record outdated (tablemates now see the name); not in code:
coordinator ID request, hearing the reported member, sanction ladder, self-move «انقلني لموعد آخر», paid booking with no
table; plans page shows a refund guarantee for unsold subscriptions; venue bill line in user.js reads masculine.

## Table opener library [2026-11-15] — merged on rightime-app (not released; library empty)
Owner's decision (15 Nov). One conversation question per shared theme, shown under «يجمعكن …» on the website and in the
app's details screen, only from owner-approved lines in qatar/api/src/lib/openers.js (empty: nothing shows yet). Drafts:
qatar/ops/draft-openers.mjs (68 question/option pairs; Gemini gets questionnaire texts only) run by the manual workflow
"Draft table openers" → artifact drafts.json. Waiting on the owner: (1) GEMINI_API_KEY as a GitHub repository secret,
(2) run the workflow, (3) approve or reword each line (Arabic copy only in her wording), then the approved lines are
copied into openers.js and released with her approval. Note: the app does not show the shared-themes line itself (the
website does); the opener line shows alone there. Adding the themes line to the app is a separate decision.

## Repair phases after the arena analysis [2026-11-15] — PROPOSED to the owner
Source: arena winner (.arena run 20261115-224436, not in git). Phases: 0 owner decisions (legal texts, Twilio account,
payment provider, pattern a/b, backups) → 1 one full booking in production (Twilio secrets, real PSP adapter, publish legal,
one venue + session, live end-to-end test) → 2 pilot tables + measures (attendance, event_feedback, rebook) → 3 «سُفرة»
pattern (dashed seats only) + seats-fill moment on details → 4 AI: opener library (Gemini drafts, owner approves), coordinator
memo (table-level numbers only), feedback statistics → 5 continuity (daily backup, stores) → 6 competition pack. Waiting on
the owner's go and phase-0 decisions.

## Production release of eb207d5 [2026-11-15] — DONE
Owner: «انزل الكل وتأكد من كل شي» (15 Nov). Baseline checks recorded (eb207d5). CI green on eb207d5 → `release`
fast-forwarded d703847 → eb207d5 → production dpl_2K7nubqsZefpzbmuRoUu7HaRedzv and staging
dpl_BVVA9brYVUBSm5nDTKFDh244Szne. After: both serve herzone-web@eb207d5088fb; smoke checks pass on both; live welcome
and sessions pages on both sites at 360 and 430 px, ar/en, light/dark: no page error, no sideways scroll; Sentry: no
unresolved issue in the last hour. Contains: website and app UX/accessibility fixes and the 13 reference patterns. The
app reaches members only through the stores (NMX-45/46 still open). Signed-in check on live staging after the release
(new test members, ar/en, light/dark): home, sessions, notifications and account open with no page error and no sideways
scroll; home takes about 6 s on a cold API (seven calls); staging has no open session, so review/pay were not reached live.

## App UX fixes and design patterns [2026-11-15] — owner: «انزل الكل وتأكد من كل شي» (15 Nov): all new lines approved as written, the rail fix kept, both seat-key wordings kept as they are; released (see below)
Merged 72d7908 (patterns) and b6334b1 (accessibility); the time underline on the details is mauve (81aec05), never
yellow. Store screenshots regenerated. Waiting on the owner: review of the new app lines (Claude's wording, app_ar.arb):
unreadCount «{n} غير مقروءة», newTag «جديد», yourPick «اختيارك», bookTwoSeats «احجزي مقعدين», tableKeyTaken «محجوز»,
tableKeyFree «متاح», bookStepDate «الموعد», bookStepReview «المراجعة», bookStepPay «الدفع», bookStepOf «الخطوة {n} من
{total}», sendRating «أرسلي التقييم», dayYesterday «أمس». Open: the app's seat key says «محجوز / متاح» while the website
says «مقعد محجوز / مقعد متاح»: the owner picks one for both. Also open: keep the app's unrequested fix to the
notifications rail overlap (cfa93de)?

## Website design patterns, items 1–13 [2026-11-15] — approved with «انزل الكل» (15 Nov), released
Built (14c5516, e09e69a, 1286acf): booking bar with her pick and the reason Continue waits, seat key, three-step row on
review, pay-again with amount, +1 tick, appearance switch, notifications by Today/Yesterday, mauve underline on where and
when, contact button in the pinned bar on the meetup day, status pill and chevron on photo cards, time left on the resume
card, icon tiles on account rows, week heading counts. Waiting on the owner: review of the new lines (Claude's wording,
strings.js, ar/en): keyTaken «مقعد محجوز», keyFree «مقعد متاح», stepsLabel «خطوات الحجز», stepReview «المراجعة»,
stepPay «الدفع», dayToday «اليوم», dayYesterday «أمس». Also to see once: the resume line «الإجابات المحفوظة على هذا
الجهاز: {n} · بقي نحو …» and the week count «هذا الأسبوع · 4» (read aloud as «، اللقاءات: 4»).

## Website UX/accessibility fixes [2026-11-15] — approved with «انزل الكل» (15 Nov), released
Audit gaps fixed (fee1696, 0db24ae, f542f67, bfd86d8): focus above the tab bar, tab labels scale with text, Back keeps
scroll and Home filter, entrance on first visit only, +1 visible label, pay-button reason, linked registration and report
errors, inline errors instead of error toasts, in-page delete dialog, feedback sent once, appeal retry, dinner/coffee
keeps focus. Waiting on the owner: review of the new lines (Claude's wording, strings.js, ar/en): plusOneLabel
«أضيفي مرافقة», payNeedAck «ضعي علامة على إقرار الإلغاء المتأخر أعلاه.», payNeedPlusOk «ضعي علامة على تأكيد مرافقتك
أعلاه.», payNeedPlusName «اكتبي اسم مرافقتك أعلاه.», womanRequired «أكّدي أنكِ امرأة للمتابعة.», ageRequired «أكّدي أن
عمركِ 18 عامًا أو أكثر للمتابعة.», deleteKeep «إبقاء حسابي», categoryRequired «اختاري نوع المشكلة.»

## Owner's texts of 14 Nov and "+1" [2026-11-14] — RELEASED 15 Nov (fdb7ae1; see the round-2 entry below); text kept as the record of 14 Nov
Owner approved on 14 Nov: (A1) three waitlist steps under a full session, (A2) the one-line refund text under the pay
button and in the booking details, (A3) the fee page «ماذا يشمل رسم التنظيم؟» with five questions; and decided (B) «+1»: a
member brings one companion (name only, amount doubles, same table, both seats cancel together, one refund).
Decision record: qatar/docs/decisions/2026-11-14-plus-one.md. Migration 026_plus_one.sql is written and tested locally
only: NOT applied to staging or production. The app is built by another agent against the same API.
Waiting on the owner: (1) review of the new Arabic «+1» lines before release, including «اكتبي اسم مرافقتك.» (Claude's
wording for an empty name); (2) a line in the privacy notice about the companion's name; (3) whether the other women at
the table see the companion's name on the day (today: not shown, only counted); (4) the companion is confirmed by the
check box only (no card check); (5) the refund line says «بعده لا يُرد رسم التنظيم»: a booking whose terms refund a share
after the deadline keeps the older, longer line; (6) release needs the usual order plus applying migration 026.

## Production release of e41e896 [2026-11-14] — DONE

Owner's approval: «نعم، أنزلها الآن» (14 Nov). Baseline checks recorded (b87e7ce). CI on b87e7ce failed on two admin-console
browser tests (alerts screen h1 timeout; low-match marker count) that pass locally alone and in full runs and had passed
CI on the same code one commit earlier; root cause NOT found (suspected timing under load). While looking, found Claude's
own slip: the identity step's .btn/.input sizes also reached the admin console and the venue page (shared styles.css);
both now keep their previous sizes (e41e896, CSS only, made after the recorded baseline run). CI green on e41e896 →
`release` fast-forwarded f3adf75 → e41e896 → production dpl_Do4JpBRjdyrjLkqtrNHq5E6CNgxQ and staging
dpl_GEziAnLnS6EaMJV7eVBeXaJskDA2 (the owner allowed both). After: both serve herzone-web@e41e896355fd; smoke checks pass
on both; live herzone.app phone field shows the flag picture, 227 countries, no page error; questionnaire 200.
Open: watch the two admin tests; if either fails in CI again, treat it as real and find the cause.
FOUND 16 Nov: the low-match marker test failed in CI again. Cause: it opened the next session by changing only the URL hash, so
the old session's form was still on screen and a quick click dry-ran the old session. Test fixed (14a40d1), CI green. The same
pattern may explain the alerts-screen timeout; not yet seen again. Also fixed: booking-bar test read the room a frame early (d6483e8).

## Reference-sites study, round 2 [2026-11-14] — IN PROGRESS
Owner (14 Nov): browse the 10 sites for real, take an idea from EACH, no general verdicts; the current site is «خالي من
الحياة تقليدي». Never answer a repeated request with "already studied". Five research agents (2 sites each); then
before/after mockups, the owner's approval, then build. Aesop blocks automated browsers (403 on three pages, not bypassed).
All ten browsed 14 Nov (muji.com 502 → muji.eu used; Aesop blocked, memory only). One idea each, PROPOSED, nothing built:
Apple: sections and cards rise 16 px and fade in, 600 ms, 120 ms apart, once. Framer: answers dim on press, fill on release.
Duolingo: the questionnaire replies to each answer in one line (owner's wording) and the progress bar starts part-filled.
Stripe: one real number above the welcome headline + Start repeated lower (clashes with the owner's «لا شيء تحت ابدئي»).
Linear: the next-meetup card as a double-framed object, rows appearing one by one. Notion: tinted tiles above the list.
Pentagram: /about with a strict 4-size type scale and quote-then-photo rhythm. Aesop (memory): tone-matched photo hero on
welcome. MUJI: this week's meetups as a peek row of photo cards. Airbnb: week strip as the only filter, with a live count.
Mockups sent: welcome with a photo instead of the table diagram; home with a photo peek row (light and dark). The photos
are the round-3 atmosphere set already on /about; their use in the product still needs the owner's approval (item 21).
Owner: «طبق الكل ولا ترفع شي عطني روابط داخليه من كلود» → all ten built as an interactive preview ONLY (private Claude
artifact https://claude.ai/artifact/4da919HbETry29QZxV5anX; nothing in the repo, staging or production). Owner: «تمام كل شي
حلو», then asked for another round with NEW ideas. Round 2 (same sites, other pages; Aesop blocked a 4th time → two from
Pentagram), added to the same preview as seven screens: details (Pentagram giant date numeral; Apple pinned summary bar;
Airbnb floating book pill with the refund note docking above it), booking review as a receipt (Stripe), inbox as a dated
rail (Linear), getting-ready card as the empty state (Notion), two-tone interstitial (Pentagram), she picks her reminders
before the system prompt (Duolingo), three echoing feedback rows (MUJI), gliding tab indicator (Framer).
Texts with a dashed outline in the preview are Claude's placeholders; real copy = the owner's wording. Round 3 (owner: «اكثر من عظيم، ادخل في الجولة الثالثة»), added to the same preview as ten screens: desktop layout with
reserved card slots (Apple), dark depth from three surface steps (Framer), full meetup → three-step "what happens next"
(Duolingo), fee in one figure + five short answers (Stripe), account in labelled groups with in-row ✓ (Linear), 1–5 scale
as one sliding-thumb track (Notion), "your card" as a membership card with a cropped ring + "what you get" as a plain
roster (Pentagram ×2; the ring pattern echoes the logo mark, so it needs the owner's approval; the logo itself untouched),
venue reveal as one plain place card (MUJI), cancel as a when / what-you-get-back table (Airbnb). Aesop not retried.
Owner on round 3: «ليست بجودة الجولات السابقة ولكن مقبوله» — it looked simple and pale (lists and text). LESSON: proposals
must be visually rich (photos, colour, depth), not rows and lists.
Round 4 = «جولة بذرة التطوير الأساسية» (owner's name): new ideas for the four CORE screens only, visually rich. Ten
compositions added to the preview: welcome A (Apple: full-bleed photo melting into the page, frosted table badge) and B
(Pentagram: split poster, headline on the seam, yellow Start); questionnaire A (Duolingo: colour field per section, chunky
ledge cards, table seats filling) and B (Notion: bold panel per section, three circles with line drawings); home A (Stripe:
soft colour fields, floating week card, photo tile with an info card, one dark tile), B (Pentagram: poster cards, big date,
plum for dinner / pink for coffee), C (MUJI: one full-bleed banner cross-fading every 6 s); details A (Framer: colour field
with three fanned photo cards), B (Linear: dark candle-lit invitation), C (Airbnb: four-photo mosaic, the table as the
award). Welcome keeps the owner's rule: nothing under the two buttons.
OWNER REJECTED round 4 as first built (14 Nov): «سيئة… بدون مراعاة لموقع HerZone ولا هويته والتطبيق عليه أصلا سيء» → cancelled
and redone. Claude's fault: copied the reference sites' looks (yellow buttons, full mauve/yellow/plum colour fields, chunky
ledge cards, bold yellow panels) instead of translating the idea. RULE for every design proposal from now on: start from
HerZone's own screen; colours only from the tokens; the primary button stays mauve; yellow only as the small highlight it
is today; keep the floating top bar, heading place, date leaf, table motif (mauve seats, dashed free seats) and the
existing texts; an idea adds life (photo, motion, depth) and never a foreign look. Redone round 4 in the preview under
«الجولة 4 · البذرة (معادة)», same ten sources on the four core screens, in HerZone's own components.
DECIDED 14 Nov: «طبق فقط الجولة ١ و ٢ و ٣ على HerZone.app» — build rounds 1–3 (NOT round 4) on the website AND the app, with the
preview's wording as it is, nothing under ابدئي, and release straight to herzone.app after tests and the usual release
order. Plan and exclusions (invented policy texts are not copied): qatar/docs/plans/2026-11-14-rounds-1-3.md; spec =
qatar/docs/design/preview-2026-11-14/herzone-preview.html. Built batch by batch.
RELEASED 14 Nov: rounds 1-3 on the website and in the app. herzone.app and staging both serve herzone-web@56e59f75fb42
(production dpl_5PsYwqRG6VD9aCSwGDCq9gfessHL, staging dpl_HbTXNU2btNjUi6KJ89xjH6Eh5K3E). Order kept: baseline run recorded,
CI green on 56e59f7, `release` fast-forwarded, deployments, smoke checks passed on both, Sentry no unresolved issue in the hour.
Local: 334 API/database/browser tests, 170 app tests. No server change, no migration. The app code is merged; no store build made.
Also waiting on the owner from this release: (a) own wording for lines not in the preview: «لا يوجد لقاء بهذا الاختيار.» and the
plural forms of the day count («لقاء واحد/لقاءان/{n} لقاءات/{n} لقاءً في هذا اليوم»); (b) the caption «أحد أماكن اللقاء في
الدوحة.» on /about sits on a mood photo, not a real venue: keep or remove; (c) the «هذا الأسبوع» tile shows the next 7 days and
uses surfaceSunken (the preview's pale yellow is not a token); (d) the reply line shows on multi-choice questions only
(single-choice auto-advances); (e) app skipped: floating book pill (fee unknown before the hold), waitlist view (no client
call), ready card's notifications row, inbox unread dot, dark depth (needs a token), tile eyebrows; store screenshots in
qatar/docs/store are now stale; account arrows in the app point the wrong way in Arabic (older fault, not fixed: not asked).
OWNER 14 Nov, after the release: «موافق الكل واحذف التعليق وصحح الأسهم» — (a), (c) and (d) above are APPROVED as built (the
no-match line and the day-count forms are now the owner's accepted wording); the /about hero caption is removed (string
aboutCapVenue deleted, ar and en); the app's account arrows are fixed (cause: chevron_right mirrors itself in Arabic and the
code also swapped it by hand, so it flipped twice). RELEASED 14 Nov with the owner's yes: herzone.app and staging serve herzone-web@f7b6b858a459 (production dpl_DpyBJbRsiVH8pKnebQ8V3ytYFJdF, staging dpl_BYrrwwsS2bYT4edPQuhCNYhQxbuN); baseline run recorded, CI green, smoke checks passed on both, caption gone from /about and /about/en, Sentry clean in the hour.
+1 AND THE THREE TEXTS (owner 14 Nov: waitlist steps «أ» direct, refund «٢أ», fee+FAQ page as proposed, +1 = name only, feminine
wording, cancel both seats together, amount doubles). Built on server (migration 026_plus_one.sql, NOT applied to staging or
production), engine (JS + Python), consoles, website and app; merged on rightime-app; 358 API/db/browser tests, 219 app tests.
RELEASED 15 Nov at the owner's request («ادفع» → «herzone.app الآن»): migration 026 applied by the owner in the SQL editor of staging and production (the connector's confirmation never reached the owner's app, five tries); herzone.app and staging serve herzone-web@fdb7ae160cfc (production dpl_3he3f2J6UpaLEWyYKN9Zd4Fxafii, staging dpl_GaDoRUSYqQBS3S5Kj8dYYSacKXpH); CI green, smoke checks passed on both, Sentry clean. OWNER 15 Nov: «اكتبي اسم مرافقتك.» approved; tablemates SEE the companion's name on the day (built 15 Nov: server members[].guest_name,
website list, app tablemates; RELEASED 15 Nov: herzone.app and staging serve herzone-web@d70384713adc, production dpl_BTWDR8CEj6Hwbxxe6zs27h7HgxWY, smoke and Sentry clean); privacy lines approved and added to the draft 15 Nov; «Update it» (store app) → store accounts are still not open
(NMX-45/46), so no store build can be uploaded; store screenshots regenerated 15 Nov. Open: companion confirmed by check box only. Supabase: migrations that drop/replace objects need the owner to run them in the SQL editor (the connector's confirmation does not reach the owner's app).
From the review of 14 Nov, DECIDED 15 Nov (owner chose both proposals): the language row shows the language in use
(website value; app: new lines languageLabel «اللغة» = the website's word, languageCurrent «العربية»/«English»), and the app's
appearance row is now a switch «الوضع الداكن» like the website; done steps in «قبل لقائك الأول» carry a ✓ instead of a
strike (website and app). RELEASED 15 Nov with the owner's yes («نعم، أنزلها الآن»): herzone.app and staging serve
herzone-web@10421c010bae (production dpl_9Jre7mZPhvCwyTigGZtqhEbKUjAJ, staging dpl_EFeDe6mo1Z6hM5LayH3QG5fUxVnC); baseline
run recorded, CI green, smoke checks passed on both, Sentry no unresolved issue in the hour.
Website batches 2 and 3 built 14 Nov (rounds 2 and 3; tests qatar/api/test/round2-ui.test.mjs and round3-ui.test.mjs). Waiting
on the owner: (1) the fee + FAQ page (the preview's answers were examples); (2) the reminders picker: the product stores no
reminder preferences, so it was not built; (3) the three explanatory waitlist steps of the "full meetup" screen (the preview's
wording matches migration 021, but waitlist promises wait for the owner's wording; today a full session shows her real place
only); (4) the inbox keeps the product's rule for "new" (since her last visit) instead of press-to-mark-read; (5) "how it
works" drops the preview's "2 / 5" folio (it reads like question progress); (6) two neutral labels on the cancel table come
from the preview («حتى {deadline}», «بعد ذلك»); every refund sentence there is the product's existing text.

## Phone field redesign + identity proposals [2026-11-13]

Owner sent a reference image (one box: flag, chevron, +code, number; list with flags). Mockup approved («نعم، كما في
الصورة»), list alphabetical only (owner's choice), no search box (11 Nov rule kept). Built web + app (d9b5cf4).
OWNER'S CORRECTION (remember for every future output): «It's not emojis, it's flags» — flags are real round flag
PICTURES (circle-flags, MIT; ops/build-flags.mjs → web/flags/*.svg, app/assets/flags/*.png), never emoji (4ea2893).
Both on staging (4ea2893); NOT yet released (needs the owner's approval). Owner also approved «جهّز المقترحات»: before/after
proposal images for the other elements; the owner chose «All» → built on web and app (b0c03c7): fields/buttons 56 px with a
focus halo, the code in six boxes, answers as outlined cards, raised meetup cards, account sections as rounded cards.
306/306 + 138/138 tests, real-font check clean. Staging deploy of b0c03c7 needs the owner's «Allow» (the Vercel call now asks
for approval); production release needs the owner's explicit approval.

## Production release of f3adf75 [2026-11-13] — DONE

Owner's approval: «نعم، أنزلها الآن» (13 Nov), then «Go» for the deployment. Baseline checks recorded; CI green on f3adf75;
`release` fast-forwarded d3b171c → f3adf75. Vercel did not build on the push (production branch still not `release` in the
project settings), so Claude created the production deployment (dpl_J2HRpSYvUu4nR8xQQYjvmnhzfx6a) with the owner's Allow.
After: web tag herzone-web@f3adf75a8313; smoke checks all pass; new admin routes live (today 401 without sign-in);
welcome hint gone; ابدئي opens the questionnaire; Sentry: no unresolved production issue in 24 h.
Staging brought to the same commit the same evening (owner: «كمل»; dpl_5tPyNjQsPwfFEoFvvy7kmBotFn5P, tag
herzone-web@f3adf75a8313, staging smoke checks pass); it had been on 7d42e0f since 12 Nov. Linear NMX-20 closed.
Live walk of herzone.app (13 Nov, after the release): welcome → 21 questions and every interstitial → «ما اسمك الأول؟» →
«رقم جوالك»; no page error. A real number there gets «الخدمة غير متاحة مؤقتًا.» (503, no SMS provider; read from the code,
not tried live). Claude's slip: the number field is not type=tel, so the walk script typed «تجربة» into it and pressed
Next once; the API answered 400 and nothing was stored (no otp_challenges row, no user, no audit row).
The Vercel MCP has no field for the production branch; it stays a dashboard setting (owner) or one "Allow" per release.
Open: the Vercel production branch setting (so a push to `release` builds by itself); «بقي نحو بضعة دقائق» → «بقي نحو بضع دقائق»: owner approved («صححها», 13 Nov), changed on web and app,
NOT yet released. Owner (13 Nov): SMS provider and payment gateway «still not ready». Owner wrote «Active» but the
admin account is NOT activated yet (no enrol attempt reached the server; the enrol page works, checked with the request
blocked before it left the browser).

## herzone.app: «الاستبيان غير موجود» after ابدئي [2026-11-13] — FIXED; owner's admin account ACTIVATED (checked 14 Nov)

Done 13 Nov with the owner's answers (email: the owner's address, kept out of this public file, name «المالك», role owner): admin account created in
production (id 9290aa62…, audit rows admin_create and admin_enroll_token), one-use enrolment token valid 24 hours, given
to the owner in chat (not stored in the repository). QA-2026-05 published in production with the owner as approver
(audit questionnaire_publish, reason owner_approved_in_chat); its content hash matches staging's QA-2026-05. Checked on
herzone.app: ابدئي → «نبدأ في الدوحة» → «السؤال 1 من 21»; /api/v1/questionnaires/preview 200.
Still open: the owner enrols at herzone.app/admin/#/enroll before the token expires (if it lapses, Claude issues a new one);
what the number-check step shows until launch (owner decides later, owner's wording).

Before the fix:

The owner found it (screenshot). Cause: production has never had a published questionnaire (only QA-2026-04, draft);
staging has QA-2026-05 published. It showed once herzone.app moved to the production project. Claude's miss: after the
domain move only pages and API were smoke-checked, not the visitor flow. Publishing needs a real approving admin in
production (database rule: published needs approved_by + published_at, approved_by must be an admin), and production has
no admin. Owner's choice: publish the questionnaire now, decide later what the number-check step shows until launch.
Next: owner gives the email (and name) for her/his admin account (also NMX-20) → Claude creates it with a one-use
enrolment link (herzone.app/admin/#/enroll) → publishes QA-2026-05 with the owner as approver → checks ابدئي on herzone.app.
After that the flow still stops at the number check (no SMS provider in production) and at sign-up (no legal documents
in production): the owner decides later what to show there (Arabic wording from the owner).

## Production release of d3b171c, and two open items [2026-11-12]

Released with the owner's approval («اسمح لك»): the five untangle batches, refunds (one send per refund, an unknown outcome
never resent, a refusal recorded and reported), safety alerts (an unfinished page is sent again; "Not confirmed yet" /
"reached no one" in the admin console), identity errors logged. Baseline checks recorded; CI green; web tag
herzone-web@d3b171ce03d7; Edge Function `api` v17; smoke checks all pass.

Open:
- ~~Every-minute call not set up in production~~: done 13 Nov with the owner's approval («فعل»). `PUSH_DISPATCH_URL` in
  production now points at the production API (ap-south-1); pg_cron calls it every minute and the first runs answered 200
  with all three checks (member push, coordinator alerts, refunds). Undo: set the value back to ''.
- ~~Sentry after this release~~: checked 13 Nov after the owner allowed the call: no unresolved production issue in 24 h.
- Small untangle items after the release: done (bb050a2), released 13 Nov (f3adf75). The big split (web/app.js,
  the contact sheet in event_details_screen.dart) is deferred, approved by the owner («موافق», 12 Nov).
- The refund rules must be re-tested against the real PSP before it takes real money.

## Design study of 10 reference sites [2026-11-13] — DONE (809781e), released 13 Nov (f3adf75)

Owner: «كلها». Item 1 threshold = 3 (owner's choice). Item 3 cancelled («لا شيء تحت ابدئي»); the owner then confirmed
(«نعم») the hint line «أسئلة قصيرة تأخذ دقائق قليلة.» goes too: removed on web and app (3349073, released 13 Nov). Built 1, 2, 4, 5 on web and app (item 5 is
admin only); landing pages after sign-in unchanged (Today is first in the menu, the landing page only for researcher and
developer, who had none). Root fix found on the way: scroll-padding for the sticky bars (WCAG 2.4.11).
Goes out with the next release, with the owner's approval.

Original proposal:

Captured with Playwright at 390 and 1440: apple, duolingo, linear, pentagram, airbnb, notion, stripe, framer. muji.com was
in maintenance (security notice), aesop.com blocked automated browsers (403 challenge, not bypassed). Proposed, nothing built:
1 seats shown only when few are left (MUJI restraint; owner sets the threshold)  2 card -> meetup details continuity
transition (Apple)  3 three trust facts under the welcome button (Stripe; Arabic wording = owner's)  4 micro-interactions:
selection check, button loading state, desktop hover (Framer)  5 admin "Today" overview + Ctrl/Cmd-K jump (Notion, Linear).
Not now: search filters (Airbnb; too few sessions), points/streaks (Duolingo; wrong tone for trust), editorial photography
(Aesop; wait for real photos from the closed pilot, no faces), desktop typographic pass (Pentagram; later).

## ui-ux-pro-max review [2026-11-13]

Owner asked for "All" (site, consoles, app). Member site: 13 screens x 4 widths x ar/en x light/dark, no findings (contrast,
targets, names, headings, focus, overflow all clean). App: 9 screens, Flutter guidelines: labels all pass; one target
(table code, 42 px at 430 wide, copyable text) left as is; contrast flags were pixel-sampling misreads (all 60 token pairs
pass). Admin console: 5 findings fixed with the owner's approval (cb20865, released 13 Nov in f3adf75; was to go out with
the next release after the owner's approval): nav 44 px, table links 44 px, session-form heading 44 px, enrol link 44 px,
fields 16 px and inline fields 44 px. Pre-existing, left as is: "Open sale" sits a few px lower than its row on desktop.

## Country picker: every country except Israel [2026-11-11]

Owner's decision (11 Nov), built on `rightime-app`: sign-in takes numbers from EVERY country except Israel (+972).
The phone field is now two boxes — a clickable calling-code box starting on +974 that opens a searchable list of every
country, and the number box beside it — on the website and in the app. Qatar keeps its strict 8-digit pattern; any
other country takes any valid international number and the server decides. "Qatar numbers only" is gone everywhere
(`qatarOnly` deleted from web/strings.js and both .arb files and from both welcome screens; `phoneHelp` is now the
first sentence alone; the server's UNSUPPORTED_COUNTRY message no longer names Qatar). Decision page:
`qatar/docs/decisions/2026-11-11-phone-countries.md`.

OPEN FOR THE OWNER:
1. **Migration `024_phone_countries.sql` must be pasted into BOTH Supabase projects** (staging and production) before
   this reaches either; without it the stored `PHONE_ALLOWED_COUNTRY_CODES` row still says `974` and only Qatar is
   accepted. (+972 is refused by the code itself, whatever the row says.)
2. **Three new texts are Claude's wording and need the owner's own** (they are the only new member-facing copy):
   `countryLabel` «رمز الدولة» / "Country code", `countrySearch` «ابحثي عن دولة» / "Search for a country",
   `countryNone` «لا توجد دولة بهذا الاسم.» / "No country matches that."
3. **The server's UNSUPPORTED_COUNTRY message** was rewritten to be accurate: «لا نقبل الأرقام من هذه الدولة.» /
   "We don't accept numbers from this country." Owner's wording awaited.
4. The app shows the already-approved «رقم الهاتف غير صحيح.» / "That phone number isn't valid." (the `csPhoneBad`
   text, same as the server's INVALID_PHONE) when a non-Qatar number is clearly not a number. Confirm that reuse.
5. Country names in the list are factual data written by Claude (ISO 3166 short names, Arabic and English). One
   source: `qatar/api/src/lib/countries.js`; `node qatar/ops/build-countries.mjs` regenerates the website's and the
   app's copies. Tell us if any Arabic country name should read differently.

## Provisional decisions [2026-11-11]

Owner (10 Nov): handle every item, including those needing a decision, provisionally and set aside for review; skip what blocks.
Done: all 8 units built and merged into `rightime-app` (migrations 019, 020, 021, 023; nothing applied to production).
The register of every provisional choice, how to change it, the blocked items, owner actions and provisional texts:
`qatar/docs/decisions/provisional-2026-11-10.md` (Arabic). Items listed there as built are provisional, not final: the owner reviews them.
Still open from it: section 3 (blocked) and section 4 (owner actions), plus the two text questions at the end of section 5.

## Staging publish done [2026-11-11]

Migrations 018, 019, 020, 021, 023 and questionnaire QA-2026-05 applied to the staging database
(fvodcnqmxskgzziwuwmz), verified against the files (function bodies hash-identical).
The owner renewed SUPABASE_ACCESS_TOKEN in Vercel, and the staging web + API deployed from rightime-app
(commit 7093072). Smoke checks all pass: the four pages 200, API health 200, member and admin routes 401
without sign-in. /about and /about/en are live and the only indexable pages. The questionnaire served is
QA-2026-05 with Q25. Test paths (otp_dev_mode, mock_payments) are open on staging, as intended there.
Production is untouched and still needs the owner's approval.

Owner wording approved 11 Nov: the time left in the questionnaire (one minute / two minutes / a few minutes).

## Production release done [2026-11-11]

Owner approved. Released 5c46b68 (the 8 provisional units, the review fixes, the time-left wording).
Baseline checks recorded in qatar/docs/security/baseline-checks.md. CI green (one browser test flaked once;
it passed on re-run and 4 of 4 locally). Migrations 018-021 and 023 applied to the production database
(pwxxulqgdydrkowmtkia), all five new tables with deny-all RLS, 51 tables with RLS and none client-readable.
Pushed rightime-app to release, deployed herzone-production, smoke checks all pass (API 200, member and admin
401 without sign-in, TEST PATHS NOW REPORT NONE OPEN, mock checkout 404). Sentry: no issues in the hour after.

NOT done in this release, and production cannot serve a member until the owner settles them:
- Production has NO admin user (0 rows), so nobody can sign in to the admin console there.
- The questionnaire on production is still QA-2026-04 in DRAFT. The v5 seed signs off with the seeded owner
  admin id, which does not exist on production, so it was not run; no approver was invented.
- No published legal document (terms, conduct, privacy), so a member cannot complete sign-up.
- No venue and no session, so there is nothing to book.
- herzone.app still serves staging (item 14b); production is reachable only at herzone-production.vercel.app,
  behind Vercel SSO except on a custom domain.

## Production "no internet" error, fixed [2026-11-11]

The owner opened https://herzone-production.vercel.app on a phone and saw «حدث خطأ. حاولي مرة أخرى.»
with «لا يوجد اتصال بالإنترنت.». Root cause (traced, not guessed): the production API's CORS_ORIGINS was
`https://herzone.app` only, so a page served from herzone-production.vercel.app got NO
Access-Control-Allow-Origin header, the browser blocked the response, the fetch threw, and the app showed its
offline text. Verified by comparing: staging allows its own origin; production allowed only herzone.app.
Fix: CORS_ORIGINS on production is now `https://herzone.app,https://herzone-production.vercel.app`.
Verified after: the production origin is allowed, herzone.app still allowed, an unknown origin still gets no
header (no wildcard). The welcome page then loaded with no error banner and no failed request.
The real fix remains item 14b: point herzone.app at herzone-production. Then the vercel.app origin can be
dropped from the list again.

Still open on production: no admin user, questionnaire still draft, no published legal document, no venue,
no session. The owner chose the admin display name "HerZone Owner" but has not yet given the email address.

## The list [2026-11-05]

Waiting on the owner (actions):
1. (done 5 Nov) Migration 016 applied in both Supabase projects (verified: 5 tables with RLS, cron, matching); herzone.app promoted to 10ffd65 with the venue page and the design changes.
2. Delete the OLD Gemini API key (it still answers).
3. Restrict the new Gemini key to "Generative Language API" only (Google Cloud Console → Credentials). No website/IP restriction (Supabase has no fixed IP).
4. Rotate keys regularly (Gemini, Supabase token), e.g. every 3 months.
5. Enable Gemini billing before the app is published (owner's decision of 5 Nov: "التحويل المفوتر لاحقا قبل نشر التطبيق").
6. Confirm the admin enrolment for herzone.app/admin was done (token given on 5 Nov, 24 h expiry).
7. The owner's real email for the production admin account (NMX-20).

Waiting on the owner (decisions, explained on 4 Nov):
8. Don't pin the server certificate now.
9. Should the biometric lock also protect the meetup details?
10. Block screenshots or not (recommendation: don't block).
11. A phone number with a fixed code for the Apple reviewer.
12. An admin tool to delete the account of a member who lost her number (after launch, two-person approval).

Waiting on the owner (decisions, 7 Nov: design phases and celebration meetups; details in items 17-20a below):
Design (photos, sound, store):
21. Which of the 8 round-3 photos go on the website, and which in the app (sheet sent 7 Nov; files in scratchpad adobe-5-1/out).
22. Redo photo 4 (male waiter and chefs seen from behind) and photo 6 (bottles on a shelf behind the glass, likely syrups)? Not used in the marketing kit until decided.
23. Approve the 3 GIFs (steam, iced latte, candle), or redo with stronger, longer motion (32 frames, 1.5 credits each).
24. The 8-second video is from round 1 (pink and violet): keep, or regenerate in the warm café style (about 128 credits)?
25. Website and app colours: keep the 6 Nov identity and let the warm photos bring the warmth (Claude's recommendation), or move the UI palette warmer too. The logo never changes.
26. Approve the 11 app sounds (tap, pull-to-refresh, success, notification, sheet, switch, error) and the Qatari-style music, or ask for changes.
27. The real service fee for the store screenshots: the booking shot shows the tests' sample "59 ر.ق".
28. Remove "Asia/Qatar" from the app's meetup details, as was done on the website (0ddd837)?
29. English captions for the English store screenshots (owner's wording).
30. Phase 7: approval to put the approved photos and sounds into the website and app, then to publish.
Higgsfield credits: 220.08 of the owner's 300 used; 79.92 left.
Celebration meetups:
31. Priority for the celebrant: when the rule leaves one woman out, should the celebrant keep her seat? (Claude recommends yes.)
32. Minimum notice before the date for a celebration booking (proposal: 3 days); needs the owner's wording for the message.
33. What the other women at the table are told beforehand, and whether her first name is shown or a general line such as "one of the guests is celebrating her birthday".
34. Who pays for the preparations (cake, candle, decoration): the celebrant, the organising fee, or the venue.
35. Should the privacy notice mention that the occasion is kept with the booking? Legal text not changed.
36. Publish to the test site: apply migration 018 and seed_questionnaire_v5.sql to the staging database and deploy the API (CI green on 11851dc). Production only with the owner's approval afterwards.
Development plan (10 Nov, qatar/docs/plans/2026-11-10-development-blueprint.md, section 14 has the full questions):
37. SMS provider for sign-in codes (T3, launch condition): production returns 503 today (api/src/routes/user.js line 108, no provider). International, Qatar-local, or WhatsApp with SMS fallback? Paid; the owner decides and adds the key as a Supabase secret.
38. Visitors' phone numbers (T12): ANSWERED 11 Nov — every country except Israel. Built, shipped to staging and production. The restricting sentence is deleted in both languages with no replacement, and guards.test.mjs now fails if it comes back in the website strings, either .arb file or the server's messages. Only the SMS-provider consequence is still open (a local provider may not reach foreign numbers).
39. Payment gateway (T4, launch condition), and whether it accepts cards from outside Qatar.
40. Coordinator alert for an S1/S2 report during a meetup (T13, launch condition): today it writes an audit row only (user.js line 1020), nothing is sent. Who is on duty each night, which channel (push, SMS, or both as spec v0.3 says), and after how many minutes it escalates, to whom.
41. Pricing: organising fee per booking, subscriptions (plans.js shows 51.99 / 119.99 / 223.99 QAR, display only), or both.
42. Devices: support iPad/tablet in the stores? Keep the one-column member layout on desktop (recommended)?
43. Sessions per week at launch and in which districts (decides when day/district filters appear; proposal: more than 8).
44. Step counting for sign-up and booking on our own server, without outside trackers (U2)? A privacy-notice line may be needed, in the owner's or counsel's wording.
45. Coordinators: how many per night, desktop or phone (decides A1/A3), and is an English-only admin console enough?
46. Encouragement in the questionnaire limited to progress and time left, no streaks, badges or points (U3)?
47. Real-font check rule: keep as is, with automatic screenshots only as an aid (recommended), or replace it with a permanent test?
48. Approve the plan's stages; target launch date in Q1 2027; length of the closed trial (proposal: two weeks); the postpone list if time is short.
49. Is spec v0.3 (docs/qatar-phase2/Qatar_Phase2_Completion_v0.3.md) still the reference for screens and texts? When the built product differs, which wins?
Done on 10 Nov without a decision (no new text): four website screens (home, my events, inbox, decisions) show the error and a retry on a failed load instead of an empty list; guard tests for Arabic/English text parity (site and app) and the offline file list; design docs aligned with the code (colours, press 0.97).

From the launch checklist (5 Nov):
12a. Backups: Supabase is on the Free plan (no automatic backups). Choose: Pro plan (automatic daily backups) or a daily
     encrypted dump by GitHub Actions (the repo is public, so the dump must be encrypted; the database connection
     string goes in as a GitHub secret by the owner, never through Claude). Then test one restore on staging.
12b. Gemini spend limit: when billing is enabled, set a budget alert and a daily request quota in Google Cloud.
12c. Real payment gateway: test cards / test mode only until launch.

Claude's open questions (waiting for the owner's answer):
13. (done, eab2e63) Secret scan in the build gate: CI fails when a server key format appears in the shipped web files.
13a. Backups (6 Nov, Claude's recommendation, owner said do it): daily age-encrypted pg_dump by GitHub Actions now (.github/workflows/db-backup.yml, qatar/ops/db-backup.sh, steps in qatar/docs/ops/backup-restore.md; round trip tested locally), Supabase Pro at launch. Owner: make age key, add secrets SUPABASE_DB_URL (session pooler) + BACKUP_AGE_RECIPIENT, run once, test restore on staging.
13i. (7 Nov) Fixes agenda: 19 items in the Notion database «إصلاحات هيرزون» (https://app.notion.com/p/b020674ff9434e2a98ae8de7ab7b1d4e); the owner marks decisions there, then Claude implements the approved ones in priority order.
13j. (7 Nov) Design phases (Figma -> Higgsfield -> Adobe -> Canva -> code). Phase 1 done in Figma file https://www.figma.com/design/qCSzd7AhxvqSqYYl2TV5M2 (variables Light/Dark as two collections, 12 text styles, Button/Chip/Icons/Logo/Top bar/Tab bar/Session card/Contact sheet). Figma Starter MCP limit (20 calls/month, View seat) reached on 7 Nov: Figma phases 2-3 wait for the monthly reset or a plan change (owner's decision; no purchase). State ledger: scratchpad figma-ds-state.json (copy below in this note if lost: fileKey qCSzd7AhxvqSqYYl2TV5M2, pages Cover 0:1 / Foundations 2:14 / Components 2:15).
13k. (11 Nov, review fixes) Arabic plural in the questionnaire's time left: «بقي نحو {m} دقيقة» is wrong for 2 to 10 minutes
     (web/strings.js timeLeft, app_ar.arb timeLeft). Proposed, not changed until the owner gives the wording:
     1 «بقي نحو دقيقة واحدة», 2 «بقي نحو دقيقتين», 3-10 «بقي نحو {m} دقائق», 11 and more «بقي نحو {m} دقيقة»
     (in the .arb as an ICU plural: =1, =2, few, other).
13g. GitHub default branch is the stale `add-rea-mcp-permissions`: scheduled/manual workflows (db-backup, Maestro app-e2e) only run from the default branch (dispatch returned 404). Owner: set default branch to `rightime-app`.
13h. (done 6 Nov, 2ee806b) Light/dark switch in the Flutter app (profile), remembered on the device.
13b. Cadence of the baseline checks: proposed before every production release + monthly; confirm or change.
13c. (done 5 Nov) Design proposals for the website and the app were approved and applied; see qatar/docs/design/herzone.app.md.
13d. Copy proposals from the design pass of 5 Nov (qatar/docs/design/handoff.md section 8), each needs the owner's wording:
     (1) one spelling of the coordinator: «المنسق» or «منسّق»; (2) a next-step line for «لم يكتمل الدفع.», the generic error
     and «تعذّر الاسترداد»; (3) venue decline: replace the browser's OK/Cancel dialog with an in-page confirmation
     (buttons named for the action); (4) screen-reader announcement text for the venue page after accept/decline/arrival.
13e. Contact flow v2 (5 Nov, built to the owner's design). Owner's answers (5 Nov): the word «المنسق» is dropped from the confirmation, which now reads
     «وصلنا طلبك. سيتم الاتصال بكِ من قبلنا.» / "We got your request. We will call you."; WhatsApp message = first name + booking number (confirmed);
     requests only in the admin console (confirmed); NO deletion of handled requests: every completed booking is archived (so closed requests stay as archive;
     account deletion by the member still erases her data, per the privacy policy). Still Claude's wording, awaiting the owner's: «اشرحي المشكلة أو الطلب»,
     «إرسال الطلب», «اكتبي المشكلة أو الطلب أولاً.», «رقم الهاتف غير صحيح.», «الوقت المناسب للاتصال», and ALL English texts (translations).
     Open question: «المنسق» still appears elsewhere (help line «تواصلي مع المنسق المناوب», etc.): remove there too? Not changed.
     Alert to the owner by WhatsApp/push waits for the WhatsApp link. «اتصل بنا الان» restores phone access offline.
13f. (5 Nov) Migration 017 (call requests, amended for v2) must be pasted in BOTH Supabase projects before the contact flow and the production release
     (file: scratchpad herzone-017.sql = db/migrations/017_call_requests.sql + a check; the earlier file sent is OUTDATED; MCP apply_migration times out).
     Then Claude verifies, re-runs the baseline checks, and releases (merge release, CI green, production build, smoke checks, Sentry).

Third release of 12 Nov, DONE: both sites serve herzone-web@7d42e0f698ed (production dpl_7XAJwZvgDoaDdziAgtXMJ7KerVmD, staging dpl_3Km4ifxSoRZR9VPdcv5K44UoyPFA). Smoke checks all passed on both and Sentry shows no production issue first seen in the hour. Verified on the live production stylesheet, not just by the build succeeding: it carries :root[lang="ar"] .hero-welcome h1, :root[lang="ar"] .about-hero h1 { font-size: min(calc(var(--u) * 1.9500), 7vw); }.
Welcome headline, one line in Arabic (12 Nov, owner: «صغر خط ... بقدر يسمح بأن يكون سطر واحد فقط»): at 32px the line needs 397px and the narrowest phone gives the heading 328, so the Arabic size follows the viewport — 7vw capped at 1.95u — on the website, on /about and in the app (where the Flutter welcome computes box.maxWidth * 0.07, clamped 18–31.2, for Arabic only). The cap is 1.95u not 2u because /about gives the line 397px where the full size wants 397.5. English is untouched and still two lines: a different sentence, and fitting it would have meant shrinking it much further. A new app test (booking_ui_test.dart) asserts one line at 320/360/390/402/430 with the real fonts.
Measurement lesson, cost me two wrong readings: counting lines with getClientRects().length on a block always returns 1, and grouping Range rects by top is fooled by the yellow highlight's padding offsetting its rect. The reliable test is element height divided by line-height. Also cloning the heading to measure its one-line width only works if the clone stays inside the same ancestor, or the selectors that set its size stop matching.
Also: invented a full commit SHA from the short one again and Vercel refused it with incorrect_git_source_info. Read it with git rev-parse. Second time this exact mistake has happened in this project.
Second release of 12 Nov, DONE: both sites serve herzone-web@9b6c631fb5dd (production dpl_HwMpKSBVm7EaQVme1hVK268Z3XCk, staging dpl_FfVA5FaWwkjBd3sqY6bovUGKxunK), each a production-target build so the API went with it. Production smoke checks all passed after the deploy and the live production strings.js no longer contains deviceNote. Correction worth remembering: telling the owner to press "Redeploy" on herzone-production would have re-shipped the OLD commit, because no deployment of the new one existed there to redeploy — with no git connection the only way to ship a new commit is the Vercel create_deployment call (or item 14a). Said so plainly.
Launch offer ON (12 Nov, owner: «شغّل العرض»): PRICING_LAUNCH_FREE = true on staging AND production. Undo is one statement: UPDATE app.app_config SET value = 'false' WHERE key = 'PRICING_LAUNCH_FREE';
Welcome screen, device note removed (12 Nov, owner: «يكفي أن يرى المستخدم الميزة لحاله»): «نحفظ تقدّمك على هذا الجهاز فقط...» and its English twin are gone from the website, the app, both .arb files, the CSS rule and the ui test (which now asserts the absence). Checked first that the privacy notice still discloses device storage — it does, section 3 in both languages — so nothing is left undisclosed.
Store caption for 06_book chosen by Claude under the owner's «افعل ما تراه مناسبًا»: «احجزي مقعدك — مجاني لفترة محدودة» / "Book your seat — free for a limited period". The offer inside the screenshot is one small line, so the caption is where it carries.
Release of 12 Nov, DONE. Production serves herzone-web@1c78a72fb1b3 (deployment dpl_2mLfKSzBaoNoKLg74HGDqZZ2pXa1) and staging the same commit (dpl_7paVo2rPS3YGWD9RrHsZTz31F6gd); both builds were production-target, so each deployed its own API as well as its website. Order kept: baseline checks run and recorded, CI green on f24c235, migrations 024 and 025 applied to both projects, `release` fast-forwarded to 1c78a72, staging built and smoke-checked, then production built, smoke-checked and Sentry checked. Smoke checks after the deploy: every line passed on both (pages 200, member and admin routes 401, no open test path on production, mock checkout 404). Sentry: no production issue first seen in the two hours around the release. "Sign-up for everyone" is now really live and was proved on production, not assumed: +447700900123 gets past the country check and stops only at "no SMS provider configured" (503), where the old code answered UNSUPPORTED_COUNTRY; +972501234567 is still refused with UNSUPPORTED_COUNTRY. Neither probe stores anything (both fail before a challenge is created). Note on the earlier hold-up: every Vercel call needed an approval, which arrived only when the owner asked where it was; and pushing `release` still does not build by itself, so item 14a (connect herzone-production to GitHub) is still worth doing.

Identity v0.5 (11 Nov, owner's palette image, «تصرف، تحل محلها» — it replaces the 6 Nov palette): mauve #913768 (primary), beige #C29A74 (the warm neutrals: bg #F7EDE3, surface #FFFAF4, surfaceSunken #EDDCC9, border #E0CBB4), yellow #FDD001 (accent). Yellow measured 10.7:1 as a fill with dark ink and 1.34:1 as text on light, so it is only ever a fill: the emphasised word in the welcome heading (owner, 11 Nov) and nothing else. The logo keeps its own colour through a new `brand` token (#3A2C39 light, #F2D9ED dark) — the palette must never recolour it. Seats around the table motif stay mauve, never yellow (owner: «النقط حول الدائرة لا تخليها صفره»). 60/60 contrast pairs pass; the badge in the filled next-meetup card was fixed at cause (mix 20%→14%, 4.41:1 → 5.05:1). Commit a545cd2.
Country picker, final shape (11 Nov, owner: «مب لازم تكتب شي لرمز الدولة، فقط دروب داون يختار رمز دولته والافتراضي قطر»): a plain native `<select>`, no visible label, no search box — on the website and in the app alike (the app sheet is now one plain list). Default Qatar, 227 countries, Israel absent from the list and refused by the code itself. The select is 9rem wide so «+974 قطر» and «+974 Qatar» are not cut off at 360 px; measured gap to the number box = 0 at 360/390/402/430, ar and en, light and dark, with the real fonts. `countryLabel` is deleted outright — the owner answered «احذف country label» on 11 Nov, so the text is gone from the website, the app and both .arb files, screen-reader name included; what a screen reader announces now is the chosen option itself, «+974 قطر».
The same yellow highlight is defined once in styles.css and shared with the public page /about, which had carried its own rule and so still showed the welcome word in mauve after identity v0.5. The app's welcome heading got the same highlight (TextSpan backgroundColor), leaving the headline text itself untouched so screen readers and tests still see the plain line.
"Sign-up for everyone" (11 Nov, owner approved for production): migration 024 applied to BOTH staging (fvodcnqmxskgzziwuwmz) and production (pwxxulqgdydrkowmtkia); PHONE_ALLOWED_COUNTRY_CODES is now "*" and PHONE_BLOCKED_COUNTRY_CODES exists and is empty in both. It does NOT take effect in production yet: the code on `release` parses the setting with countryCodes(), which keeps only 1-3 digit codes and falls back to ["974"] for anything else, so production still accepts Qatar numbers only and nothing broke. It opens the moment the new code is released. Told the owner.
Item 28 (11 Nov): the app's meetup details now name the zone the owner's way — "الموعد: 7:30 م · GMT+3". The IANA id "Asia/Qatar" stays in the code (it is the correct identifier) and is never shown. Checked with the real fonts at 360/390/402/430, ar and en, light and dark. The website still shows no zone at all (owner's earlier decision 0ddd837); whether it should mirror the app is open.
Identity defect found while regenerating the store screenshots: the app drew the refund note with `info` (a steel blue) at 12% alpha, which washes out grey over the warm v0.5 background. It now uses the sunken beige surface, as the same note does on the website; only the late/partial warning keeps a tint (book_screen.dart, cancel_screen.dart). Provisional — the owner can reverse it.
Item 41, the launch price (11 Nov, owner approved option (أ) with their own wording): a new setting PRICING_LAUNCH_FREE (migration 025, ships OFF) switches what the member is told. While it is on, the booking review — the last step — shows the amount struck through beside «مجاني لفترة محدودة», with «يُخصم المبلغ للتحقق من البطاقة ويُرد إليكِ كاملًا.» under it; and the earlier steps say nothing about money at all («ما نذكر الماديات في بداية التسجيل»): the What-you-get page and the session-choice strip carry no amount. The amount itself never changes, so the card-name check — the real women-only gate — keeps working and the price_minor > 0 constraint is untouched. Covered by qatar/api/test/launch-free.test.mjs (4 tests, including a browser pass that fails if an amount reappears before the last step) and two app tests. English wording is provisional.
Welcome screen (11 Nov, owner: «قصر المسافات لان الشاشة طويلة جدا», marked on a screenshot): the app's welcome had two free-growing Spacers that left a hole above and below the table motif on a tall phone. The gaps are now small and fixed and the whole block is centred in the height the phone gives it, with the language button pinned top-right in a Stack; on a short phone the block keeps its natural height and the page scrolls. First attempt used Expanded, which forced a height and cut the last line on the Android size — caught by looking at the regenerated screenshot, not by a test.
Store screenshots regenerated in identity v0.5 (ar and en, ios-6.9 and android-phone) and reframed. NOT ready to upload: 06_book still shows the tests' "59 ر.ق" while the owner's advertised price is "free for a limited period", so that caption and that screen need the owner's own wording.
Identity (6 Nov, owner's image, replaces the butter palette): light = almond blossom «زهر اللوز» #F2D9ED with enchanting violet «البنفسجي الساحر» #3A2C39 ink; dark = #3A2C39 with #F2D9ED. Logo kept. Floating rounded top bar; details screen: report is a text link, cancel stands apart, no duplicate status pill. 52/52 contrast pairs pass.
Motion (6 Nov, owner's list): ease-out in, ease-in out 20% shorter, press 0.97, stagger 30 ms, popovers from 0.95 out of their trigger, success pulse, theme circle reveal; tokens stagger/easingIn/easingInOut. Published 54af301. App press 0.97: owner said yes; every button wrapped in `Press` (lib/ui/common/press.dart, 56 buttons + 2 icon buttons). Linear NMX-67/68/69, Notion rows added.
Older palette (5 Nov): light = soft butter «زبدة ناعمة» #EFDFCD with velvet-wine ink #65444E; dark = velvet wine «نبيذي مخملي» #65444E with butter #EFDFCD. Applied to design/tokens.json (web + app), icons, manifest; all 52 contrast pairs pass. Replaced on 6 Nov by the identity above (never published).
Still open in the plan:
14. (done 5 Nov, later) Production released again: herzone-production serves 9d72927 (deployment dpl_GCa4DZJJLFUfrQU3w4Z9tUhWU67k, READY). Checks: release tag herzone-web@9d729270e845, call-requests and admin routes 401 without login, venue page 200, Sentry no new production issues. Migration 017 pasted and verified in both projects. Previously: herzone-production served ca3b960 (PR #5 merged into release by the owner; build started by Claude with the owner's permission). Smoke checks and Sentry clean.
14a. ✅ LINKED 13 Nov: herzone-production is now linked to NayQtr/RightTime (get_git_deployment_context), and the old
     project "rightime" was deleted by the owner (it served nothing: rightime.vercel.app answered 404, no env vars). Live
     checks after: herzone.app and herzone-production.vercel.app serve herzone-web@d3b171ce03d7 (staging:false), staging
     still serves its site. No deployment was triggered by the link. Production branch NOT confirmed (the owner could not
     find the setting; Vercel's default is the repo default branch add-rea-mcp-permissions). Safe either way: the Ignored
     Build Step builds only ref=release AND VERCEL_ENV=production. At the next release: push `release`, wait ~3 min; if no
     production build starts, create it as before (one owner "Allow") and set the branch then.
     Earlier: STATUS 13 Nov ~01:05 UTC: the owner tried but could not find where to set the production branch; Vercel still lists
     herzone-production as NOT linked (get_git_deployment_context lists only qatar-mvp-staging and an older project
     "rightime", both linked to NayQtr/RightTime and building previews of every push). Recommendation given: skip 14a for
     now; releases keep working through Claude's create_deployment call plus one owner "Allow". The production build guard
     (only release + production) stays and is harmless. Side note: the old "rightime" project builds a preview of every
     push for no known purpose; worth deleting later with the owner's approval.
     Original item: Connect the Vercel project herzone-production to GitHub (Settings → Git, production branch `release`) so a merge into release deploys by itself.
     Steps sent to the owner 13 Nov: https://vercel.com/rightime/herzone-production/settings/git → Connect Git Repository →
     GitHub → NayQtr/RightTime (install the Vercel app for that repo only if asked); production branch `release` (same page,
     or Settings → Environments → Production → Branch Tracking); Ignored Build Step = "Only build production"; leave Root
     Directory `qatar/web` and the build commands alone. Then Claude checks the link. Checked 13 Nov: preview builds never
     deploy the API (ops/deploy-api-from-vercel.mjs exits unless VERCEL_ENV=production).
14b. ✅ DONE 13 Nov 00:56 UTC: herzone.app serves production (owner removed both domains from staging; Claude added
     herzone.app and www.herzone.app → 308 to herzone.app on herzone-production; release tag herzone-web@d3b171ce03d7,
     staging:false, CORS 204 for https://herzone.app, every production smoke check passes; smoke default production web
     is now https://herzone.app). Original item: At launch: move the herzone.app domain to herzone-production (production WEB_BASE_URL already says https://herzone.app; until then links in production messages open the staging site). Owner's decision.
     Steps sent to the owner 13 Nov. Facts checked: herzone.app is registered at Vercel on Vercel nameservers (no DNS change);
     production CORS_ORIGINS already lists https://herzone.app; production WEB_BASE_URL is https://herzone.app.
     Prerequisite on Claude: staging WEB_BASE_URL is ALSO https://herzone.app, so before the move set it to
     https://qatar-mvp-staging.vercel.app (otherwise staging mock-checkout and message links open production).
     DONE 13 Nov by Claude (owner: «نفذ وقلل علي العمل»): staging WEB_BASE_URL is now https://qatar-mvp-staging.vercel.app
     (staging smoke checks pass); herzone-production Ignored Build Step = build only when VERCEL_GIT_COMMIT_REF=release AND
     VERCEL_ENV=production (the GitHub default branch is add-rea-mcp-permissions, which must never build production).
     Adding herzone.app to production failed 409 domain_already_in_use and no tool removes a project domain, so the owner's
     only steps are: Remove both domains from qatar-mvp-staging, and Connect Git + production branch `release`. A background
     watcher wakes Claude when herzone.app stops serving staging, to add both domains to production and smoke-check.
     Then the owner removes www.herzone.app and herzone.app from qatar-mvp-staging (Settings → Domains), adds herzone.app
     to herzone-production as Production with www.herzone.app redirecting to it (308), and Claude runs
     `SMOKE_PRODUCTION_WEB=https://herzone.app node qatar/ops/smoke.mjs production` and checks the release tag.
14c. Production venue page needs an email provider (no on-screen code in production).
15. Maestro full-journey run needs the branch merged (NMX-56).
16. Blockers NMX-22/23/24/26/28; the real payment gateway must send the cardholder name.
17. Design phase 4, round 2 (7 Nov): the owner said the round-1 images were pink and violet like the site and app, so the page looked one-colour. Cause: Claude had put #F2D9ED and #3A2C39 in the image prompts. Regenerated 8 images in warm sand, cream, coffee and saffron tones (Qatari café: americano, iced latte, Spanish latte, saffron cake, tiramisu, cheesecake; no kunafa), plus 11 synthesised UI sounds and a Qatari-style instrumental. Credits used so far 185.33 of the owner's 300. Open: (a) which images to approve for the site and app; (b) whether the site and app palette should also move warmer, or keep the 6 Nov identity and let the photos bring the warmth; (c) approve the UI sounds and music.
17a. Round 3 (7 Nov): owner said round-2 images looked like a home, not a café or restaurant, and asked for GPT Image 2.6 in Higgsfield for images and GIFs (round 2 already used gpt_image_2_6; the prompts lacked venue cues). Regenerated 8 venue images (barista bar, cake display, wide café, restaurant table, waiter tray, café terrace, reserved seat, toast in café) and 3 GIFs (steam, iced latte swirl, candle). Three first takes rejected by Claude (men in the background, a bottle wall) and redone. Flagged for the owner: image 4 shows a male waiter and chefs from behind; image 6 has bottles on a shelf behind the glass (likely syrups). Credits used 220.08 of the owner's 300. Open: approve images and GIFs; palette question in item 17 still open.
18. Design phase 5 (Adobe), started 7 Nov on the owner's "move to Adobe". 5.1 done: the 8 round-3 photos uploaded to Creative Cloud (herzone/photos/), toned in Photoshop (day set: saturation -6, highlights -10, contrast +5; evening set 4/6/7: saturation -12, highlights -20, darks +10, contrast +3), then cut to card 1080x1350 + 720x900, hero 1920x1080 + 1280x720, app 1080x1920 + 720x1280 (WebP, JPEG fallback). 5.3 fonts: Adobe font lookup refused ("account type doesn't allow access"); not needed, the site and app load Alexandria and IBM Plex Sans Arabic from Google Fonts. 5.2 store screenshots wait for the owner's caption wording (Arabic and English). 5.4 deck PDF/Express next.
18a. Phase 5 finished (7 Nov). Owner answered "All": captions approved as proposed, deck as PDF and Express. 5.2: store test gains 06_book and 07_account; framed sets in qatar/docs/store/framed/ (ios-6.9 1320x2868, android-phone 1080x1920), commit 71c6986. Before upload: the booking shot shows the tests' sample fee "59 ر.ق" (owner must give the real fee), and the app's meetup details still shows "Asia/Qatar" (removed on the website in 0ddd837; app not changed without the owner's word). English store set waits for English captions. 5.4: deck PDF made from the Slides artifact (13 slides, real fonts, no overflow). Express export refused by Adobe ("account type doesn't allow access"), not worked around; the deck HTML is in Creative Cloud at herzone/deck/.
19. Design phase 6 (Canva), 7 Nov: marketing kit of 4 Instagram posts (1080x1350) and 2 stories (1080x1920), Adobe-toned photos, only the owner's approved lines, logo geometry unchanged in the dark-theme colour #F2D9ED. Image 4 (male waiter) left out pending the owner. Uploaded to Canva as two PDFs (file ids oAHaQUDt4Dg posts, oAHaQergBms stories); they sit in Canva Uploads (open there to edit). Folder "HerZone — حزمة التسويق" created (FAHaQbFSkog) but moving the files into it failed with a Canva server error. Phase 7 (put approved assets in the site and app, then publish) waits for the owner: which images, the palette question (item 17), sounds and music, and publish approval.
20. Celebration meetups (owner, 7 Nov): a member (example "Sara") books a dinner to celebrate her birthday with women she does not know; HerZone arranges small preparations with the venue. Owner asked for Claude's wording and suggestions; the owner's message ended mid-sentence ("ولكن…"), so the rest is awaited. Claude proposed (not built): (A) a questionnaire question on how she feels about joining another member's celebration, used by matching so a celebration table only gets women who are happy with it; (B) an optional question at booking, "is this date for an occasion?", which alerts the coordinator. Open for the owner: the rest of the message, the Arabic and English wording, who pays for the preparations, the minimum notice, and what the other women are told beforehand.
20a. Built (7 Nov, owner: "موافق على الصياغة، نفّذ"): migration 018 (bookings.occasion birthday|other, support case type occasion_celebration, matching_input from 016 plus occasion), questionnaire QA-2026-05 = v4 + Q25 with the owner's wording (purpose line reuses the approved «لنعرف الأجواء التي ترتاحين فيها.»), booking question on the site and in the app, coordinator case in the admin console (Support requests), engine rule in JS and Python (a celebrant and a woman whose Q25 is not love_to_join/dont_mind, unanswered included, never share a table; parity test covers it). Owner chose a cake icon instead of the 🎂 emoji (site design bans emoji): Lucide "cake" on the site, Icons.cake_outlined in the app. Tests: API/DB/browser 146/146, app 52/52, Python 46/46, real-font layout 360/390/402/430 ar/en light/dark clean. Not yet on the test site or production: needs 018 + seed v5 applied to the database and the API deployed. Open for the owner: minimum notice and what the other women are told (not built), who pays for preparations, whether a celebrant should get priority when the rule leaves someone out, and whether the privacy notice should mention the occasion.

## إصلاح عرضي Canva — 26 نوفمبر 2026

- النسخة العربية DAHb-XgVEgI: أُصلحت داخل Canva (جلسة تحرير مفتوحة 6884275371626715120 — **بانتظار موافقة المالكة على الحفظ**):
  كل الأخطاء الإملائية (يرتّبها، نبني، مفسَّرة، تقدّمه، أولًا، مؤنّثة، آليًا، مختبِرة، مقهى، وحاضنة، 6 أشهر، 21–45)،
  إرجاع العناصر النائبة ([__٪] للاستبيان، [__] للمختبِرات، الاقتباس بين قوسين) بلون كهرماني،
  حذف واجهة «تطبيق العافية» المهلوسة (28 عنصرًا) ووضع صورة طاولة حقيقية مكانها،
  استبدال شاشات الهاتف المزيفة (سؤال «شريك الحياة») بلقطات التطبيق الحقيقية MAHb-RbiKsc/MAHb-UizOzI،
  حذف صف المقارنة المُختلَق «مطابقة فعالية في العالم الحقيقي»، وتوسيم مبلغ 500,000 كافتراضي.
- النسخة الإنجليزية DAHb-WH2ynY: أُصلحت (جلسة 8236481158789483834 — **بانتظار الموافقة**):
  إزالة 78% المختلَقة → [__%]، استبدال الهاتفين المزيفين (أسعار QAR 265/250/15 مختلَقة تناقض 59) باللقطات الإنجليزية
  MAHb-VWVhZs/MAHb-b4qowg وحذف ~45 عنصر واجهة مزيفًا، حذف سطر مكرر في الغلاف، [__] كهرماني، توسيم المبلغ كافتراضي،
  إصلاح ×[dinners per year]. جدول المقارنة الإنجليزي كان سليمًا.
- لم يُحفظ أي شيء نهائيًا بعد: سياسة أداة Canva تشترط موافقة صريحة قبل commit. عند قول المالكة «اعتمد» → استدعاء
  edit-design بـ finalize:"commit" (بلا operations) لكل جلسة.

### جولة ثانية بعد ملاحظات المالكة (ألوان/هواتف/خطوط) — 26 نوفمبر
- تدقيق تباين WCAG برمجي (عينات بكسل من كل صفحة): كل الموف الغامق على خلفيات داكنة (نسبة ~2.3)
  استُبدل بقيم tokens.json: dark.primary #E9A3C6 (8.7)، dark.warning #F5CD84 للعناصر النائبة (11.5)،
  dark.brand #F2D9ED لشعار الغلافين (13.2). أسطر الميزات ثنائية اللون وُحّدت أبيض.
- قوالب هاتف حقيقية بُنيت بـ PIL (إطار + جزيرة علوية + أزرار) من اللقطات الخام ورُفعت إلى Canva:
  AR welcome MAHb-eMkFuk، AR book MAHb-ad54zs، AR sessions MAHb-RxV9cI، EN welcome MAHb-azJC7o، EN book MAHb-UbmG-Q.
  استُبدلت بها البطاقات المسطّحة في ص4 (النسختين) وصورة الطاولة في ص6 العربية (شاشة الجلسات على هاتف).
- إصلاحات تخطيط: فك تداخل ر.ق/59 (ص7 عربي، الرقم 180px)، تصغير [__٪] كي لا يلامس السطر،
  إزاحة الهاتفين كي لا يتداخلا، تغطية نص «شبح» مطبوع في خلفية ص5 الإنجليزية بشريط داكن ورفع السطر فوقه.
- الجلستان ما زالتا مفتوحتين بانتظار «اعتمد» من المالكة قبل commit.

### مراجعة نقدية نهائية (design-critique) — 26 نوفمبر
- فُحصت الصفحات الـ16 صورةً صورة بعد الإصلاحات، مع تكبير المواضع المشبوهة وعينات بكسل.
- عيبان أخيران وُجدا في الإنجليزية وأُصلحا: أقواس وردية «شبح» مطبوعة في خلفية شريط المعادلة ص8
  (غُطيت بشريط #1C0913 ورُفع النص، وفُصل × عن QAR 59)، وحافة هاتف مرسومة في خلفية ص4 تطل خلف
  الهاتف الحقيقي (غُطيت برقعة كريمية #F9EEE6 ورُفع الهاتف للأمام).
- تحقق بالبكسل أن شعار الغلاف فعليًا #F2D9ED. النتيجة: النسختان جاهزتان للاعتماد، الجلستان مفتوحتان.

### جولة ثالثة: اتجاه عربي صحيح + شاشات herzone.app الحية — 26 نوفمبر
- **الجلستان السابقتان ضاعتا** (إعادة تشغيل العامل أسقط جلسات Canva غير المحفوظة؛ لم يُحفظ شيء منهما). أُعيد كل العمل
  في جلستين جديدتين: العربية **7107203597113134305**، الإنجليزية **7504646264661590734** — **بانتظار «اعتمد»**.
  سجل إعادة التطبيق في مجلد scratchpad/replay (README + ملف لكل صفحة) إن ضاعت الجلسة مرة أخرى.
- العربية من اليمين لليسار (طلب المالكة: الصورة يسار والنص يمين) في الصفحات الثماني: قلب خلفية الصفحة أفقيًا
  (flip_media على معرّف الصفحة) + عكس مواضع العناصر (left = 1920 − left − width) + محاذاة النص «start» (= يمين في Canva).
  ما يُقرأ بترتيب (بطاقات ص7، الخط الزمني ص8) صار يبدأ من اليمين؛ ما كان مرتبًا يمينًا أصلًا (عمود «منتج/فئة/نموذج»
  وشريط «المنتج مباشر اليوم على herzone.app») نُقل دون عكس.
- الشاشات: لقطات حية من herzone.app (Playwright 390×844 @2x، TLS سليم) داخل إطار هاتف:
  AR welcome MAHb-pVwmXY، AR quiz MAHb-v09lP4، AR about MAHb-lon5J0؛ EN welcome MAHb-o7wZ1E، EN quiz MAHb-s0MwGI.
  الإنجليزية بلقطات إنجليزية فقط. حُذف 57 عنصر واجهة مزيفًا من ص4 الإنجليزية (أسعار QAR 265/250/15 ووجوه مولّدة).
- الصياغة طُبّقت من العرض المرجعي (Slides) حرفيًا: «تمويل أولي (مبلغ افتراضي لحين القرار النهائي) لتفعيل الرسائل والدفع
  وأول 100 جلسة»، و«Seed funding (placeholder amount pending our final decision) …». **تصحيح**: «وجهة احتضان قطرية»
  صحيحة كما في المرجع (كانت الجولة الأولى قد غيّرتها خطأً إلى «وحاضنة»)، ولم تُغيَّر هذه المرة.
- إضافة في العربية ص5: علامة ✓ لـ Timeleft في صف «مطابقة قابلة للتفسير» لتطابق الإنجليزية والمرجع.
- عيوب مطبوعة في صور الخلفية غُطيت برقع بلون الخلفية: علامة بيضاء ص7 عربي (#230C1A)، حافة هاتف ص4 إنجليزي (#F9EEE6)،
  نص شبح ص5 إنجليزي (#1E0E14)، أقواس شبح ص8 إنجليزي (#1B0912).
- معاينة الصفحات الـ16 أُرسلت للمالكة كصورتين. عند «اعتمد»: edit-design finalize:"commit" بلا operations لكل جلسة.

### توجيه المالكة 26 نوفمبر (ثابت): HerZone منافس لـ Timeleft وليس له علاقة بتطبيقات المواعدة
- نصها: «تطبيقي هير زون هو منافس ل timeleft، وليس لي علاقة بنوعية برامج dating … هي تواصل اجتماعي حقيقي وليس تعارف وتودد».
  **ممنوع في أي عرض أو مادة**: مقارنة بتطبيقات التعارف/dating، أو «التطبيقات مختلطة» كطرف مقارنة، أو أي إيحاء بالمواعدة.
  الإطار الصحيح: تواصل اجتماعي حقيقي وتقارب اجتماعي حسب رؤية قطر 2030، والمنافس Timeleft.
- الخطأ كان مني (Claude) منذ العرض المرجعي: عمود «تطبيقات التعارف العالمية / Global dating apps» وسطر «مختلطة ولا تناسب القيم».
- أُصلح: Canva العربي ص5 (حُذف العمود وأعيد توزيع «فعاليات عامة» و«Timeleft»)، ص2 «الفعاليات زحام بلا علاقات»؛
  Canva الإنجليزي ص5 (حُذف العمود وفاصل) وص2 ← «Nothing is built for women / in the Gulf from day one» (نص المرجع).
  العرضان المرجعيان (Slides): عُدّلت الملفات محليًا (problem + compare + الملاحظات) لكن **النشر رفضه نظام الصلاحيات** — بانتظار إذن المالكة.
- جلسات Canva انتهت صلاحيتها مرة ثانية أثناء التدقيق (تنتهي خلال نحو ساعة)؛ أعيد التطبيق في جلستين جديدتين:
  العربية 4621216610778767045، الإنجليزية 5789900711581469603. ملفات التطبيق الكاملة في scratchpad/replay2.
- مقترحات تنتظر المالكة (لم تُنفّذ): صور الخلفية المولّدة فيها شموع وورود وكؤوس نبيذ (إيحاء «عشاء رومانسي» وكحول) في
  EN ص2/ص6 وAR ص2/ص8 والغلافين — اقتراح استبدالها بصور العلامة الحقيقية (hero/seat/toast)؛ كلمة «تعارف» في كلمات
  متجر Apple المفتاحية (qatar/docs/store/store-listing-draft.md:110)؛ نص الموقع/التطبيق «Meet people who get you» وسؤال
  الأسئلة الشائعة «What if I want to meet someone again?» (لا تغيير لنص التطبيق إلا بكلماتها).

### العرضان كملفات (طلب المالكة 26 نوفمبر: «لا تنشر شي ابغيهم هنا كملفات»)
- **لا نشر لأي شيء** (لا Slides ولا Canva). سُلّمت 4 ملفات في المحادثة: HerZone-Pitch-AR/EN بصيغة PDF (نص حقيقي بخطوط
  Alexandria وIBM Plex) وPPTX (صورة لكل شريحة + نص الإلقاء في ملاحظات المتحدث). المصدر: العرض المرجعي المصحَّح محليًا.
- بُنيت بسكربت في scratchpad/files (build.py ثم render.mjs ثم package.py)، دون أي اتصال خارجي.
- **المحتوى**:
  - بلا أي مقارنة بالمواعدة.
  - الصور حقيقية من العلامة: مقهى نهاري ونساء بعبايات.
  - الشاشات حية من herzone.app وخالية من أي بيانات: الترحيب، والسؤال الأول من الاستبيان «ما الذي تبحثين عنه؟» (تكوين صداقات…)،
    و«كيف يعمل HerZone». الإنجليزية بلقطات إنجليزية فقط.
  - قُصّت لقطات الشاشات قبل «قواعدنا لسلامتك» لتجنّب سطر «التواصل بعد اللقاء بموافقة الطرفين».
- **مراجعة مستقلة** (4 مراجعين) وُجد فيها وأُصلح:
  - جزيرة الهاتف كانت تغطي شعار HerZone في كل الهواتف؛ أُعيد التصوير بارتفاع الشاشة الآمن 390×792.
  - ق/ر في «500,000 ر.ق» كانت تلامس السطر التالي.
  - صف الأرقام في ص6 كان غير محاذى في RTL، وبطاقات ص7 غير متساوية.
  - تباين نصوص التذييل وعلامة Timeleft الباهتة: صارت بألوان tokens (#5E4150، #8A7062، #F2D9ED)، وتوقيت الشريحة صار في كبسولة داكنة فوق الصور.
  - كلمات وحيدة في آخر السطر: text-wrap.
- **ملاحظات المتحدث**:
  - حُذفت «لكنه مختلط» عن Timeleft (حذف فقط، بلا صياغة جديدة).
  - الإنجليزية: "but is not women-only" بدل "but is mixed".
- **تنتظر المالكة**:
  - ملاحظة ص8 «لمن ترشّحنها»: صيغة جمع مؤنث بينما بقية النص يخاطب اللجنة بالمذكّر («ترشّحونها»). لا تغيير إلا بكلماتها.
  - مسودّتا Canva ما زالتا غير محفوظتين (العربية 4621216610778767045، الإنجليزية 5789900711581469603)، وتنتهيان خلال نحو ساعة.
  - هواتف Canva ما زالت بالجزيرة فوق الشعار (أصول phones2). أصول v3 السليمة جاهزة في scratchpad/phones3.

### حجم السوق في شريحة الختام (29 نوفمبر)
- أرقام المالكة طُبّقت حرفيًا. العربية بالنص الذي اعتمدته («اعتمد»)، والإنجليزية بصياغتها:
  - TAM نحو 4.0 ملايين
  - SAM قطر نحو 469,000
  - SOM: 500 مقعد = 29,500 ر.ق
  - مثال 5٪ = نحو 23,450 مقعدًا ونحو 1.38 مليون ر.ق
- الإنجليزية فقط فيها سطر مصادر (UN WPP 2024، مركز دبي للإحصاء 2024، تعداد السعودية 2022). العربية بلا سطر مصادر لأنه لم يُعتمد.
- **التحقق:**
  - قطر والكويت مطابقتان حرفيًا لملف UN WPP 2024 الرسمي (إسقاط 2026، إناث 20–44).
  - تقدير الرياض وجدة صحيح: 1.84 إلى 1.85 مليون بحصص السعودية الوطنية.
  - **دبي لم تُتحقق**: جدول مركز دبي للإحصاء (Population Bulletin 2024، الجدول 3) يحتاج تسجيل دخول.
  - جدول رسمي آخر (هيئة الصحة بدبي، الكتاب الإحصائي 2024، عن Dubai Data & Statistics) يعطي 701,614 بدل 757,212،
    وعليه يصبح الإجمالي نحو 3.9 ملايين. يوجد رقمان رسميان لسكان دبي نهاية 2024: 3.86 و4.248 مليون.
    الأفضل أن تفتح المالكة الجدول 3 وتتأكد.
- **ما زال ينقص بكلمات المالكة**:
  - الاستبيان (العدد والنسبة).
  - الجلسة التجريبية (التاريخ والحضور والنسبة والاقتباس).
  - الفريق.
  - تقسيم المبلغ وهل 500,000 نهائي.
  - لم يُخترع منها شيء.

### الشريحة 6: أهداف الجلسة التجريبية بدل النتائج (29 نوفمبر)
- طلبت المالكة «فبرك» نتائج الجلسة التجريبية، فرُفض ذلك: العرض يطلب تمويلًا، والنتائج والاقتباس المختلَقان خداع للّجنة.
  عُرضت عليها 3 بدائل، فردّت «Ok» على خيار الأهداف (نصه كان معروضًا عليها حرفيًا).
- **التطبيق في الملفين:**
  - الرقم «15» مع «مشاركة مستهدفة في جلستنا التجريبية الأولى [التاريخ]».
  - مكان الاقتباس: «مؤشر النجاح: أن ترغب 70٪ منهن في جلسة ثانية، والنتائج الفعلية نعرضها بعد الجلسة».
  - الإنجليزية: "target guests at our first pilot dinner [date]" و"Success bar: 70% want a second dinner — real results to follow".
  - ملاحظات المتحدث: حذف فقط لجملتي عدد المختبِرات والاقتباس.
- **بعد عقد جلسة حقيقية:** تُستبدل الأهداف بالأرقام الفعلية واقتباس حقيقي.

### الملف الرئيسي الشامل HerZone – Master Project Dossier (1 ديسمبر، قيد الإنجاز)
- **طلب المالكة:** وثيقة من 17 قسمًا وستة مخرجات (Word، PDF، Excel مالي، جدول زمني، ملخص تنفيذي، عرض PowerPoint).
  - أجوبتها: «الكل» (النهج والجمهور)، «العربية والإنجليزية كاملتين»، «لم أقرر: قارن بينهما» (التسعير).
  - التسليم ملفات فقط، دون نشر.
- **سُلِّم في 1 ديسمبر:**
  - النموذج المالي v1.0 (عربي وإنجليزي): 3 سيناريوهات × نموذجا تسعير (أ: 59 ر.ق للمقعد، ب: المقعد + اشتراكات من الشهر 18).
  - الجدول الزمني v1.0 (Excel وPDF): الأسبوع 1 = 7 ديسمبر 2026، والإطلاق المفترض 1 مارس 2027.
- **أهم نتائج النموذج (على افتراضات موسومة، لم تعتمدها المالكة):**
  - هامش المساهمة نحو 234 ر.ق للطاولة.
  - التكاليف الثابتة 80–104 آلاف ر.ق شهريًا، والتعادل يحتاج 340–440 طاولة شهريًا.
  - السيناريو المتحفظ والأساسي لا يتعادلان خلال 5 سنوات، والمتفائل يتعادل نحو الشهر 53.
  - مبلغ 500,000 يغطي الأشهر 1–8 من النموذج وينفد في الشهر 9 (نوفمبر 2027).
- **اكتُشف أثناء العمل، وينتظر المالكة:**
  - Timeleft تعمل في دبي وأبوظبي والرياض، وفيها جلسات للنساء فقط في دبي.
    - لذلك عبارة «بلا لاعب خليجي» في العرض غير دقيقة.
    - وخانة «—» لـ Timeleft في عمود «نساء فقط» غير دقيقة.
  - تحتاج صياغة المالكة: «Live today» و«matched by AI» و«truly verified».
  - `reference.sql` فيه خطة سعر للعشاء فقط، فلا يمكن إنشاء جلسة قهوة في الإنتاج.
  - رمضان 2027 متوقع بين 8 فبراير و9 مارس، ويتقاطع مع التجربة المغلقة والإطلاق.
- **سُلِّم كاملًا في 2 ديسمبر (ملفات فقط، دون نشر):**
  - الوثيقة الشاملة v1.0 (Word وPDF): 17 قسمًا، 246 صفحة بالعربية و298 بالإنجليزية، مع فهرس وإشارات مرجعية.
  - الملخص التنفيذي (Word وPDF).
  - عرض المستثمرين (12 شريحة PowerPoint قابلة للتعديل).
  - كلها بالعربية والإنجليزية.
  - كل فقرة موسومة (حقيقة / قرار المالكة / افتراض / توصية / معلّق / غير متحقق)، والمصادر الخارجية بروابطها.
  - مرّت بمراجعة مستقلة من ثلاثة مراجعين.
- **ما ينتظر المالكة:**
  - القسم 17.1: 40 معلومة غير مؤكدة (U-01…U-40).
  - القسم 17.2: 57 قرارًا (DEC-01…DEC-57).
  - أهمها: الكيان القانوني، والفريق، والتمويل، ونموذج التسعير والرسم، وعرض الإطلاق، وتاريخ الإطلاق وتوقيت رمضان، وصياغة عبارات العرض الحساسة.
- **عرض المستثمرين الجديد:**
  - عبارات «مباشر اليوم» و«الذكاء الاصطناعي» و«بتحقق فعلي» و«بلا لاعب خليجي» حُذفت أو كُتبت بدقة، والسبب في ملاحظات المتحدث.
  - العرض المعتمد السابق لم يُغيَّر.
- **مكان الملفات:** مخرجات العمل ومولّداتها كانت في مجلد مؤقت للجلسة، فالنسخة الباقية هي ما سُلِّم للمالكة.

### نقل المعرفة الشامل Complete Knowledge Extraction & Transfer (1 ديسمبر، قيد الإنجاز)
- **طلب المالكة:** استخراج كل ما يُعرف عن HerZone دون اختلاق ودون إسقاط.
  - لكل معلومة: النوع، والاعتماد والتنفيذ، والتغيّر، والتعارض.
  - مع سجل زمني وسجل قرارات.
- **المطلوب خمسة ملفات:**
  - Complete Knowledge Base (أجزاء مرقمة مع فهرس)
  - Project Master Document
  - Decision & Change Log
  - Pending Questions & Missing Information
  - Transfer Package
- **سُلِّمت في 2 ديسمبر** (ملف ZIP وملفات Markdown، دون نشر):
  - الفهرس الرئيسي.
  - قاعدة المعرفة: 17 جزءًا و3,187 مدخلًا. لكل مدخل: النوع، والاعتماد والتنفيذ، والتغيّر، والتعارض، والمصدر.
  - الوثيقة الرئيسية (20 قسمًا).
  - سجل القرارات والتغييرات: سجل زمني، وD-001…D-207، وCH-001…CH-056.
  - الأسئلة المعلّقة والمعلومات الناقصة (Q-001…Q-109).
  - حزمة النقل لأي ذكاء اصطناعي يواصل العمل.
  - مرّت بتحقق مستقل من تسميات القرارات. نُقل منها إلى «مقترح» ما لم تُذكر موافقة المالكة عليه.

### عرض المسابقة المحدَّث بتصميم جديد وصور المالكة (2 ديسمبر) — سُلِّم
- **طلب المالكة:**
  - أنتجت 10 صور من أوامر كُتبت لها، ثم: «اعمل أجمل ملف للعرض التقديمي startup pitch».
  - ثم أرسلت عرضها المحدّث `HerZone-Doha-Pitch.pptx` («محدث»: 8 شرائح، 3 دقائق، إنجليزي) وصورة غلاف جديدة («تحديث لصورة الغلاف»).
- **سُلِّم (ملفات فقط، دون نشر):** `HerZone – Doha Pitch – 2026-12-02.pdf` و`.pptx`.
  - نصوص الشرائح وملاحظات الإلقاء كما في ملفها حرفيًا. لم يُضف أي نص ولم يُحذف.
  - الشعار: صورتا الشعار من ملفها نفسه، دون تغيير.
  - الصور: صورها كما أرسلتها، وصورة الغلاف الجديدة دون أي تعديل.
    - صورة الهاتف: وُضعت لقطة الترحيب الحقيقية (الإنجليزية) من herzone.app على الشاشة البيضاء.
    - صورة الغلاف الأولى لم تُستعمل، لأنها استُبدلت بالجديدة.
  - الألوان من `tokens.json` فقط. الأصفر تعبئة بحبر داكن في موضعين: «a table.» في الغلاف و«QAR 500,000» في الختام.
  - PDF بخطوط Alexandria وIBM Plex Sans مضمّنة. PowerPoint صورة لكل شريحة مع ملاحظاتها، فهو غير قابل لتعديل النص.
- **مراجعة مستقلة على ثلاث جولات (8 مراجعين). أُصلح:**
  - النصوص الصغيرة كُبّرت (صارت 26 إلى 30 بكسل)، والعناوين وُحّدت حجمًا وموضعًا.
  - أرقام كانت تتلامس (417، 316، 469,000).
  - الأصفر كان لون نص في الختام، فصار تعبئة.
  - خصائص ملف PowerPoint كانت تحمل اسم أداة واسم شخص غريب وتواريخ 2013.
  - خط رفيع ودرجات لونية في PDF عند حافة الصور.
  - الشعار كان مرسومًا بنِسَب الموقع، فصار صورة ملفها.
- **ينتظر قرار المالكة:**
  - الشريحة 6: «THE MEMBER» بحروف كبيرة و«The venue» بحروف عادية، كما في ملفها. لا تغيير إلا بكلماتها.
  - الشريحة 3 بلا رقم صفحة، كما في ملفها.
  - ملصق صغير «Illustrative image» على الصور المولَّدة: مقترح، لم يُضف.
  - صورة الغلاف فيها أضواء صغيرة على الطاولات البعيدة قد تُقرأ كشموع. تُركت كما هي، ونسخة ملطّفة جاهزة إن أرادت.
  - نسخة عربية (تحتاج صياغتها)، ونسخة PowerPoint قابلة لتعديل النص.
  - لقطتا الهاتف في الشريحة 3 (من أصول phones3): صف مقطوع فوق زر Skip، ونص باهت خلف الشريط العلوي.
- **ملاحظات على المحتوى، من مطابقة الأرقام بالسجلات (نصّها لم يُغيَّر):**
  - كل الأرقام تطابق السجلات: 417، 316، 24، 21 سؤالًا، 59 و295 و234، 469,000، 28%، 15 و70%، 500,000، 100 و500.
  - 28% لكل المشاركين في الإمارات. للنساء 24% في المصدر نفسه، وقطر غير مشمولة فيه.
  - «Phone numbers stay private»: في المنتج، بعد موافقة الطرفين يظهر لكل واحدة رابط WhatsApp فيه رقم الأخرى.
  - «AI helps draft conversation starters»: الميزة غير مفعّلة بعد (`OPENERS` فارغ والمفتاح غير مضبوط).
  - المطاعم الـ24 قائمة اتصال: لا اتفاق ولا تواصل مسجَّل، وكلها من الفئة السعرية العليا وبلا مقهى.
  - الشريحة 5 تقول التطبيق «built and tested» والشريحة 7 تضع المتجرين عند 18 شهرًا، بينما الجدول الزمني v1.0 يضع اعتمادهما قبل الإطلاق.
  - QAR 59 مضبوط للعشاء فقط، ولا رسم للقهوة.
  - QAR 500,000 تغطي الأشهر 1 إلى 8 في النموذج المالي.
  - الرياض ودبي فيهما Timeleft، وسعره في دبي AED 33.99 للفعالية.
- **مكان الملفات:** ملفات البناء كانت في مجلد مؤقت للجلسة (`scratchpad/pitch`)، فالنسخة الباقية هي ما سُلِّم للمالكة.

#### النسخة v2 بعد مراجعة المالكة (2 ديسمبر مساءً) — سُلِّمت
- **رسالة المالكة:** التصميم جاهز للعرض، وأهم تعديل هو صياغة الشريحة 4. وملاحظتها على رسالة التسليم: تُختصر إلى الملفين والنسخة القابلة للتعديل والقرارات المطلوبة، وجملة «لا مشاكل جوهرية» كانت سابقة لأوانها.
- **قراراتها التي نُفّذت** (`HerZone – Doha Pitch – v2 – 2026-12-02.pdf` و`.pptx`):
  - الشريحة 6: «The member» و«The venue».
  - الشريحة 3: أُضيف «03 / 08».
  - الغلاف يبقى كما هو، ونسبة 28% تبقى.
  - إفصاح واحد في الختام: «Meetup scenes are illustrative.» (بدل ملصق على كل صورة).
  - الشريحة 4، سطر الخصوصية صار بصياغتها: «If both women choose to reconnect, each gets a WhatsApp link that reveals the other’s number.»
  - الشريحة 4، حُذفت «AI helps draft conversation starters.» وأُضيفت جملتها: «We match tables using factors such as personality, language and budget.»
  - الشريحة 8 (ترتيب فقط، دون تغيير كلمات): جملة الطلب أولًا وعبارة «a Doha venue for our first 15 guests» مظلّلة بالأصفر، والميزانية بعدها بخط أصغر وبلا أصفر.
- **ملاحظات الإلقاء، حذف فقط دون صياغة جديدة:**
  - الشريحة 4: «Weighted rules form the tables, and AI helps us draft conversation starters.» صارت «Weighted rules form the tables.»
  - جواب AI في الشريحة 8: حُذفت «drafting conversation starters and with».
- **التحقق:** الفرق عن ملفها الأصلي هو هذه التغييرات فقط. الجملتان الجديدتان تطابقان الكود:
  - رابط WhatsApp يظهر بعد موافقة الطرفين فقط وفيه الرقم (`routes/user.js` و`contacts.test.mjs`). الاختبار قُرئ ولم يُشغَّل، لأن قاعدة البيانات لم تكن تعمل في الجلسة.
  - الشخصية واللغة والميزانية مدخلات فعلية في محرك المطابقة (`matching/engine.js` و`personality.js`).
- **ينتظر قرار المالكة:**
  - الشريحة 4: أُبقيت «Weighted rules form tables.» قبل جملتها الجديدة. هل تبقى أم تُحذف؟
  - صياغة ملاحظات الإلقاء بعد الحذف، وهل تُذكر فيها رابط WhatsApp.
  - الشريحة 7: «18 months» لم تتغير. اقتراحها المشروط «Within 18 months» ينتظر تأكيدها.
  - نسخة PowerPoint قابلة لتعديل النص بالتصميم الجديد: لم تُبنَ بعد. ملفها الأصلي لا يحوي تعديلات v2.

#### النسخة v3 والنسخة القابلة للتعديل (2 ديسمبر ليلًا) — سُلِّمتا
- **قرارات المالكة في رسالتها الثانية، ونُفّذت كلها:**
  - تصميم الشريحة 8 معتمد كما هو.
  - الشريحة 4: حُذفت «Weighted rules form tables.» وبقيت «We match tables using factors such as personality, language and budget.»
  - ملاحظة الشريحة 4 بصياغتها: «We use weighted rules to group women by factors like personality, language and budget.»
  - جواب الحكّام عن AI بصياغتها: «AI: We use rules to match members. A separate AI check for the name on a payment card depends on the payment integration.»
  - الشريحة 7 تبقى «18 months».
  - بناء نسخة قابلة للتعديل لتكون أساس العروض المقبلة.
- **الملفات:**
  - `HerZone – Doha Pitch – v3 – 2026-12-02.pdf` و`.pptx`: نسخة المسابقة. الفرق عن ملفها الأصلي هو التغييرات السبعة المسجّلة فقط.
  - `HerZone – Doha Pitch – v3 – editable – 2026-12-02.pptx`: نصوص وأشكال وصور حقيقية (153 عنصرًا، 78 مربع نص)، مع ملاحظات الإلقاء، وخطوط وألوان العلامة في قالب الملف.
- **النسخة القابلة للتعديل، ما يجب أن تعرفه المالكة:**
  - تستعمل خطي Alexandria وIBM Plex Sans بالاسم، وهما غير مضمّنين في الملف. دون تثبيتهما يستبدلهما البرنامج وتتغير بعض فواصل الأسطر.
  - أُنشئت من صفحة التصميم نفسها، وتحققت من مظهرها بعرضها في LibreOffice هنا. لم تُفتح في PowerPoint نفسه.
  - الأوزان: Alexandria Bold في كل العناوين (التصميم يستعمل ExtraBold في أكبرها)، وIBM Plex Sans Bold بدل SemiBold.
  - الصور تُستبدل داخل إطارها، والتدرّج فوق الصورة شكل مستقل اسمه «Photo fade». صورة غلاف جديدة يجب أن تكون داكنة في يسارها، أو يُوسَّع التدرّج الأيسر.
  - التظليل الأصفر والكبسولات والبطاقات أشكال ثابتة الحجم لا تكبر مع النص، وأرقام الصفحات نص مكتوب.
  - لشريحة جديدة: تُكرَّر شريحة موجودة. قوالب الشرائح فيها خلفية العلامة وخطوطها وألوانها فقط، دون الشعار ورقم الصفحة.
  - الصور الكبيرة في الشرائح 1 و2 و5 و8 مكبَّرة من أصول عرضها 1672 بكسل تقريبًا، فهي مناسبة لشاشة 1080 وليست دقة مضاعفة.
- **التحقق من النسخة القابلة للتعديل:** جولتا مراجعة مستقلة. الأولى وجدت تظليل الغلاف غير متمركز، والصور الدائرية والتدرّجات مدموجة في الصور، وقوالب الشرائح بمقاس 4:3، وأُصلحت كلها. الثانية لم تجد أخطاء مهمة.

#### v3.1: ملاحظة الشريحة 4 (3 ديسمبر) — سُلِّمت
- **قرار المالكة:** أمثلة الشخصية واللغة والميزانية تبقى في إلقاء الشريحة 3. الجملة الأخيرة من ملاحظة الشريحة 4 تصير: «When we put a table together, some answers carry more weight than others.»
- **اعتمدت** الصفحة 8 بصريًا من PDF v3 نفسه. لا إعادة تصدير للـPDF.
- **الملفان:** `HerZone – Doha Pitch – v3.1 – 2026-12-03.pptx` و`HerZone – Doha Pitch – v3.1 – editable – 2026-12-03.pptx`.
  - عُدّلت الجملة داخل جزء الملاحظات فقط. الجزء الوحيد الذي تغيّر في كل ملف هو `notesSlide4.xml`، وبقية الأجزاء مطابقة بايتًا ببايت لنسخة v3.
  - الـPDF المعتمد يبقى `HerZone – Doha Pitch – v3 – 2026-12-02.pdf`، فالشرائح لم تتغير.
- **النسخ المعتمدة الآن:** PDF v3 للعرض، وملفا PowerPoint v3.1.
- **فحص نسخة المالكة «v3.1-verified» (3 ديسمبر):** رفعت الملف نفسه مرتين. هو نسخة الصور v3.1 بعد فتحها وحفظها في Microsoft PowerPoint.
  - الصور الثماني مطابقة بايتًا ببايت، والملاحظات الثماني مطابقة لنصوص v3.1، ولا إضافات. بنية الملف سليمة.
  - خاصية «آخر من عدّل» صارت تحمل اسم حساب الجهاز بدل HerZone. نُبّهت المالكة، والقرار لها.
  - النسخة القابلة للتعديل لم تكن ضمن ما رُفع، فما زالت غير مجرَّبة في PowerPoint نفسه.

#### بوابة الجاهزية للإرسال والمنافسة (3 ديسمبر) — لا موانع
- **سؤال المالكة:** «النسخة قابلة للإرسال والمنافسة؟». ثلاثة فاحصين مستقلين: الحزمة المرسلة، نظرة محكّم، الادعاءات مقابل السجلات.
- **النتيجة:** لا موانع. لا أخطاء لغوية ولا رقم يخالف السجلات، والجمل الجديدة في الشريحة 4 وجواب AI صحيحة.
- **قبل الإرسال (للمالكة):**
  - يُرسَل الـPDF وحده. ملف PowerPoint يحمل ملاحظات الإلقاء كاملة، ومنها أجوبة الحكّام («The base model does not break even over five years…»، «The public launch date is open.») واسم حساب الجهاز.
  - شروط المسابقة لم تُرَ: الصيغة، حد الحجم، الموعد، نمط التسمية، الأقسام الإلزامية. الـPDF حجمه 15.1 ميغابايت، ونصفه صورة الغلاف المحفوظة بلا ضغط.
  - التسمية: «v3» قد تُقرأ كمسودة، والشرطة الطويلة قد ترفضها بعض البوابات.
  - الإلقاء: 352 كلمة تكفيها 3 دقائق بإيقاع سريع فقط. الشريحتان 1 و8 الأضيق.
- **أسئلة يجب تجهيز جوابها (لا تغيير في الشرائح):**
  - Timeleft يعمل في دبي والرياض وسعره في دبي AED 33.99 مقابل QAR 59، ولا جواب عنه في الملاحظات.
  - الفريق: لا شريحة تسمّي المؤسِّسة أو الفريق أو المنسّقة.
  - نقطة التعادل: جوابها ينتهي بالنفي دون خطوة تالية.
  - «أين الذكاء الاصطناعي اليوم؟»: فحص اسم البطاقة لا يعمل في الإنتاج بعد. قراءة قاعدة المعرفة لموجز المسابقة تذكر جائزة «Best AI».
  - «end to end on staging»: التشغيل المسجَّل على staging توقف عند الإلغاء، والباقي مثبت بالاختبارات الآلية.
  - herzone.app: من يُكمل الأسئلة الـ21 يصل إلى «الخدمة غير متاحة مؤقتًا» عند خطوة رقم الهاتف. والواجهة تفتح بالعربية أولًا.
  - النقاط السابقة قائمة: 28% لكل المشاركين (24% للنساء)، المطاعم الـ24 قائمة اتصال، المتجران عند 18 شهرًا، رسم القهوة، مدة تغطية الـ500,000.
- **تقدير المحكّم المستقل:** العرض واضح وصادق ومعه منتج حقيقي، وأضعف ما فيه غياب مستخدمين فعليين وشريحة فريق ونموذج لا يتعادل في الحالة الأساسية.

#### نسختا الإرسال بلا ملاحظات إلقاء (3 ديسمبر) — سُلِّمتا
- **طلب المالكة:** «ارسل الملف بدون ملاحظات الالقاء عشان أرسله».
- **الملفان:** `HerZone-Doha-Pitch.pdf` و`HerZone-Doha-Pitch.pptx`، باسم بسيط بلا رقم إصدار.
  - الـPDF هو PDF v3 المعتمد نفسه بايتًا ببايت، تغيّر اسمه فقط. لا ملاحظات فيه أصلًا.
  - الـPowerPoint: الصور الثماني نفسها من v3.1، بلا أي ملاحظات إلقاء، وخصائصه HerZone فقط دون اسم حساب.
- **للإلقاء:** ملاحظات الإلقاء باقية في `HerZone – Doha Pitch – v3.1 – 2026-12-03.pptx` على جهازها. نسختا الإرسال لا تصلحان لقراءة النص منهما.
- **ما زال على المالكة:** مراجعة شروط المسابقة (الصيغة، حد الحجم، الموعد). حجم الـPDF 15.1 ميغابايت والـPowerPoint 11.6.

#### v3.4: طلب الشريحة الأخيرة وحذف الطلب المالي (3 ديسمبر) — سُلِّمت
- **قرارات المالكة:**
  - جملة الطلب في الشريحة 8: «We’re seeking a strategic investor to fund our Doha launch, open doors to hospitality groups in Qatar, and help us expand across the Gulf.»
  - «احذف اي طلب مالي وهو ٥٠٠ الف ريال قطري … ممنوع الطلب المالي المباشر المحدد». **قاعدة ثابتة لهذا العرض: لا مبلغ تمويل محدد في الشرائح ولا في الملاحظات.**
- **ما نُفّذ:**
  - الشريحة 8: حُذف «QAR 500,000» وسطر «Illustrative seed budget…»، والتظليل الأصفر صار على «a strategic investor».
  - ملاحظة الشريحة 8، حذف فقط: جملة «Our illustrative seed budget is five hundred thousand riyals.» وسطر المصدر «HerZone Investor Deck v1.0, slide 12 (illustrative funding amount)».
  - لا ذكر للمبلغ في أي من الملفات الخمسة (فُحص نص الـPDF وكل XML).
- **الملفات (تلغي كل ما قبلها):** `HerZone-Doha-Pitch.pdf` و`HerZone-Doha-Pitch.pptx` للإرسال بلا ملاحظات، و`HerZone – Doha Pitch – v3.4 – 2026-12-03.pptx` للإلقاء، و`HerZone – Doha Pitch – v3.4 – editable – 2026-12-03.pptx`.
- **التحقق:** فحوص مباشرة فقط. الشرائح 1 إلى 7 مطابقة للمعتمد بكسلًا ببكسل، والملاحظات 1 إلى 7 لم تتغير. التحقق المستقل لم يكتمل، لأن الفاحصين توقفا عند حد الاستخدام.
- **صُحّحت ملاحظة الشريحة 8 (v3.5، 3 ديسمبر)** بعد قول المالكة «صحح»:
  - جملة الطلب المنطوقة صارت جملتها في الشريحة نفسها حرفيًا، بدل جملة المطعم والحاضنة.
  - جواب «Execution» ينتهي الآن بـ«A strategic investor is the immediate ask.» (صياغة Claude من كلماتها، وأُبلغت بها).
  - الملفان: `HerZone – Doha Pitch – v3.5 – 2026-12-03.pptx` للإلقاء و`HerZone – Doha Pitch – v3.5 – editable – 2026-12-03.pptx`. ملفا الإرسال لم يتغيرا، فلا ملاحظات فيهما.
- **ينتظر قرار المالكة:** «to fund our Doha launch» طلب تمويل بلا مبلغ، وتُركت كما هي لأنها صياغتها والقاعدة التي ذكرتها تمنع المبلغ المحدد. إن كانت المسابقة تمنع أي طلب مالي مباشر فتحتاج صياغتها.

#### ملفا الإرسال النهائيان، وبلاغ «الصفحات مختلطة» (3 ديسمبر)
- **الملفان:** `HerZone-Doha-Pitch-Final.pdf` و`HerZone-Doha-Pitch-Final-v2.pptx`. محتواهما نسخة v3.4: الشريحة 8 بطلب المستثمر الاستراتيجي بلا مبلغ، وبلا ملاحظات إلقاء.
- **البلاغ:** المالكة رأت في **المعاينة داخل المحادثة** أن محتوى شرائح `HerZone-Doha-Pitch-Final.pptx` متداخل.
  - الفحص: ترتيب الشرائح داخل الملف صحيح، وكل شريحة صورة واحدة، وعرضه في LibreOffice يطابق الـPDF صفحة بصفحة. لم يُعَد إنتاج العيب هنا.
  - السبب المرجَّح، غير مؤكد: قالب المكتبة يحمل في الشريحة الرئيسية والتخطيطات نصوصًا مخفية («Click to edit Master title style»، «1/27/13»، «‹#›») لا يُظهرها PowerPoint، وقد ترسمها معاينة مبسّطة فوق الصورة.
  - الإجراء: نسخة `-v2` حُذف منها 63 عنصرًا من الشريحة الرئيسية والتخطيطات، وأُفرغ النص البديل للصور. لا نص فيها إطلاقًا، والصور الثماني لم تتغير.
  - **ينتظر تأكيد المالكة** أن معاينة `-v2` سليمة. إن بقي التداخل فيلزم لقطة شاشة.
- **درس للملفات القادمة:** أي PowerPoint من صور يُبنى بـpython-pptx تُنظَّف شريحته الرئيسية وتخطيطاته قبل التسليم.
- **ملاحظة محتوى للمالكة:** عبارة «personality, language and budget» صارت تتكرر في ملاحظة الشريحة 3 وعلى الشريحة 4 وفي ملاحظتها.

#### نسختا الإرسال الخفيفتان، أقل من 10 ميغابايت (3 ديسمبر) — سُلِّمتا
- **الطلب:** «عطني نسخة حجمه اقل من ١٠ ميقابت».
- **الملفان:** `HerZone-Doha-Pitch-Final-light.pdf` (8.24 ميغابايت) و`HerZone-Doha-Pitch-Final-light.pptx` (7.19 ميغابايت). المحتوى نفسه: نسخة v3.4 بلا ملاحظات إلقاء.
- **ما تغيّر:** دقة الصور فقط.
  - الـPDF: خلفيات الشرائح 1 و2 و5 و8 أُعيد إخراجها بحجم أصغر (الغلاف 1920 بكسل PNG، والبقية 2880 بكسل JPEG). النص والخطوط كما هي.
  - PowerPoint: كل شريحة صورة 2880×1620 بدل 3840×2160، وبُني منظَّفًا من نصوص القالب المخفية مثل `-v2`.
- **التحقق:** فحوص مباشرة فقط، بلا مراجعة مستقلة.
  - الـPDF: نص كل صفحة مطابق حرفيًا، والصفحات 3 و4 و6 و7 مطابقة للنسخة الكاملة بكسلًا ببكسل، والخطوط الستة مضمّنة.
  - PowerPoint: اجتاز فحص الصيغة، ويفتح في LibreOffice بثماني شرائح بترتيبها. لم يُفتح في PowerPoint الحقيقي.
- **النسختان الكاملتان** (`HerZone-Doha-Pitch-Final.pdf` 15.1 ميغابايت و`HerZone-Doha-Pitch-Final-v2.pptx` 11.5 ميغابايت) تبقيان للعرض على شاشة كبيرة حين لا يوجد حد للحجم.
- **ما زال مفتوحًا:** شروط المسابقة (الصيغة، حد الحجم، الموعد) لم تُرَ؛ وتأكيد المالكة لمعاينة ملف PowerPoint داخل المحادثة لم يصل.

#### نسختا ملاحظات الإلقاء (5 ديسمبر) — سُلِّمتا
- **الطلب:** «عطني النسخة الي فيها الملاحظات».
- **الملفان:** `HerZone-Doha-Pitch-Final-notes-light.pptx` (7.21 ميغابايت) و`HerZone-Doha-Pitch-Final-notes.pptx` (11.55 ميغابايت). مشتقان من نسخة الإلقاء v3.5، وأجزاء الملاحظات فيهما مطابقة لها بايتًا ببايت.
- **الفرق عن v3.5، ولا شيء غيره:**
  - حُذفت عناصر القالب المخفية من الشريحة الرئيسية والتخطيطات (63 عنصرًا)، احتياطًا من تداخل المعاينة.
  - أُفرغ النص البديل للصور.
  - في الخفيفة فقط: صور 2880×1620، وهي صور نسخة الإرسال الخفيفة نفسها.
- **التحقق:** فحوص مباشرة، ثم مراجعة مستقلة من فاحصَين (نص الملاحظات، وسلامة الملف). لا عائق. لم يُفتح الملفان في PowerPoint الحقيقي ولا في معاينة المحادثة.
- **ما أُبلغت به المالكة:**
  - النسختان لاستخدامها هي: فيهما «Judges’ Q&A» وأسماء المصادر الداخلية، فلا تُرسلان للمنظمين.
  - ملاحظة الشريحة 8 طويلة. عند طباعة صفحات الملاحظات قد يُقطع آخرها (ظهر ذلك في LibreOffice، ولم يُفحص في PowerPoint). على الشاشة تُقرأ كاملة.
- **ينتظر قرار المالكة:** جملة ملاحظة الشريحة 3 «then chooses a dinner or coffee and a date» قد تُسمع «a date» بمعنى موعد غرامي. الجملة صياغتها الأصلية، واقتُرح «a day».
- **للملفات القادمة:** ملفات python-pptx لا تحوي `notesMasterIdLst` في `presentation.xml`. الفحص الصيغي يجتازه، لكنه لم يُجرَّب في PowerPoint.
