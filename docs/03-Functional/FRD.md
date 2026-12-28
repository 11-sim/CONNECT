CONNECT — Functional Requirements Document (FRD)

Document ID: CONNECT-FRD-001
Version: 0.1
Status: Initial Draft — Pending Founder Review
Prepared: 2026-12-28
Upstream Sources of Truth: BRD.md (CONNECT-BRD-001, v1.0) · PRD.md (CONNECT-PRD-001, v0.1)
Filename: FRD.md

Document Metadata & Version History
Field	Value
Document ID	CONNECT-FRD-001
Version	0.1
Status	Initial Draft — Pending Founder Review
Date	2026-12-28
Document Owner	Founder, CONNECT (Legal entity, registration & ownership undecided)
Intended Audience	Business Analysts, Product Managers, UX/UI Designers, Developers, QA Engineers
Documentation Suite	BRD.md (Why) → PRD.md (What) → FRD.md (How features behave) → TRD.md (not yet created — Architecture & Code)
Version	Date	Author	Summary of Changes	Status
0.1	2026-12-28	Functional Analyst Draft	Integrated Part 1 & Part 2 FRD incorporating explicit pre-FRD founder confirmations (F1–F6), FR-001–FR-028, BRL-001–BRL-028, 10 state models, 15 exceptions, Given–When–Then ACs, 28 QA scenarios, and BRD↔PRD↔FRD traceability matrix	Initial Draft
Table of Contents
1. Purpose and Scope
2. Source-of-Truth Rules & Pre-FRD Confirmations
3. Actors and Access Permissions
4. Account and Onboarding Workflows
5. Private Room Management
6. Product Sharing and Product Information
7. Shared Wishlist and Product Discussions
8. Approval and Decision-Making
9. Shared Cart Management
10. Payment Responsibility and Purchase Coordination
11. Retailer Purchase Handoff
12. Notifications and Communication
13. User Preferences and Profiles
14. AI and CONNECT WRAPPED
15. Social Sharing and Privacy Controls
16. Functional State Models
17. Business Rules (BRL-001–BRL-028) and Validations
18. Exception and Error Handling Catalogue
19. Functional Acceptance Criteria (Given–When–Then)
20. Functional Test Scenarios
21. Data and Information Handling Requirements
22. Dependencies and External System Behaviour
23. Traceability Matrix (BRD ↔ PRD ↔ FRD ↔ AC ↔ TC)
24. Functional Scope and Open Questions
25. Final Document Quality Review
1. Purpose and Scope

This Functional Requirements Document translates CONNECT-PRD-001 into detailed, testable functional behaviour: step-by-step workflows, actor permissions, business rules, input validations, entity state transitions, exception recovery, acceptance criteria, and QA test scenarios.

Scope Boundaries:

Included: What CONNECT displays, permits, restricts, calculates, warns about, and records in response to user actions and external failures.
Excluded (Belongs in TRD.md): Database tables/schemas, REST/GraphQL API contracts, programming languages, frameworks, authentication token formats, cloud hosting architecture, and automated test code.
Non-repetition: Strategic market sizing, competitor tables, and regulatory deep-dives live in BRD.md; high-level product positioning and validation plans live in PRD.md.
2. Source-of-Truth Rules & Pre-FRD Confirmations
2.1 Classification Legend
Label	Meaning
Founder Decision	Explicitly stated or confirmed by the founder (authoritative).
PRD Requirement	Inherited requirement from CONNECT-PRD-001 (PR-001–PR-036).
Functional Spec	Detailed workflow, rule, state, or validation defined in this FRD (FR-001–FR-028).
Recommendation	Analyst suggestion pending explicit founder sign-off.
Assumption	Provisional planning belief where data is missing.
Dependency	External party, site behaviour, legal review, or service capability required.
Open Question	Unresolved functional decision requiring founder or legal input.

ID Convention (F5 — Founder Decision): To prevent collision with BRD.md's Business Requirements (BR-001–BR-020), this document uses FR-001+ for Functional Requirements, BRL-001+ for Business Rules, EX-01+ for Exceptions, AC-01+ for Acceptance Criteria, TC-001+ for Test Scenarios, and FOQ-01+ for FRD Open Questions.

2.2 Explicit Pre-FRD Founder Confirmations (2026-12-28)
Ref	Decision Confirmed	Resolves
F1	Guests can view & vote only (commenting requires signup); pre-join invite link displays a generic private invite screen (no room name/member count/items leaked)	PRD POQ-03
F2	Any signed-in Room Member can edit Shared Cart & payment splits (with visible edit attribution); inactive owner (30+ days) rule remains an Open Question for Post-MVP	PRD POQ-04
F3	When cart item quantity/price changes (or item is removed) after payment splits were assigned: keep item & votes; mark affected payment split "Needs Review" (preserving prior numbers)	New FRD Rule
F4	Custom rupee splits that do not equal the estimated cart total save as draft with a clear non-blocking ₹ delta warning (remaining / over-assigned)	New FRD Rule
F5	Use BRL-001+ for FRD Business Rules & FR-001+ for Functional Requirements	Traceability
F6	Soft-cap Private Beta rooms at 20 members (pending abuse testing); exact inactive-room data-retention period remains an Open Question pending legal review	Beta Boundary
3. Actors and Access Permissions
3.1 Actor Definitions
Registered User: Authenticated 18+ user with an active account (A4); not necessarily a member of a given room.
Room Owner: Registered User who created the room (or later received ownership).
Room Member: Registered User who joined the room via valid invite link/code.
Invited User: Person holding a room invite link/code who has not yet opened/entered as Member or Guest.
Guest (Limited-Access): Person who entered via valid invite link with a temporary display name and no account (A2, F1).
Payment-Responsible User: Modifier assigned onto an existing Owner/Member responsible for paying the whole cart, specific items, or a custom contribution. (Cannot be assigned to an unauthenticated Guest.)
3.2 Detailed Permissions Matrix (MVP Baseline)
Functional Action	Non-Member (Registered)	Invited User (Pre-Join)	Guest (Valid Link, F1)	Room Member (F2)	Room Owner	Payment-Responsible (Modifier)
Discover / search room	Deny	Deny	Deny	N/A	N/A	N/A
View pre-join invite screen	N/A	Generic only (F1)	N/A	N/A	N/A	N/A
Join room	Valid invite req.	Valid invite req.	Active session	Already joined	Creator	Already Member/Owner
View room items, votes, cart & splits	Deny	Deny	Allow (read)	Allow	Allow	Allow
Copy / share invite link or code	Deny	Deny	Deny	Allow	Allow	Same as Member/Owner
Revoke / regenerate invite link	Deny	Deny	Deny	Deny	Allow	Same as Member/Owner
Edit room name / description / tags	Deny	Deny	Deny	Deny	Allow	Same as Member/Owner
Add product (URL / manual)	Deny	Deny	Deny (signup prompt)	Allow	Allow	Same as Member/Owner
Edit / remove product	Deny	Deny	Deny	Own items only (note: FOQ-02)	Any item	Same as Member/Owner
Comment / reply / suggest alternative	Deny	Deny	Deny (signup prompt, F1)	Allow	Allow	Same as Member/Owner
Approve / Reject / Maybe vote	Deny	Deny	Allow (display name)	Allow	Allow	Same as Member/Owner
Change / withdraw own vote	Deny	Deny	Allow (same session)	Allow	Allow	Same as Member/Owner
Add / remove item in Shared Cart & edit qty	Deny	Deny	Deny	Allow (attributed, F2)	Allow	Same as Member/Owner
Select / change payment split mode & amounts	Deny	Deny	Deny	Allow (attributed, F2)	Allow	Allow (+ confirm own share)
Mark own payment share "Settled externally"	Deny	Deny	Deny	Own share	Own share	Own share (payer can confirm)
Mark item "Purchased" / "Cancelled" / "Returned"	Deny	Deny	Deny	Allow	Allow	Priority action
Open outbound retailer URL	Deny	Deny	Allow	Allow	Allow	Allow
Remove another Member or Guest session	Deny	Deny	Deny	Deny	Allow	Same as Member/Owner
Leave room	N/A	Ignore	Close session	Allow (balance warn)	Transfer / Archive first	Warns group of open balance
Close / archive / delete room	Deny	Deny	Deny	Deny	Allow	Same as Member/Owner
3.3 Missing or Revoked Permission Behaviour
Unauthorized / non-member direct URL access: Display neutral "This room is private or unavailable" message; never leak room title, member names, item count, or retailer links.
Guest attempting restricted action (add item, comment, cart/split edit): Show inline contextual signup prompt explaining "Sign up free to add items, comment, or edit splits" and preserve the exact room/item destination after signup.
Removed member or revoked invite link: Access terminates immediately on the next request/refresh; display "You no longer have access to this room" (or "This invite link is no longer active — ask the room owner for a new link").
4. Account and Onboarding Workflows (FR-001–FR-004)
Workflow	Preconditions	Main Steps	System Responses & Validations	Failure Handling
Registration (FR-001)	Unauthenticated user; valid device/browser	1. Tap Get Started
2. Confirm 18+ age check (A4)
3. Submit minimal credentials + display name
4. Acknowledge plain-language Privacy Notice
5. Optional analytics toggle (off or transparent per consent notice)	Validates required non-empty fields, valid contact/email format, 18+ checkbox checked. Preserves any pending invite link/code through flow.	• Age <18 / unchecked → polite block: "CONNECT Private Beta is currently limited to users aged 18 and older."
• Duplicate account → prompt Sign In or Recover Access.
• Invalid format → inline field message.
Sign-In (FR-001)	Existing active account	Enter credentials → verify → redirect to pending invite room OR Home room list	Shows active rooms sorted by recent activity; preserves unread indicators.	Invalid credentials → specific non-enumerating message ("Email/password didn't match — try again or reset access"). Rate-limit repeated failed attempts.
First-Time Onboarding (FR-002)	Newly registered user	1. Brief dismissible 1-screen guide (Private rooms → Add any store link → Vote together → Buy on retailer & settle via UPI)
2. Prompt Create Your First Room or Join with Code	Explicitly states "CONNECT does not sell products or hold money." Skippable in 1 tap.	Interrupted/closed tab → mark onboarding skipped or resume cleanly on Home without blocking core actions.
Returning User (FR-001)	Existing session or signed-in user	Open PWA → lands on Home showing joined rooms, unread dot, quick New Room / Join Room	Restores last active room context where appropriate; displays offline banner gracefully if no network.	Expired session → prompt sign-in preserving target URL; never show blank screen.
Account Recovery (FR-003)	User forgot credentials	Tap Forgot Password / Access → enter registered contact → follow verification step → set new credential	Always returns neutral confirmation ("If an account matches, recovery steps were sent") to avoid leaking registered emails.	Delivery failure / expired recovery link → clear "Link expired — request a new one" action. (Channel exact tech belongs in TRD.)
Account Deletion (FR-004)	Authenticated user	Privacy Settings → Delete Account → read clear impact summary (personal profile removed; shared-room items/comments shown as "Deleted Member", A5) → explicit typed/checkbox confirmation → submit	Deletes profile, personal preferences, credentials & active sessions; anonymizes past room items/comments/votes as "Deleted Member"; clears pending ownership warning (if owner of active rooms, prompts transfer/archive first).	• Active Room Owner → prompt "Transfer ownership or close your active rooms before deleting your account."
• Open unsettled split warning → displays reminder (does not trap user from exercising deletion right!).
• Failure → show explicit retry & support contact; never claim deleted unless completed.
5. Private Room Management (FR-005–FR-008)

Important Scope Check: Unlimited membership and mandatory room/occasion templates are NOT approved features. MVP enforces a 20-member beta soft cap (F6) and no mandatory templates (Founder Decision). Guest access is strictly scoped to view + vote (F1).

Capability	Functional Behaviour	Rules / Validations	Failure / Edge Handling
Create Room (FR-005)	Signed-in user enters Room Name (required, trimmed, max sensible length) + optional description/note + optional free-form tags → creates room in Active state with Private visibility	Creator automatically becomes Room Owner (first Member). Generates unique non-guessable invite link + short room code.	Empty/whitespace-only name → inline error. Network drop during submit → prevent duplicate room creation on retry.
Invite Link & Code (FR-006)	Owner or Member views/copies link or short code, or taps Share to WhatsApp (pre-filled invite message). Only Owner can Revoke & Regenerate.	Pre-join link displays generic screen (F1): "You're invited to a private CONNECT room." Revoking immediately invalidates previous code/link.	Revoked/malformed code → clear message ("This invite link is no longer active").
Join via Link / Code (FR-006)	Signed-in user: joins immediately as Room Member (if <20 members). Unauthenticated visitor: chooses Continue as Guest (View & Vote) with display name OR Sign Up / Sign In for full access (A2, F1).	Blocks duplicate membership (redirects into room). Checks 20-member soft cap (F6).	At 20-member cap → "This room has reached the Private Beta limit of 20 members." Kicked/removed user trying old revoked link → denied.
Manage Membership / Leave / Remove (FR-007)	Owner views member list (+ active guest sessions) and can remove any participant. Member can leave voluntarily.	Leaving member sees non-blocking warning if assigned an unpaid/open split share. Removed member loses access immediately; their past items stay attributed unless Owner removes them (FOQ-03).	Owner cannot silently leave an active room with ≥1 other member without first transferring ownership to a Member OR archiving/deleting the room.
Close / Archive / Delete Room (FR-008)	Archive: switches room to read-only (preserves history/cart). Delete: permanent deletion after explicit Owner confirmation (warns all members lose access).	Only Room Owner can archive or delete. Archived room rejects new items, votes, comments, or split edits.	Accidental tap protected by confirmation dialog naming the room.
Inactive Owner (30+ Days)	OPEN QUESTION (FOQ-01): Not implemented automatically in MVP (F2). Proposed Post-MVP options: (a) notify & auto-transfer after 30 days inactivity to longest-tenured Member, (b) keep room active while Members manage items/cart, or (c) manual support intervention.	Currently, Members can still add items, vote, edit Shared Cart & splits (F2)—so owner inactivity only blocks revoking invites, removing members, and deleting the room.	Tracked explicitly in Section 24 (FOQ-01).
6. Product Sharing and Product Information (FR-009–FR-012)

Core Rule: Never assume any retailer supports automated product extraction. Every path ends cleanly at a usable, fast manual entry fallback.

6.1 Step-by-Step Submission Workflow
Signed-in Member taps Add Item inside an Active room.
Option A — Paste URL (FR-009): Paste any web product URL → system validates URL format (must be valid http/https web link; blocks unsafe/malformed schemes).
Retailer Detection: Matches known Indian retailer domains (Amazon India, Myntra, Flipkart, Nykaa, Ajio, etc.) to suggest a retailer label; otherwise displays editable domain name / "Other Store".
Duplicate Check (FR-011): Compares normalized URL (ignoring minor tracking query parameters where safe) against active items in the same room. If matched, displays soft warning: "This link may already be in this room — View existing or Add anyway."
Best-Effort Compliant Metadata Preview (FR-010, Should): Where technically accessible and legally permitted (see POQ-05 legal review flag), pre-fills title/basic preview. Zero bulk catalog scraping. Zero unauthorized permanent re-hosting of retailer images.
Manual Entry / Override Fallback (FR-010, Must): If URL preview fails, is blocked, times out, returns incomplete data, or user skips pasting a URL → user directly enters/edits:
Product Name (required)
Retailer / Store Name (required)
Indicative Price in ₹ (optional numeric ≥ 0; warns if empty before entering Shared Cart)
Size / Colour / Variant Note (optional)
Availability Note (optional: In Stock / Low Stock / Unknown — default Unverified)
Suggester Note / Reason (optional)
Save: Card enters room in Proposed state showing Suggester Name, Date Added, "Indicative — verify on retailer site" badge, and outbound retailer link.
6.2 Edge / Data Quality Behaviour Table
Condition	Expected Functional Behaviour
Unsupported / unknown retailer link	Accept URL if valid web link; label retailer from domain or editable text; open manual fields immediately.
Broken / unreachable URL	Preview fails gracefully into manual form; retain pasted URL with subtle warning ("Couldn't verify link preview — double-check URL or fill details manually").
Missing product image	Display clean, stylish category/retailer monogram placeholder card (never broken-image icon!).
Incomplete metadata (e.g., title only, no price)	Pre-fill title, highlight missing indicative price for optional user entry, allow saving to Wishlist.
Unavailable / out-of-stock product	Mark status Unavailable (user-reported or preview-flagged); dim card visually, exclude from ready-to-buy reminder prompt, suggest picking an alternative.
Changing price	Allow any signed-in Member to update indicative price (updates "Updated [date] by [Name]" stamp). If item is in Shared Cart with assigned split → triggers F3 "Needs Review" split flag!
Edit / Remove product	Suggester or Room Owner edits/removes (FOQ-02 flags whether all Members can edit others' typos). Removing an item that was in Shared Cart warns if it has votes/comments/split assignments before confirming.
7. Shared Wishlist and Product Discussions (FR-013–FR-015)
Room Display & Attribution (FR-013): Displays items in a clean mobile card feed showing Product Name, Retailer, Indicative Price (₹ + timestamp + disclaimer), placeholder/permitted thumbnail, Suggester Name ("Added by Aanya" — or "Deleted Member" per A5), Status Badge, Vote Tally (Approve / Reject / Maybe), Comment Count, and Linked Alternatives count.
Comments & Discussions (FR-014): Anchored per product (flat thread or simple reply context). Signed-in Members post/edit/delete their own comments (Owner can remove inappropriate comments). Unauthenticated Guests see comments read-only and see a signup prompt if attempting to comment (F1).
Alternative Suggestions (FR-014): Any signed-in Member taps Suggest Alternative on an item → links either a new product submission or an existing room item as "Alternative to [Original Item]" for clean side-by-side comparison.
Status Indicators: Proposed · In Shared Cart · Purchased · Unavailable · Cancelled / Returned · Archived (removed/skipped).
Sorting & Filtering (Light MVP Enhancement, FR-015): Filter by Status (All / Approved-leaning / In Cart / Purchased), Retailer, or Suggester; sort by Newest, Most Approved, or Price (Low–High). (Optional Should polish — core flow works even with simple default ordering.)
Concurrency & Deleted Items:
Simultaneous votes/comments: Each user's vote/comment saves independently (no overwrite of peers' actions).
Simultaneous edits to same item fields: Latest saved update applies; shows subtle "Updated just now by [Name]" banner if stale view detected.
Removed item referenced as alternative: Remove broken link gracefully and display "Original item removed" note.
8. Approval and Decision-Making (FR-016–FR-017)
8.1 MVP Voting & Consensus Flow (A3 Confirmed)
Actions: One tap for Approve, Reject, or Maybe per participant (both Members and valid Guests per F1).
Changing a Decision: Clicking a different option immediately updates the vote and recalculates visible tallies; clicking the active option withdraws the vote.
Comments Accompanying Decisions: Optional "Add a quick note" prompt after voting (signed-in Members only, F1); never forces users to type just to vote.
Unresolved / Conflicting Decisions (Ties): Displayed neutrally (e.g., 2 Approve • 2 Reject) with a gentle "Split decision — discuss in comments" label. No hard system block prevents moving forward in MVP.
Moving Toward Shared Cart: Any signed-in Member (F2) can tap Add to Shared Cart on any non-removed item—typically items with positive Approve counts. If an item has more Rejects than Approves (or 0 Approves), show a soft confirmation nudge ("This item hasn't been approved by the group yet — add to cart anyway?").
8.2 Comparative Evaluation of Group Decision Models (Post-MVP Options — Not Locked for MVP)
Decision Model	How It Works	Strengths	Weaknesses	Recommended Fit
Simple Non-Blocking Voting (MVP Confirmed — A3)	Visible Approve / Reject / Maybe tallies; no hard gate	Fastest UX, zero deadlocks, handles 2-person & casual friend groups effortlessly	Relies on human etiquette if one person ignores rejections	MVP Default (Founder Decision)
Unanimous Approval	Item eligible for cart only when 100% of active Members approve	Strong fairness for shared couples budgets / group gifts	Deadlocks easily in 4+ person groups if 1 member goes offline	Optional Post-MVP preset (esp. duo rooms)
Majority Approval	Item passes when >50% of active/voting Members approve	Scales to larger friend groups & wedding committees	Requires defining tie-breakers & quorum (non-voters)	Optional Post-MVP preset
Room-Owner Final Say	Members vote/comment; only Owner locks final approval	Decisive for weddings/events led by one organizer	Feels controlling in peer-equal friend groups	Optional Post-MVP preset
Configurable Per-Room Rule	Owner chooses mode when creating/editing room	Maximum flexibility across all audiences	UI complexity & confusion during Beta	Post-MVP (PRD PR-019)
9. Shared Cart Management (FR-018–FR-020)
Adding Approved Products (FR-018): Signed-in Member adds item from Wishlist → creates Shared Cart entry linked to original product (retaining suggester, retailer, link, variant note, and vote summary). Prevents adding exact same item twice (increments quantity or prompts separate variant entry).
Removing / Changing Quantities (FR-018): Any signed-in Member (F2) adjusts integer quantity (1–99) or removes an item from Shared Cart (item returns to Wishlist history — does not delete comments/votes).
Estimated Price Display (FR-019):
Item subtotal = indicative_unit_price × quantity (items without an indicative price show "Price missing — excluded from total" with count badge, e.g., "Estimated total: ₹2,450 (+1 item unpriced)").
Items grouped visually by Retailer showing retailer subtotal + overall Combined Estimated Total.
Mandatory Disclaimer: "Estimated total based on user-added indicative prices. Delivery fees, coupons, taxes, and live price changes apply separately at each retailer's checkout."
Impact of Cart Changes on Existing Approvals & Splits (F3 Confirmed):
Editing quantity or indicative price, or adding/removing a cart item, never deletes votes/approvals.
If payment responsibility was already assigned, the split status automatically flips to "Needs Review", preserving prior numbers so members see what changed alongside an attribution note ("Aanya updated quantity of Black Kurta (1 → 2) — please review split").
Price / Availability Drift: Any Member flagging a cart item Unavailable / Out of Stock excludes it from ready-to-purchase checklist prompts and flags any associated split as "Needs Review".
10. Payment Responsibility and Purchase Coordination (FR-021–FR-023)

CAUTION

Strict 3-Layer Functional Separation (Regulatory & Product Mandate):

Recording payment responsibility (In MVP): Ledger showing who agreed to pay what.
Recording contributions & settlement (In MVP): Self-reported markers ("Marked Paid externally", "Confirmed received").
Actually collecting, holding, transferring, or processing money (EXPLICITLY NOT IN MVP / NO PAYMENT INTEGRATION EXISTS — requires authorized PA/regulatory compliance per BRD Sec. 20).
10.1 Comparison of the Three Payment Arrangements
Dimension	A. One-Person Payment	B. Item-Based Responsibility	C. Custom Contribution Split
Selection	Member chooses "One person pays all" inside Shared Cart	Member chooses "Split by item"	Member chooses "Custom split"
Assignment	Select 1 signed-in Member (not Guest) as Payer for entire cart	Assign 1 signed-in Member to each Shared Cart line item (unassigned items clearly badged)	Add 1 or more signed-in Members with explicit rupee (₹) amount per person
Total Calculation	Payer Total = Combined Estimated Cart Total	Member Total = Σ (assigned item subtotals); shows Unassigned ₹ if any items lack an owner	Assigned Sum = Σ (member amounts); Delta = Estimated Total − Assigned Sum
Mismatch Handling (F4)	Always matches estimated total (unless unpriced items exist)	Warns "X items unassigned (₹Y)" — non-blocking	Non-blocking warning (F4): saves draft and shows exact "₹X remaining" or "₹X over-assigned"
How Changes Are Handled (F3)	Cart edit flips split to "Needs Review"	Removing/editing item flips split to "Needs Review" & updates total	Cart edit flips split to "Needs Review"; prior custom ₹ amounts preserved until manually updated
Participant View	Shows payer name + full estimated total; others see "No share assigned"	Shows each member's assigned items + individual ₹ subtotal	Shows agreed rupee share per member + overall ₹ delta status
Settlement Recording	Payer marks items Purchased; no inter-member transfer needed	If payer buys someone else's item, optional reimbursement marked Settled externally	Contributors mark own share "Paid externally (UPI/Cash)" → primary buyer/payer marks "Confirmed received"
Incomplete / Disputed	Tracked via Partially Purchased / Disputed note	Item stays Pending or Disputed with comment prompt	Share stays Pending, Reported Paid (unconfirmed), or Disputed with reason note

Mandatory Visible Notice on Every Split View: "CONNECT only tracks who owes what. Complete actual transfers externally (e.g., via UPI or cash) — CONNECT does not process, hold, or guarantee payments."

11. Retailer Purchase Handoff (FR-024)
Outbound Redirect: Clicking Open on [Retailer] next to an item (or retailer group link list) launches the exact saved official retailer URL in a new browser tab/external app context.
External Checkout Notice: Before or alongside redirect, communicate clearly: "Checkout happens directly on [Retailer]. Final prices, discounts, shipping, returns, and invoices are handled by [Retailer]."
User-Reported Purchase Completion: CONNECT cannot verify orders on Amazon, Myntra, Flipkart, Nykaa, or Ajio. Returning users self-report status:
Mark Purchased → records Buyer (Member), Date, optional personal note (e.g., "Size M, arriving Fri" — never creates fake invoices).
Supports Partial Purchases (e.g., 2 of 4 cart items marked Purchased; remaining 2 stay Pending).
Price Change / Unavailable at Checkout: If price jumped or item sold out on the retailer site, user returns to update indicative price (triggers F3 "Needs Review" on split) or marks item Unavailable.
User-Reported Cancellations, Returns & Refunds: Buyer toggles Cancelled or Returned (+ optional note whether retailer refunded to buyer). System flags linked split entry as "Needs Review — adjustment required" so group updates external UPI settlement manually.
12. Notifications and Communication (FR-025)

MVP Channel Lock (A6 — Founder Decision): Only In-App Activity Indicators and Manual "Share Update to WhatsApp" are in MVP. Email and Web Push notifications are Post-MVP (Could).

Event Trigger	Intended Recipients	Concise Message Summary	MVP Channel (A6)	Post-MVP Channel
Room invitation / new member joined	Invited / Room Owner & Members	"[Name] joined [Room]"	In-app indicator + Manual WA share	Email / Push
New product suggested	Other Room Members	"[Name] added [Item] ([Retailer])"	In-app unread badge	Digest / Push
Comment / reply / alternative	Suggester & participating Members	"[Name] commented on [Item]"	In-app unread badge	Push / Email
Approval / rejection decision	Suggester & Room Members	"[Name] voted Approve on [Item]"	In-app badge	Batched digest
Shared Cart / qty / price change	Room Members	"Cart updated — review [Item]"	In-app badge + Manual WA share	Push / Email
Payment responsibility / split change	Assigned Members	"Split needs review in [Room]"	In-app highlight + Manual WA share	Push / Email
Purchase / cancel / return update	Room Members	"[Name] marked [Item] Purchased"	In-app badge + Manual WA share	Push / Email
Member removed / room archived	Affected Member / Room Members	"Room status updated"	In-app state change	Email
Read / Unread State: Per-room unread indicator clears when the user opens that room (item-level New marker clears on view).
Manual WhatsApp Update Summary: User previews exact plain-text summary (e.g., approved item names, count, estimated total, room link — no private comment dumps) before opening WhatsApp.
Preferences: Post-MVP push/email channels must be opt-in, granular per event type, and support per-room Mute.
13. User Preferences and Profiles (FR-026)
Field / Setting	MVP or Post-MVP?	Visibility to Room Members	Private Only?	User Control
Display Name & Optional Initials/Avatar	MVP	Yes (inside joined rooms only)	No (never public)	Editable anytime
Account Email / Sign-In Credential	MVP	No	Yes	Editable/recovery via Privacy Settings
18+ Confirmation Status	MVP	No	Yes	Stored internally for beta compliance
Guest Temp Display Name	MVP	Yes (on cast votes only)	Session only	Cleared on leaving/closing session
Preferred Categories / Brands / Price Range	Post-MVP	Opt-in only	Yes by default	Editable/erasable; powers opt-in personalization
Privacy & Consent Toggles (e.g., analytics)	MVP	No	Yes	Toggle on/off anytime
Notification Preferences (mute/channels)	Post-MVP (MVP has none)	No	Yes	Per-room & per-type controls
Account Deletion Request	MVP	Past items show "Deleted Member" (A5)	Action private	Self-service with explicit confirmation
14. AI and CONNECT WRAPPED (Post-MVP / Future Only — FR-027)
Horizon	Capability	Data Inputs (Consented Only)	User Controls & Explainability	Strict Limitations
MVP	NONE (Explicitly excluded, A1 / PRD)	—	—	Zero AI cost, zero cold-start gimmicks
Post-MVP (Phase 2)	Rule-based CONNECT WRAPPED summaries & Compatibility Indicator (individual, duo, group)	In-app likes/approvals, rejections, categories, brands, indicative price bands	Explicit opt-in; shows sample size ("Based on X shared items"); minimum data threshold ("Still learning your taste")	Deterministic stats only; never claims scientific accuracy or uses external history
Long-Term (Phase 3)	Personalized recommendations, alternatives, complementary picks, group-balancing discovery	Consented in-app signals + separately authorized external purchase history (if official integration exists)	Labeled "AI Suggestion" with plain reason, dismiss/feedback control, opt-out anytime	Requires verified data density, legal review, cost sustainability & non-exposure of private rooms
15. Social Sharing and Privacy Controls (FR-028 — Post-MVP)
Shareable Content (Opt-In Only): Individual taste archetype, occasion highlight moodboard, duo/group compatibility card (when eligible), or seasonal WRAPPED card.
Excluded by Default: Private room comments, exact item prices/budgets, member emails/phone numbers, rejected-item critiques, and order notes.
User-Initiated Flow: User taps Create Share Card → previews exact generated image/text → edits visibility toggles → manually exports/shares to Instagram Stories or WhatsApp. Zero auto-posting.
Mutual Approval for Duo/Group Cards: Including another member's name or shared compatibility result requires their opt-in permission (otherwise anonymizes/excludes them).
Deletion Effect: Deleting an account or room immediately revokes any in-app share preview link; already-exported static screenshots saved externally on third-party platforms (Instagram/WhatsApp) cannot be recalled by CONNECT (disclose this clearly before export!).
16. Functional State Models

(Mermaid diagrams summarize core transitions; tables cover exact guards & invalid transitions.)

16.1 Room Lifecycle
Entity	Possible States	Key Trigger & Guard	Invalid Transitions / Error
1. Room	Active, Archived, Deleted	Only Owner transitions Active ↔ Archived or → Deleted.	Non-owner archive/delete → Permission Denied. Any edit on Archived/Deleted → Read-only error.
2. Invitation	Active, Revoked, Expired (if TTL added later), Exhausted (20-member cap)	Owner revokes/regenerates → Revoked (new link = Active). Room hits 20 members → Exhausted until count <20.	Using Revoked/Expired link → "Invite no longer active."
3. Membership	Invited, GuestActive, MemberActive, Left, Removed, Anonymized	Guest enters name → GuestActive. Signup/join → MemberActive. User leaves → Left. Owner removes → Removed. Account deleted → Anonymized ("Deleted Member").	Removed user re-joining via same old link → Blocked unless Owner issues fresh invite/allows re-entry.
4. Product Suggestion	Proposed, InCart, Unavailable, Purchased, CancelledReturned, Removed	Member adds → Proposed. Added to cart → InCart. Flagged OOS → Unavailable. Bought → Purchased. Cancelled/returned → CancelledReturned. Deleted → Removed.	Moving Removed item to Cart → Blocked.
5. Approval / Vote	NoVote, Approved, Rejected, Maybe	Participant taps option → switches freely between states; tapping active option → NoVote.	Vote on Archived room or Removed item → Blocked.
6. Shared Cart (Line Item)	InCart, NeedsReview, PendingPurchase, Purchased, Unavailable, RemovedFromCart	Price/qty/stock edit on split item → flips parent split to NeedsReview. Removed from cart → returns product to Proposed (RemovedFromCart).	Quantity <1 or non-integer → Inline validation error.
7. Payment Responsibility	Unassigned, Assigned, DraftMismatch, NeedsReview, Finalized	Split saved matching total → Assigned. Custom split delta ≠ 0 → DraftMismatch (F4). Cart mutated post-assignment → NeedsReview (F3). All shares confirmed settled → Finalized.	Assigning Guest as payer → Blocked ("Signup required").
8. Contribution & Settlement	Pending, ReportedPaidExternally, ConfirmedSettled, Disputed, AdjustmentNeeded	Contributor marks paid → ReportedPaidExternally. Payer confirms → ConfirmedSettled. Disagreement → Disputed. Item cancelled/returned → AdjustmentNeeded.	Marking ConfirmedSettled implies CONNECT verified UPI → Prohibited label (always displays "Self-reported").
9. Purchase Handoff	NotStarted, RedirectedToRetailer, UserReportedPurchased, UserReportedCancelled, UserReportedReturned	Tap Open on [Retailer] → RedirectedToRetailer (does NOT auto-mark Purchased!). Returning user self-reports status.	Auto-transitioning RedirectedToRetailer → Purchased without user confirmation → Invalid.
10. Notification (In-App)	Unread, Read, Cleared	Room event triggers Unread. Opening room/item marks Read. Clearing history → Cleared.	Sending Push/Email in MVP → Out of scope (A6).
16.2 Payment Responsibility & Settlement Flow Diagram
17. Business Rules (BRL-001–BRL-028) and Validations
Rule ID	Domain	Condition / Rule	Expected Behaviour	Failure Response
BRL-001	Auth / Age	New account signup in Private Beta	Must confirm age 18+ (A4).	Block registration with polite age-gate notice.
BRL-002	Room Privacy	Room created	Always defaults to Private; unindexed & unsearchable externally.	Reject any unauthorized read with neutral denial.
BRL-003	Room Cap	Member joins active room	Soft cap of 20 Members in Private Beta (F6).	Block join beyond 20 with clear beta-limit message.
BRL-004	Invite Validity	Accessing invite link/code	Must match an Active invite token for a non-deleted room.	Show "Invite link is invalid or revoked."
BRL-005	Pre-Join Privacy	Unauthenticated pre-join screen	Display generic invite text only; hide room title, items & members (F1).	Never expose metadata before entering.
BRL-006	Guest Scope	Guest attempts action	Allow View + Vote only; require signup for Add, Comment, Cart, Split (A2, F1).	Show inline signup prompt preserving room context.
BRL-007	URL Validation	User submits product URL	Accept only valid http/https URLs; block unsafe schemes.	Inline error: "Enter a valid web link (starting with http:// or https://)."
BRL-008	Manual Fallback	Metadata preview fails/blocked	Always permit manual entry with Name + Store (+ optional link/price).	Never trap user on a failed preview spinner.
BRL-009	Duplicate Check	Normalized URL matches active item in same room	Warn user before creating second identical card.	Allow Add anyway for distinct size/colour variants.
BRL-010	Indicative Price	Any displayed price in Wishlist/Cart	Must show "Indicative — verify on retailer site" + date stamp.	Block UI rendering of bare unlabeled prices.
BRL-011	Vote Uniqueness	Participant votes on item	Maximum 1 active vote per user/guest session per item.	Changing selection replaces previous vote atomically.
BRL-012	Non-Blocking Vote	Item added to Shared Cart (A3)	Any non-removed item eligible; warn softly if 0 Approves or Reject > Approve.	Never hard-lock cart in MVP.
BRL-013	Cart Uniqueness	Same Wishlist item added twice	Prevent duplicate cart rows for identical item ID.	Offer quantity increment instead.
BRL-014	Quantity Validation	Cart item quantity edited	Whole integer between 1 and 99.	Inline error rejecting 0, negatives, decimals, or text.
BRL-015	Price Calculation	Combined Estimated Total	Σ (unit_price × qty) excluding unpriced items (explicitly count unpriced items).	Reject negative prices (<0); format in ₹ consistently.
BRL-016	Guest Payer Ban	Assigning payment responsibility	Only signed-in Members/Owner can hold payment responsibility.	Exclude Guests from payer dropdown.
BRL-017	Split Attribution	Editing Shared Cart or split (F2)	Record who made the last edit + timestamp.	Reject edit if user is Guest or non-member.
BRL-018	Cart-Change Trigger	Cart qty/price/item changed after split (F3)	Keep votes; mark split "Needs Review", preserving prior numbers.	Never silently wipe custom ₹ allocations.
BRL-019	Custom Split Delta	Sum of custom ₹ shares ≠ Estimated Total (F4)	Allow saving draft; show exact non-blocking delta (Remaining / Over-assigned).	Never falsely display "Balanced" when delta ≠ 0.
BRL-020	Non-Custodial Rule	Any payment/split screen	Always display external-settlement disclaimer; zero money/UPI PIN collection.	Reject any wording implying payment processing.
BRL-021	Settlement Proof	Marking share paid/settled	Clearly label "Self-reported" / "Confirmed by payer" — never bank-verified.	Prevent member from self-confirming payer receipt for someone else's claim.
BRL-022	Purchase Reporting	Clicking Open on Retailer	Log redirect only; never auto-mark item Purchased.	Require explicit user Mark Purchased tap.
BRL-023	Cancel/Return Sync	Item marked Cancelled or Returned	Flag linked split "Adjustment Needed" / "Needs Review".	Never falsely claim retailer refunded automatically.
BRL-024	Owner Exit Guard	Owner leaves active room with other members	Must transfer ownership OR archive/delete room first.	Block silent orphaned exit.
BRL-025	Privacy Deletion	User confirms account deletion (A5)	Erase credentials/profile; anonymize past room contributions as "Deleted Member".	Never erase other members' room history unexpectedly.
BRL-026	Read-Only Archive	Room state is Archived	Reject new items, votes, comments, cart/split mutations.	Display "This room is archived (read-only)."
BRL-027	Affiliate Disclosure	(Phase 2) Affiliate link active	Prominent "Affiliate Link" label required on every monetized link.	Do not deploy undisclosed affiliate links.
BRL-028	Share Card Consent	(Phase 2) Social card exported	Strip private chats/prices by default; require mutual consent for duo/group cards.	Never auto-publish private room content.
17.1 Core Input & Action Validation Summary
Empty required fields: Trim whitespace; highlight exact missing field inline ("Room name is required").
Invalid numeric inputs: Reject non-numeric, negative, NaN, or excessive decimal amounts in price/qty/split fields.
Repeated taps / duplicate actions: Disable submit briefly during save; guard idempotency so double-tap does not duplicate rooms, items, or comments.
Unauthorized actions: Enforce permission checks server-side (not just hidden buttons—exact implementation in TRD).
18. Exception and Error Handling Catalogue
ID	Exception / Trigger	Expected System Response	User-Facing Message / Guidance	Recovery Action	Data Consistency Rule
EX-01	Network interruption	Catch offline/timeout state; preserve form draft	"You appear offline. Your changes weren't saved yet—check your connection and retry."	Retry button; keep typed inputs intact	No partial half-saved cart/split state
EX-02	Service unavailability	Graceful fallback banner; log anonymized error	"CONNECT is temporarily busy. Please try again in a minute."	Manual retry; avoid losing local view	Last committed state preserved cleanly
EX-03	Invalid / expired invitation	Deny room access; zero metadata leak	"This invite link is no longer active or invalid. Ask the room owner for a fresh link."	Button to return Home or enter code again	Zero unauthorized session created
EX-04	Unsupported product link	Accept URL if valid web format; switch to manual	"We don't recognize this store automatically yet—enter the item name and price below."	Manual form pre-filled with pasted URL	Valid item saved cleanly
EX-05	Metadata extraction failure	Abort preview silently after brief timeout	"Couldn't load product details from that link—you can finish adding it manually in seconds."	Editable manual form	No blank/broken card created
EX-06	Missing / outdated info	Display placeholder + "Price unverified" badge	"Price missing—add an estimate to include it in the cart total."	Edit item button	Unpriced items excluded safely from ₹ sum
EX-07	Concurrent conflicting edit	Detect newer timestamp on save	"[Name] updated this item just before you. Review the latest details before saving."	Reload latest & re-apply change	Latest committed edit preserved cleanly
EX-08	Unauthorized access attempt	Block request; reveal zero room details	"This room is private or unavailable."	Return Home	Zero sensitive data returned
EX-09	Room owner inactivity	Keep Member collaboration working (F2)	"Only the room owner can manage invites or delete this room."	Post-MVP rule pending FOQ-01	Room data remains intact & usable
EX-10	Member removed mid-decision	Invalidate session immediately; drop from future payer dropdowns	"You were removed from this room by the owner."	Redirect Home; owner sees open balance note	Past votes/items preserved or flagged cleanly (FOQ-03)
EX-11	Cart changed after approval/split	Keep votes; mark split "Needs Review" (F3)	"Cart changed—review the updated total and confirm everyone's split."	Open Split Review	Prior split numbers preserved until updated
EX-12	Payment responsibility dispute	Record Disputed state + note	"Marked disputed—add a quick note and agree with your group before settling externally."	Update split & clear dispute	Audit note shows who flagged dispute
EX-13	Partial purchase completion	Track per-item status independently	"2 of 4 items marked purchased. 2 items still pending."	Continue buying remaining items	Totals separate purchased vs. pending
EX-14	Retailer cancel / refund / return	Flip item status; flag split "Adjustment Needed"	"Marked cancelled/returned. Remember to adjust your external UPI settlement—retailer refunds happen on [Retailer]."	Revise split amounts manually	Never alters real bank/retailer state
EX-15	Account deletion in active rooms	Strip PII/account; anonymize history (A5)	"Your account will be deleted. Past items you shared stay visible as 'Deleted Member' so rooms don't break."	Explicit confirm → execute	Zero orphaned crashes inside active rooms
19. Functional Acceptance Criteria (Given–When–Then)

(Covers every Must-priority PRD requirement — directly testable by QA.)

AC-01 (Auth & 18+ Gate — PR-001, PR-002): Given an unauthenticated visitor clicks Get Started with an invite link, when they confirm 18+ and submit valid registration details, then the account is created and the user lands directly inside the invited room. And when the 18+ confirmation is unchecked, then registration is blocked with the beta age-gate message.
AC-02 (Private Room Creation — PR-004): Given a signed-in user enters a valid room name without picking any occasion template, when they submit Create Room, then a Private, Active room is created with them as Room Owner and is invisible to non-members.
AC-03 (Invite Link & Pre-Join Privacy — PR-005, F1): Given a room has an Active invite link, when an unauthenticated recipient opens it, then only the generic private invite screen renders—no room name, member names, or items are visible prior to entering.
AC-04 (Invite Revocation — PR-006): Given a Room Owner revokes the current invite link, when a new visitor opens the old link, then access is denied with the revoked-link message, while existing joined Members retain access.
AC-05 (Guest Access & Restrictions — PR-007, F1): Given a Guest enters a valid room with a display name, when they cast Approve/Reject/Maybe, then the vote updates the tally immediately; and when they attempt to add an item, comment, or edit a split, then they are prompted to sign up without losing room context.
AC-06 (Beta Room Cap — BRL-003, F6): Given an active room already has 20 Members, when a 21st registered user tries to join, then joining is blocked with the 20-member beta limit message.
AC-07 (Leave / Remove / Close — PR-008): Given a Room Owner removes a Member, when that Member refreshes or navigates, then access is revoked immediately. And given an Owner is in a room with ≥1 other Member, when they try to leave, then the system requires ownership transfer or archiving first.
AC-08 (Product URL & Manual Fallback — PR-010, PR-012): Given a signed-in Member pastes a valid retailer link whose metadata fails to load, when the fallback form opens with the URL preserved, then the Member can enter name and retailer (plus optional price) and save the item to the Wishlist.
AC-09 (Indicative Price Labeling — PR-013): Given an item has an indicative price saved, when rendered in the Wishlist or Shared Cart, then it displays "Indicative — verify on retailer site" and the date last added/updated.
AC-10 (Structured Wishlist — PR-016): Given a room contains items from multiple retailers, when a Member opens the Wishlist, then every item card shows name, retailer, indicative price (or missing-price badge), suggester, status, vote counts, and outbound link.
AC-11 (Comments & Alternatives — PR-017): Given a signed-in Member adds a comment or links an alternative to Item A, when another Member views Item A, then both appear anchored beneath Item A with author attribution and timestamp.
AC-12 (Simple Editable Voting — PR-018, A3): Given a Member previously voted Approve on Item A, when they tap Reject, then total count updates from Approve −1 to Reject +1 and no duplicate vote is created.
AC-13 (Shared Cart Calculation — PR-021): Given two priced items (₹500 × 2, ₹800 × 1) and one unpriced item are in the Shared Cart, when viewed, then combined estimated total shows ₹1,800 (+1 item unpriced) with retailer checkout disclaimer.
AC-14 (Three Payment Modes — PR-022): Given a Shared Cart with ₹2,000 estimated total, when a signed-in Member selects One-person, Item-based, or Custom split, then each mode calculates per-member totals accurately and excludes Guests from payer selection.
AC-15 (Custom Split Delta Warning — F4): Given a ₹2,000 cart total, when a Member saves a custom split of ₹1,200 + ₹600, then the draft saves with a clear warning showing ₹200 remaining (DraftMismatch).
AC-16 (Cart Change Split Flag — F3): Given a split is Assigned, when a Member increases a cart item quantity, then votes remain intact, previous split amounts stay visible, and split status flips to Needs Review.
AC-17 (External Settlement Notice — PR-023): Given any payment/split summary is displayed, when rendered, then the disclaimer stating settlement happens externally (UPI/cash) and CONNECT does not hold/process funds is visibly shown.
AC-18 (Retailer Outbound Handoff — PR-025): Given a user taps Open on [Retailer], when the redirect triggers, then the exact original retailer URL opens externally and the item status becomes RedirectedToRetailer (not Purchased).
AC-19 (Purchase / Cancel / Return — PR-026): Given a Member marks a cart item Cancelled or Returned, when confirmed, then the item updates status and flags the linked payment split for review/adjustment.
AC-20 (In-App Activity & WA Summary — PR-028, A6): Given Member B adds an item while Member A is away, when Member A opens Home, then an unread indicator appears; tapping Share update to WhatsApp shows a user-previewed text summary containing no private comments.
AC-21 (Profile Isolation — PR-030): Given a registered user has an email address and display name, when another room Member views them, then only display name/avatar is visible—never email or rooms outside their shared membership.
AC-22 (Account Deletion Anonymization — PR-031, A5): Given a Member (non-owner) confirms account deletion, when complete, then their account cannot sign in, personal profile is deleted, and past items/comments inside shared rooms display "Deleted Member".
20. Functional Test Scenarios (TC-001–TC-028, MVP Priority)
ID	Category	Scenario Description (Positive / Negative)	Expected Result
TC-001	Positive / Auth	Sign up with 18+ checked while carrying pending invite link	Account created; routed directly to room
TC-002	Negative / Auth	Attempt signup with 18+ unchecked	Blocked with age-gate notice
TC-003	Positive / Room	Create private room with custom name, no template	Created as Active / Private; Owner assigned
TC-004	Negative / Privacy	Non-member pastes private room URL directly	Neutral access-denied; zero data leaked
TC-005	Positive / Invite	Unauthenticated user opens valid link	Generic pre-join screen only (F1)
TC-006	Negative / Invite	Open revoked invite link after regeneration	Blocked with revoked message
TC-007	Positive / Guest	Guest enters display name, votes Approve, switches to Maybe	Tally updates cleanly; single vote counted
TC-008	Negative / Guest	Guest tries to comment, add item, or edit split	Blocked with inline signup prompt (F1)
TC-009	Boundary / Room	21st Member attempts joining a full beta room	Blocked at 20-member cap (F6)
TC-010	Negative / Room	Owner tries leaving room with 2 active Members	Prompted to transfer or archive first
TC-011	Positive / Product	Paste valid URL with preview working + edit price + save	Card appears with indicative label & date
TC-012	Recovery / Product	Paste URL where retailer blocks preview → manual fallback	Form preserves URL; saves cleanly <30s
TC-013	Negative / Product	Paste malformed URL (ftp:// or plain text)	Inline validation rejects invalid scheme
TC-014	Boundary / Product	Add same product URL twice in same room	Duplicate warning offers View or Add anyway
TC-015	Positive / Wishlist	Add comment + link alternative to existing item	Anchored correctly beneath parent item
TC-016	Boundary / Voting	Tie vote (2 Approve / 2 Reject) in room	Neutral split status; non-blocking cart nudge
TC-017	Positive / Cart	Add 2 priced + 1 unpriced item; change qty 1 → 3	Subtotal & combined total update; (+1 unpriced) shown
TC-018	Negative / Cart	Enter quantity 0, -2, or 1.5	Inline validation rejects invalid quantity
TC-019	Positive / Split	One-person, item-based & custom split calculations	Exact ₹ totals match math accurately
TC-020	Boundary / Split	Custom split sums to ₹1,800 on ₹2,000 cart (F4)	Saves draft; shows ₹200 remaining warning
TC-021	Boundary / Split	Custom split sums to ₹2,200 on ₹2,000 cart (F4)	Saves draft; shows ₹200 over-assigned warning
TC-022	Consistency / Split	Edit cart item qty after split is Assigned (F3)	Votes stay; prior ₹ kept; status → Needs Review
TC-023	Negative / Split	Try assigning a Guest as payment responsible	Guest not selectable; signup prompt shown
TC-024	Positive / Handoff	Tap Open on Myntra, close tab without marking bought	Status = RedirectedToRetailer (NOT Purchased)
TC-025	Positive / Return	Mark bought item Returned	Split flagged Adjustment Needed + external note
TC-026	Concurrency	Two Members vote & edit different items simultaneously	Neither user's action overwrites the other
TC-027	Failure Recovery	Lose network mid-comment → reconnect → tap Retry	Draft retained; single comment saved on retry
TC-028	Privacy / Deletion	Non-owner deletes account with items/comments in room	Login fails; PII erased; room shows "Deleted Member"
21. Data and Information Handling Requirements

(Functional-level inventory only — database schemas & encryption architecture belong in TRD.md.)

Information Category	Needed By	Viewed By	Modified By	Sensitivity	Retention / Deletion Behaviour
Account Credentials & Contact	Auth & Recovery	Self only	Self only	High (PII)	Deleted on account deletion
Display Name / Optional Avatar	Room identity	Joined Room Members	Self only	Medium	Replaced with "Deleted Member" on deletion (A5)
18+ Confirmation Record	Beta compliance	System / Compliance	Onboarding only	Medium	Deleted or minimized per legal review
Guest Display Name & Vote	Guest voting	Joined Room Members	Guest session	Low–Medium	Session-scoped (exact expiry OQ — FOQ-05)
Room Metadata & Invite Token	Room access	Room Members (token hidden on pre-join)	Owner	Medium	Deleted when Owner deletes room; inactive retention OQ (FOQ-05)
Product URL, Details & Indicative Price	Wishlist & Cart	Room Members & Guests	Suggester / Owner (edits OQ FOQ-02)	Low	Retained while room active; anonymized on user deletion
Comments & Votes	Decision-making	Room Members (Guests read-only comments)	Author (Owner can remove abusive comments)	Medium (private opinion)	Anonymized on account deletion (A5)
Payment Split Ledger & Settlement Notes	Split tracking	Room Members & Guests (read)	Signed-in Members (F2)	Medium–High (personal financial intent)	Retained while room active; never exposed externally
Consented Usage Analytics	Beta validation	Aggregated founder view	System (if consented)	Low (pseudonymized)	Toggleable opt-out; retention OQ pending legal review (FOQ-05)
Optional Taste / AI Profile (Post-MVP)	WRAPPED / Recs	Self only (mutual opt-in for duo)	System (opt-in) / User erase	High	Deleted immediately on opt-out or account deletion
22. Dependencies and External System Behaviour
External Dependency	Expected Function	Behaviour When Unavailable	What CONNECT Controls vs. External	Phase
Retailer Websites & URLs	Open product pages; optional compliant preview	Falls back seamlessly to Manual Entry (FR-010)	Controls fallback UI & URL validation; cannot control uptime, blocking, or live prices	MVP
Official Retailer APIs / Partnerships	Live catalog, price, stock or future order sync	Not assumed; manual/outbound workflow continues cleanly	Depends entirely on retailer contract/approval	Post-MVP / Phase 3
Affiliate Systems (Admitad, Cuelinks, Amazon Creators API)	Tracked outbound links & commission reporting	Standard non-affiliate outbound links work normally	Controls upfront disclosure (BRL-027); cannot control approval/rates	Post-MVP
Payment Providers / UPI Rails	Future automated collection / deep-links	Ledger-only + manual external UPI works fully	Zero control over external UPI apps or bank disputes today	Phase 3 (Legal gate)
Notification Providers (Email / Push)	Post-MVP digests & alerts	MVP uses in-app indicator + manual WA share (A6)	Controls opt-in prefs; cannot control OS notification permissions	Post-MVP
AI Services (LLM / Recommenders)	Future companion / recommendation explanations	Rule-based stats or core non-AI rooms work fully	Controls opt-in & disclaimers; depends on cost & data quality	Phase 2 / 3
23. Traceability Matrix (BRD ↔ PRD ↔ FRD ↔ AC ↔ TC)

(Uses only verified existing IDs from BRD.md and PRD.md; unmapped/future items explicitly flagged.)

BRD Ref (BR-)	PRD Ref (PR-)	FRD Ref (FR-)	Acceptance Criteria	Test Scenarios	Phase
BR-001, BR-009	PR-001, PR-002, PR-003	FR-001–FR-003	AC-01	TC-001, TC-002	MVP
BR-001, BR-008	PR-004, PR-005, PR-006, PR-008	FR-005–FR-008	AC-02–AC-04, AC-06, AC-07	TC-003–TC-006, TC-009, TC-010	MVP
BR-012	PR-007	FR-006	AC-05	TC-007, TC-008	MVP
BR-002	PR-010, PR-011, PR-012, PR-014	FR-009–FR-011	AC-08	TC-011–TC-014	MVP (PR-011/PR-014: Should)
BR-003	PR-013	FR-012, FR-019	AC-09	TC-011, TC-017	MVP
BR-004	PR-016, PR-017, PR-018, PR-020	FR-013–FR-017	AC-10–AC-12	TC-015, TC-016, TC-026	MVP (PR-020: Should)
BR-005	PR-021	FR-018–FR-020	AC-13, AC-16	TC-017, TC-018, TC-022	MVP
BR-006	PR-022, PR-023	FR-021–FR-023	AC-14–AC-17	TC-019–TC-023	MVP
BR-007, BR-011	PR-025, PR-026	FR-024	AC-18, AC-19	TC-024, TC-025	MVP
Proposed gap — see note	PR-028	FR-025	AC-20	TC-027 (partial)	MVP
BR-008	PR-030, PR-031	FR-004, FR-026	AC-21, AC-22	TC-004, TC-028	MVP
BR-010	(BRD Analytics Sec. 12)	Cross-cutting	(Tracked in PRD Sec. 12)	—	MVP (Proposed PR ref optional)
BR-013, BR-015	PR-015	BRL-027	— (Post-MVP)	—	Post-MVP
BR-014	PR-009, PR-019	(Sec. 8.2 eval)	— (Post-MVP)	—	Post-MVP
BR-016, BR-017	PR-033, PR-034, PR-036	FR-027, FR-028	— (Post-MVP)	—	Post-MVP
BR-018–BR-020	PR-024, PR-027, PR-032, PR-035	(Future / Sec. 14)	— (Future)	—	Phase 3

Flagged Traceability Gap (Honest Audit): PR-028 (in-app unread indicator & manual WhatsApp update share) has no dedicated BR- ID in BRD.md (derived directly from founder decision A6 during PRD creation). Conversely, BR-010 (consented product analytics) is tracked in PRD.md Section 12 without a dedicated PR- number. Both are flagged here rather than silently inventing fake upstream IDs.

24. Functional Scope and Open Questions
24.1 Scope Summary
Included in MVP: FR-001–FR-024 (core Must flows), FR-025 (in-app + manual WhatsApp share), FR-026 (minimal profile + privacy/deletion), all AC-01–AC-22, all BRL-001–BRL-026.
Optional Fast-Follow (Should): Automated link metadata preview (FR-010 auto step), duplicate check (FR-011), lightweight sort/filter (FR-015), side-by-side compare (PRD PR-020), onboarding orientation (FR-002).
Explicitly Excluded from MVP: Push/email notifications, CONNECT WRAPPED, AI recommendations, social share cards, affiliate links, official retailer APIs, universal checkout, invoice fabrication/parsing, money collection/processing, native app stores, mandatory templates.
24.2 Open Functional Questions Requiring Founder / Legal Approval
ID	Unresolved Functional Decision	Functional Impact if Undecided / Changed
FOQ-01	Inactive room owner rule (30+ days, F2)	Determines whether Post-MVP adds auto-transfer of invite/delete rights to the oldest active Member or leaves owner-only actions frozen.
FOQ-02	Editing others' product details (typo / price updates)	MVP allows any Member to update indicative price & availability, while full title/delete edit is Suggester/Owner. Confirm whether all Members can edit typos too.
FOQ-03	Removing a Member — keep or delete their past items?	Keeping items preserves room decisions & split math; deleting them may break approved carts. (Recommendation: keep items attributed unless Owner explicitly removes.)
FOQ-04	Legal posture for Open Graph thumbnail previews (PRD POQ-05)	Determines whether FR-010 displays live/proxied thumbnails or text/domain-only cards in MVP.
FOQ-05	Data retention windows for inactive rooms, guest sessions & analytics (F6)	Needs DPDP Act 2023 / Rules 2025 legal review before publishing exact retention durations in Privacy Policy.
FOQ-06	Guest session identity persistence across devices/cleared browser	Impacts whether a Guest who clears cookies can change an earlier vote or appears as a new voter.
FOQ-07	Exact Should cutline for Beta v1 launch (PRD POQ-02)	Affects solo-dev 4–6 month schedule if previews, filters, and side-by-side compare all ship before first beta user enters.
FOQ-08	Future Post-MVP approval rules & WRAPPED compatibility thresholds	Defines exact quorum/tie-breaker rules and minimum shared-item count before exposing percentages.
25. Final Document Quality Review
#	Quality Check	Status	Notes
1	Part 1 & Part 2 form one coherent FRD.md	Pass	Integrated seamlessly across Sections 1–25
2	Every functional requirement has a unique ID	Pass	FR-001–FR-028 (zero duplicates)
3	Business rules consistently identified without BRD collision	Pass	BRL-001–BRL-028 (F5 confirmed)
4	Workflows have clear start, steps, validation & end conditions	Pass	Sections 4–11
5	Permissions consistent across features & matrix	Pass	Sec. 3.2 aligned with F1 & F2
6	State transitions consistent with business rules	Pass	All 10 entities + 2 Mermaid state diagrams
7	Acceptance criteria testable & unambiguous	Pass	AC-01–AC-22 (Given–When–Then)
8	Error handling defined for all 15 important failures	Pass	EX-01–EX-15 (specific user guidance)
9	Payment tracking strictly separated from processing	Pass	3-layer separation enforced (BRL-020–BRL-023)
10	Retailer integrations never assumed	Pass	Manual fallback universal; zero fake verification
11	Privacy controls match founder-approved principles	Pass	Private default, 18+ gate, "Deleted Member", consent
12	MVP scope matches PRD.md	Pass	Exact alignment incl. A1–A6 & F1–F6
13	Technical implementation details left for TRD.md	Pass	Zero DB schemas, APIs, code, or frameworks
14	Unresolved decisions & traceability gaps clearly marked	Pass	FOQ-01–FOQ-08 + Sec. 23 audit note

End of CONNECT — Functional Requirements Document (CONNECT-FRD-001, v0.1). Proceed to TRD.md only after founder review of FOQ-02, FOQ-04, FOQ-05, and FOQ-07.
