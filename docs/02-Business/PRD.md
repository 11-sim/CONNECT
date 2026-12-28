CONNECT — Product Requirements Document (PRD)

Document ID: CONNECT-PRD-001
Version: 0.1
Status: Initial Draft — Pending Founder Review
Prepared: 2026-12-28
Upstream Baseline: BRD.md (CONNECT-BRD-001, v1.0)
Tagline: "Shopping together, without having to be together."

Document Control & Version History
Field	Value
Filename	PRD.md
Document ID	CONNECT-PRD-001
Version	0.1
Status	Initial Draft — Pending Founder Review
Date	2026-12-28
Document Owner	Founder, CONNECT (Legal entity, registration & ownership undecided)
Intended Audience	Founder, Product Managers, UX/UI Designers, Future Developers, Technical Collaborators, Legal/Privacy Reviewers
Related Docs	Upstream: BRD.md (Why) → This doc: PRD.md (What) → Downstream: FRD.md (Exact workflow/state rules) → TRD.md (Architecture & build)
Version	Date	Author	Summary	Status
0.1	2026-12-28	Product Strategy Draft	Initial integrated PRD combining Part 1 & Part 2 scope, explicit pre-PRD founder confirmations (A1–A6), 12 user journeys, PR-001–PR-036, edge cases, metrics, validation plan, and BRD consistency audit	Initial Draft
Source-of-Truth & Classification Legend

Consistent with CONNECT-BRD-001, every significant statement is classified using the labels below so founder direction is never confused with proposals, hypotheses, or unresolved items.

Label	Meaning
Founder Decision	Explicitly provided or confirmed by the founder (authoritative source of truth).
Verified Requirement	Grounded in a confirmed business requirement from CONNECT-BRD-001 or verified external constraint (e.g., regulatory boundary).
Recommendation	Product strategist/PM suggestion requiring explicit founder approval before lock.
Assumption	Provisional planning belief pending confirmation or data.
Hypothesis	Testable product/user belief to validate through interviews, prototypes, or beta behavior.
Dependency	External party, policy, integration, or review required for a capability to work.
Open Question	Unresolved decision requiring founder input, user research, or legal review.
1. Purpose & Document Scope

This Product Requirements Document translates CONNECT's business strategy (CONNECT-BRD-001) into clear, reviewable product requirements covering:

What CONNECT does and does not do
Who uses it and what roles/permissions govern collaboration
End-to-end user journeys and failure/recovery paths
Prioritized product requirements (PR-001–PR-036) with acceptance criteria
MVP boundaries, edge cases, metrics, privacy/trust behaviors, validation strategy, and open decisions

Explicitly Out of Scope for This PRD:

Source code, tech stack selections, database schemas, API payloads, hosting topology, and system architecture (belong in TRD.md).
Exhaustive field validation rules, exact screen state transitions, database trigger logic, and wireframes (belong in FRD.md / design specs).
Re-statement of Indian e-commerce macro sizing, detailed RBI/DPDP statutory analyses, and retailer fee tables (cross-referenced from BRD.md).
2. Product Vision, Tagline & Strategic Positioning
Tagline: "Shopping together, without having to be together." (Founder Decision)
Product Summary: CONNECT enables two or more people to discover, share, discuss, compare, approve, and coordinate purchases across multiple online retailers inside private collaborative shopping rooms, replacing fragmented workflows across WhatsApp chats, Instagram links, screenshots, spreadsheets, and separate retail apps (Founder Decision).
Long-Term Vision (Founder Decision):
A social-commerce platform combining shopping, personal taste, communities, and social interaction.
A broader collaboration platform that may eventually support trips, events, gifting, and group decisions.
Sequencing Rule (Founder Decision): Shopping is the starting point. Expansion into adjacent categories depends strictly on validated demand and retention.
Positioning Guardrail (Founder Decision): CONNECT is not primarily an AI chatbot, a conventional public social network, or a universal checkout marketplace.
3. Founder-Approved Product Principles & Pre-PRD Confirmations
3.1 Twelve Authoritative Product Principles (Founder Decision)
#	Principle	Concrete Product Translation
1	Shared cross-platform shopping space — highest priority	Every retailer URL belongs side-by-side inside one neutral room.
2	Simplified group purchasing	Unified cart overview and clear payment-responsibility assignments reduce group confusion.
3	Collective decision-making	Fast, visible, item-level voting and discussion beat scrolling noisy chat threads.
4	Personalized social shopping and AI	Layered after core collaborative utility is proven and meaningful data exists.
5	Privacy and trust are non-negotiable	Never trade private room confidentiality or user control for engagement or revenue.
6	Meaningful innovation over unnecessary features	Exclude hype features that do not directly solve a validated user pain point.
7	Accessibility	Usable across everyday smartphones, slower mobile networks, readable typography, and inclusive interaction patterns.
8	Premium UX without premium pricing	Clean, futuristic, youthful visual polish; core coordination remains free to access.
9	Transparent, privacy-first personalization	Explain plainly what in-app activity is used, why, and let users turn it off or delete it.
10	Explicit permission for external purchase-history access	Never ingest emails, orders, or third-party shopping accounts silently.
11	No unconsented exposure of private room information	Private rooms, items, chats, budgets, and member preferences never surface publicly without explicit user action.
12	India-first execution with international scalability in mind	Optimize initial language, retailer familiarity, and external UPI flow for India without hardcoding rigid single-country assumptions.
3.2 Explicit Pre-PRD Founder Confirmations (Resolved on 2026-12-28)

To avoid assuming proposals from the BRD were silently approved, the following six items were explicitly confirmed by the founder prior to drafting PRD.md:

Confirmation	Confirmed Product Direction	Classification
A1 — MVP Baseline	Mobile-first web app / PWA, ₹0–₹2,000/month budget envelope, 4–6 month Private Beta target, open rooms positioned first around fashion, outfits & gifting	Founder Decision (re-confirmed for PRD)
A2 — Guest Access	Guests opening an invite link can view and vote without signing up; account signup is required to create rooms, add items, or edit payment splits	Founder Decision
A3 — MVP Voting Default	Simple per-member Approve / Reject / Maybe with visible counts; no hard locked unanimous or majority gate in MVP	Founder Decision
A4 — Minimum Age Policy	Restrict Private Beta to 18+ users until legal review of DPDP minor-consent rules	Founder Decision
A5 — Account Deletion in Shared Rooms	Anonymize deleted member's past contributions as "Deleted Member" so active shared rooms remain intact (subject to legal review under DPDP erasure rules)	Founder Decision
A6 — MVP Notification Scope	In-app activity indicator + manual "Share update to WhatsApp" button; defer push and email notifications to Post-MVP	Founder Decision

NOTE

One subtle sub-rule remains open under A2: whether unauthenticated guests can leave text comments (vs. signed-in members only to reduce spam). This is tracked explicitly as POQ-03 in Section 17.

4. Target Users & Evidence-Based Personas

CONNECT's intended initial audiences (Founder Decision) are college students & Gen Z friend groups, couples & partners, and families & relatives.

Launch Priority (Founder Decision + Hypothesis): Initial validation emphasizes college students and Gen Z communities (where the founder has direct Tier-1 campus network access). However, do not treat this segment as guaranteed to be the strongest long-term market—real beta usage across campus friends, duo/couple rooms, and gifting circles must validate where retention is strongest (Hypothesis).
4.1 User Personas (Behavioral Archetypes — Validate via Interviews)
Persona	Segment	Core Goal	Current Pain / Alternative	Primary Adoption Trigger	Key Abandonment Risk
Aanya (20, Tier-1 UG student)	College / Gen Z friends (Beta focus)	Pick coordinated outfits for fests/trips & organize group birthday gifts	WhatsApp link dumps, lost polls, manual UPI reminders	Fast web link friends can vote on instantly without app download	Friends ignore the link; adding items takes too long; broken previews
Rohan & Meera (23–25, busy/long-distance couple)	Couples & partners	Choose anniversary gifts, wedding-guest outfits & shared flat items	Sending links in personal WhatsApp chat; clunky screen-sharing	Clean, private "Us" space separate from daily messaging noise	Only 2 people—if WhatsApp feels "good enough," weak switching urgency
Priya (30, event coordinator)	Families & relatives (Post-MVP / expansion)	Coordinate wedding outfits, Diwali shopping & family gifts across cities	Large family WhatsApp threads, spreadsheets, duplicate gift anxiety	One simple link elders can view showing approved picks & totals	Mandatory logins; accessibility gaps; mistrust around wedding spend

For detailed market statistics and demographic sizing behind these cohorts, see Sections 9–11 of BRD.md.

5. Product Experience & Core Capabilities (A–I)
A. Private Shopping Rooms (MVP Core)
Users create private-by-default rooms with a custom name, optional description/budget note, and optional free-form tags—no mandatory occasion templates (Founder Decision).
Unique invitation link and short room code support instant sharing (e.g., into WhatsApp).
Supports 2-person (duo) and small group rooms identically in MVP, with room owners able to regenerate or revoke invite codes/links.
Guest friction handled (A2): Invited users landing via link can view the room and cast Approve/Reject/Maybe votes without mandatory signup; creating rooms, adding items, or editing splits requires creating an account.
B. Cross-Platform Product Discovery (MVP Core — Compliant Link Workflow)
Designed for products from Indian retailers including Amazon India, Myntra, Flipkart, Nykaa, Ajio, and any other online store URL.
Submission path: Paste a product URL → CONNECT attempts a lightweight, legally permitted metadata preview (e.g., title/basic preview where allowed and not blocked) AND always offers a fast manual product-entry/edit fallback (name, retailer, indicative price, optional size/variant note, link).
No false assumptions: Official retailer catalog APIs, live stock feeds, and commercial partnerships do not exist today (Verified Requirement from BRD Sec. 19). CONNECT must never promise real-time inventory or scrape/re-host copyrighted retailer images.
Trust labeling: All user-added/previewed prices and availability carry a visible "Indicative — verify on retailer site" indicator and timestamp of when added/updated.
C. Shared Wishlist (MVP Core)
Every suggested product lives in a structured shared wishlist view (not a buried chat timeline).
Each product card shows: item name, retailer label, product link, indicative price, optional size/color/variant note, who suggested it, comment count, approval status + vote tally, and any linked alternative suggestions.
Members can attach alternatives directly to an item so comparisons (e.g., "Myntra kurta ₹1,299 vs. Ajio kurta ₹999") stay grouped rather than scattered.
D. Collaborative Decisions (MVP Core — Simple Voting)
Every room member (and allowed guest per A2) can cast one vote per item: Approve, Reject, or Maybe, and change their vote at any time.
Clear visual status badges (Proposed, Discussed, In Shared Cart, Purchased, Archived/Skipped) make progress obvious at a glance.
MVP Default (A3): No hard unanimous or majority lock gate—vote counts are surfaced transparently, and signed-in members/owners can move items into the Shared Cart based on group consensus.
Post-MVP Options (Could / Later): Optional configurable room rules (Unanimous, Majority, Room-Owner Final Say) for larger groups such as weddings or families.
E. Unified Shared Cart (MVP Core)
Aggregates selected/approved items across multiple retailers into a single structured overview—organized with retailer groupings and an overall summary.
Displays per item: name, retailer, quantity, indicative unit/subtotal price, suggester, vote summary, assigned payment responsibility, optional size/variant, freshness indicator (e.g., "Added 4 days ago — price may have changed"), and outbound retailer link.
Shows estimated combined total with clear disclaimer that shipping, discounts, coupons, taxes, and live price changes apply separately at each retailer's checkout.
F. Payment Coordination (MVP: Responsibility Ledger Only)

Supports all three intended arrangements (Founder Decision):

One-person payment: One named individual covers the entire selected cart (e.g., "Aanya pays for all 4 items — ₹2,850").
Item-based split: Each individual pays for specific assigned products (e.g., "Rohan: Shirt ₹1,100; Kabir: Shoes ₹1,750").
Custom split: Members define agreed contribution amounts regardless of product ownership (e.g., "3-way birthday gift: ₹600 / ₹600 / ₹400"), showing remaining unassigned balance if totals don't match yet.
Critical Boundary (Verified Requirement — BRD Sec. 20): In MVP, CONNECT only records who owes whom and lets members mark shares as "Settled externally" (e.g., paid via Google Pay / PhonePe / Paytm / cash). CONNECT does not collect, hold, pool, escrow, or disburse money.
Future Evaluation (Later): Automated split collection or non-custodial UPI deep-links require legal/regulatory review and (for any pooling) RBI-authorized Payment Aggregator infrastructure.
G. Retailer-Specific Ordering (MVP: Outbound Handoff Only)
Each item (and retailer group in the Shared Cart) opens the originating official retailer URL in a new tab/app so users purchase directly on Amazon, Myntra, Flipkart, Nykaa, Ajio, etc.
Users can manually mark items as "Purchased" and note who placed the order (preventing duplicate gifts).
Explicit Exclusions: No universal checkout, no impersonating retailers, no fabricated invoices, no unauthorized password/credential collection, no automated browser-bot ordering.
Future Consideration (Later): Official order status, shipment tracking, or multi-seller ordering only via authorized retailer partnerships or open networks (e.g., ONDC) if validated commercially.
H. CONNECT WRAPPED & AI (Post-MVP / Future Only — Excluded from MVP)
Potential future capabilities: individual taste profiles, personalized recommendations, better alternatives/complementary picks, explainable duo/group compatibility, shopping personality archetypes, and seasonal shareable summaries.
Hard Guardrails:
Not forced into MVP (Founder Decision — deferred to Phase 2).
Requires sufficient consented in-app data before generating scores or summaries (no misleading percentages from 3 clicked items).
Explainable methodology & explicit limitation labels (never claim arbitrary percentages are scientific).
Explicit opt-in for any AI personalization or external purchase-history use.
I. Social & Occasion Experiences (Flexible Rooms Now; Sharing Cards Post-MVP)
Users may freely name/tag rooms for fashion, outfits, gifting, weddings, festivals, birthdays, trips, flat setup, or everyday shopping—no mandatory templates (Founder Decision).
Initial positioning emphasizes fashion, outfits & gifting (Founder Decision A1), while room structure stays universal.
Social sharing (personality cards, duo compatibility cards, moodboards, occasion highlights) is Post-MVP and must always be 100% user-initiated, opt-in, and stripped of private chats/budgets/unconsented member data.
6. User Roles and Permissions

Rooms are private by default. Nobody outside a room can discover, search, or read its contents unless explicitly holding a valid invite link/code.

6.1 Role Definitions
Role	Description
Room Creator / Owner	Signed-in user who created the room; controls membership, invite links, and room lifecycle.
Room Member	Signed-in user who joined via invite link/code and participates fully.
Invited User	Person who received an invite link/code but has not yet opened/joined the room.
Guest (Limited-Access)	Person who opened a valid invite link without creating an account (A2).
Payment Responsible Person	Existing Room Member assigned to pay for the whole cart or contribute a custom amount. (Modifier role — layered onto Member/Owner.)
Item Responsible Person	Existing Room Member assigned to pay for and/or purchase a specific item in the Shared Cart. (Modifier role — layered onto Member/Owner.)
6.2 Permissions Matrix (MVP Baseline)
Action	Owner	Member	Guest (No Account)	Invited User (Not Joined)	Payment / Item Responsible
View room, items, cart overview	Yes	Yes	Yes (via valid link)	Preview title only (POQ-03)	Yes (already Member/Owner)
View invite link / room code	Yes	Yes (copy/share)	No	No	Same as Member/Owner
Regenerate / revoke invite link	Yes	No	No	No	Same as Owner/Member
Edit room name / notes / tags	Yes	No (POQ-04)	No	No	Same as Owner/Member
Add product (link or manual)	Yes	Yes	No (signup prompt — A2)	No	Same as Owner/Member
Edit / remove product	Any item	Own added items (POQ-04)	No	No	Same as Owner/Member
Cast / change vote (Approve / Reject / Maybe)	Yes	Yes	Yes (with temp display name — A2)	No	Same as Owner/Member
Comment / suggest alternative	Yes	Yes	Open Question (POQ-03)	No	Same as Owner/Member
Move item to / remove from Shared Cart	Yes	Yes	No	No	Same as Owner/Member
Assign / edit payment splits	Yes	Yes	No	No	Can view & confirm own share
Mark own share "Settled externally"	Yes	Yes (own share)	No	No	Yes (own share + payer confirm)
Mark item "Purchased" on retailer	Yes	Yes	No	No	Yes (priority prompt)
Open outbound retailer link	Yes	Yes	Yes	No	Yes
Remove another member / guest	Yes	No	No	No	Same as Owner/Member
Leave room	Transfer first or close (POQ-04)	Yes	Close tab / clear session	Decline / ignore	Warns group of open balance
Close / archive / delete room	Yes	No	No	No	Same as Owner/Member

Unresolved Permission Decisions Requiring Founder Approval:

Should Guests be allowed to post text comments (spam risk) or strictly vote only? (POQ-03)
Can any Room Member move items to/from the Shared Cart and edit splits, or only the Owner? (POQ-04 — matrix recommends any Member for collaborative ease, pending founder sign-off.)
What happens if the Room Owner leaves or goes inactive for 30+ days? (Transfer to oldest active member vs. read-only archive — POQ-04.)
Should invited users who haven't signed in see a minimal room name preview or a locked privacy screen? (POQ-03.)
7. End-to-End User Journeys

(High-level product flows — exact screen layouts and transition logic belong in FRD.md.)

#	Journey & User Goal	Key Steps	Expected Product Response	Likely Failure Points & Recovery Options
J1	Account Creation & Onboarding — Start using CONNECT quickly & safely	Open PWA → tap Get Started → confirm 18+ age (A4) → sign up with minimal info → review concise plain-language privacy notice → land on empty Home / Create first room	Account created in minimal steps; privacy settings accessible immediately; zero dark-pattern opt-ins	User is <18 → clear respectful notice explaining Private Beta is 18+ pending review. Signup interrupted → resume cleanly without losing pending invite link.
J2	Creating a Private Shopping Room — Launch a shared space for an occasion or ongoing group	Tap New Room → enter room name + optional description/note/tag (no forced template) → room defaults to Private → generated invite link & short code displayed	Room created immediately with clear empty-state prompt ("Add your first item or invite someone")	Duplicate/confusing names allowed (private spaces); empty name prevented inline; network drop retries cleanly without duplicate rooms.
J3	Inviting People via Links or Codes — Bring friends/partner into the room	Tap Invite → choose Copy Link, Share to WhatsApp, or Copy Room Code → send externally	Generates non-guessable private link/code; shows current member list; owner can revoke/regenerate anytime	Link sent to wrong group chat → Owner taps Revoke Link (old link stops working immediately). Message ignored → gentle "Copy invite reminder" option (no spam).
J4	Joining an Existing Room — Enter a room with minimal friction	Open invite link (or enter code) → land inside room view. Guest (A2): enter display name to view & vote; Member: sign in/up to unlock adding items & splits	Smooth entry inside <5 seconds on mobile; clear banner showing what guests vs. signed-in users can do	Expired/revoked code → friendly error + ask Owner for fresh link. Guest tries to add item → inline signup prompt preserving room context (no lost place).
J5	Adding Products (Link or Manual) — Save items from any Indian retailer	Tap Add Item → paste URL → auto-preview attempts title/store/preview (if permitted) → user verifies/fills name, retailer, indicative price, size/variant note, optional reason → Save	Item appears immediately in Shared Wishlist with suggester badge, timestamp, and "Indicative price" label	Invalid URL / retailer blocks preview → seamless inline Manual Entry fallback pre-filling pasted URL. Duplicate URL detected → soft warning ("Already in room — view existing?").
J6	Viewing, Comparing, Commenting & Discussing — Evaluate options without chat chaos	Open Shared Wishlist → filter/compare side-by-side (retailer, price, votes) → read/add comments on a specific item → attach alternative link	Feedback stays anchored to each exact product; in-app activity badge flags unread updates; optional "Share update to WhatsApp" summary (A6)	Long comment thread or off-topic chat → keep item card compact with expandable comments. Guest tries to comment → follow POQ-03 rule.
J7	Approving, Rejecting & Suggesting Alternatives — Reach visible group consensus	Tap Approve, Reject, or Maybe on an item → optionally tap Suggest Alternative to link a better/cheaper pick → revise vote anytime	Live vote counts update for all room members; no hard block in MVP (A3); status reflects group activity clearly	Tie or disagreement → item remains clearly marked "Split decision" with comment prompt; user edits mind later → vote & tally update cleanly.
J8	Moving Approved Products into Shared Cart — Turn shortlist into buy-ready plan	Select desired item(s) → tap Add to Shared Cart → set quantity/size note → view cart grouped by retailer with estimated grand total	Unified cart displays total, item count, retailer groupings, stale-price indicators, and unassigned payment warning	Item price changed since added → user can update indicative price manually. Item out of stock later → mark "Unavailable / Swap" with link back to alternatives.
J9	Choosing Payment Arrangement — Agree who pays for what	Inside Shared Cart, choose: (1) One person pays all, (2) Item-based split, or (3) Custom split → assign members & rupee amounts → review balance summary	Calculates per-person totals cleanly; highlights unassigned/mismatched amounts; displays clear "Settle externally (e.g., UPI) — CONNECT does not process payments" notice	Split doesn't sum to cart total → non-blocking warning showing exact ₹ difference. Cart edited after split assigned → flags "Split needs review" until re-confirmed.
J10	Opening Retailer to Complete Purchase — Buy directly on trusted retailer site	Tap Open on [Retailer] next to an item or retailer group → redirected to official retailer product URL in browser/app	Outbound click logged (with consent) for anonymous product metrics; user completes checkout natively on retailer site (retaining Prime/Insider/COD perks)	Broken/moved retailer link → user sees link error on retailer, returns to edit/update URL inside CONNECT. User closes tab without buying → item remains in cart (not assumed purchased).
J11	Recording Purchase Completion & Settlement — Prevent duplicate buys & awkward money chats	Return to CONNECT → tap Mark Purchased (select buyer, optional personal note—no fabricated invoice) → assigned payers/friends mark shares Settled externally → payer can confirm receipt	Cart progress updates ("3 of 4 purchased • ₹650 pending"); group sees clear closure; optional "Share summary to WhatsApp" button (A6)	Partial purchase (only 2 of 4 items bought) → remaining items stay open. Retailer order cancelled/returned later → buyer toggles Cancelled / Returned and split recalculates/flags adjustment.
J12	Leaving, Removing Members, Closing Room & Account Deletion — Safe exit & data control	Leave: confirm exit (warn if open balance/owned room). Remove: Owner removes member + optionally revokes invite link. Close: Owner archives/deletes room. Delete Account: Privacy Settings → confirm permanent account deletion	Personal profile & credentials deleted; past room contributions anonymized as "Deleted Member" (A5) so active rooms stay usable; user receives clear confirmation	Owner tries to leave active room with others → prompt to transfer ownership or archive room first. Accidental deletion tap → clear confirmation step explaining irreversibility.
8. Product Requirements (PR-001–PR-036)

Priority Scale: Must (MVP essential) | Should (Strongly recommended for MVP/immediate fast-follow if solo bandwidth allows) | Could (Post-MVP expansion) | Later (Future vision requiring adoption, data, partnerships, or legal infrastructure)

8.1 Authentication & Onboarding
ID	Title	User Problem / Need	Expected Product Behavior	Priority	Acceptance Criteria	Dependencies / Open Decisions
PR-001	Minimal Account Creation & Sign-In	Users abandon apps demanding long forms before showing value	Simple sign-up/sign-in with minimal required fields and clear error messages; preserves any pending invite link through signup	Must	• New user completes signup cleanly on mobile.
• Pending invite link routes user back to the exact room post-signup.
• No non-essential profile fields mandatory.	Auth provider selection (TRD)
PR-002	18+ Beta Age Gate	First-year college students can be 17; DPDP requires strict parental consent for minors	Present clear 18+ confirmation during onboarding; politely block under-18 registration during Private Beta	Must	• User cannot create an account without confirming 18+.
• Clear explanation shown without punitive language.	A4; legal review before allowing <18
PR-003	Plain-Language First-Run Orientation	New users need to understand CONNECT ≠ WhatsApp ≠ marketplace checkout in seconds	Concise 1-screen or contextual onboarding explaining: Private rooms → Add any retailer link → Vote together → Buy on retailer & settle via UPI	Should	• Dismissible in 1 tap.
• Clearly states CONNECT is not a store and does not handle money.	UX copy review
8.2 Private Rooms & Invitations
ID	Title	User Problem / Need	Expected Product Behavior	Priority	Acceptance Criteria	Dependencies / Open Decisions
PR-004	Private-by-Default Room Creation	Users need a distraction-free, private place without rigid templates	Any signed-in user can create a room with name + optional note/tag; rooms are private and unsearchable by default	Must	• Room created without requiring an occasion template.
• Unauthenticated outsiders cannot discover or list the room.	—
PR-005	Unique Invite Links & Short Room Codes	Sharing rooms on WhatsApp must be instant and typo-safe	Each room generates a unique shareable link and short code with one-tap Copy and WhatsApp share actions	Must	• Valid link/code opens the target room.
• Invalid codes return a clear, helpful message.	Link format (TRD)
PR-006	Invite Revocation & Regeneration	Links forwarded accidentally can expose private shopping plans	Room Owner can revoke the active link/code and generate a new one immediately	Must	• Old link/code stops granting access immediately after revocation.
• Existing joined members keep access unless removed separately.	—
PR-007	Guest View & Voting Access	Mandatory signup causes huge invite drop-off among friends	Guests opening a valid link enter with a temporary display name to view the room and vote (A2); actions like creating rooms, adding items, or editing splits prompt signup	Must	• Guest views wishlist/cart and casts/changes votes without account creation.
• Attempting restricted action shows contextual signup prompt without losing room state.	A2; guest commenting open (POQ-03)
PR-008	Member Removal, Leave & Room Closure	Groups change; rooms end after occasions	Owner can remove members; members can leave; Owner can archive or delete a room; Owner leaving prompts ownership transfer or closure	Must	• Removed user immediately loses access.
• Member with open split balance sees warning before leaving.
• Archived rooms become read-only.	POQ-04 (owner inactivity rule)
PR-009	Optional Occasion Tags & Templates	Larger events (weddings, trips) may benefit from gentle presets later	Offer optional non-mandatory room presets/tags (e.g., Outfit, Gift, Wedding, Trip) without locking room structure	Could	• Presets remain optional.
• Users can rename/customize freely.	Phase 2 UX validation
8.3 Product Sharing, Link Handling & Manual Entry
ID	Title	User Problem / Need	Expected Product Behavior	Priority	Acceptance Criteria	Dependencies / Open Decisions
PR-010	Multi-Retailer URL Submission	Products live across Amazon India, Myntra, Flipkart, Nykaa, Ajio & D2C sites	Signed-in members paste any retailer product URL to add it to the room; detects and highlights recognized Indian retailer name automatically where identifiable	Must	• Accepts valid web product URLs from any store.
• Rejects malformed/unsafe links with plain-language feedback.	No retailer API assumed
PR-011	Compliant Metadata Preview (Best-Effort)	Typing everything manually hurts speed and delight	Where technically accessible and legally permitted, fetch basic link preview metadata on submission; never scrape bulk catalogs or permanently re-host copyrighted retailer images without permission	Should	• Shows preview when allowed and lets user edit before saving.
• Fails silently into manual entry (never blocks submission).	Legal review (POQ-05); retailer blocking behavior
PR-012	Fast Manual Product Entry Fallback	Many Indian fashion retailers block automated link previews	Clean, fast form allowing manual entry/override of product name, retailer name, indicative price (₹), optional size/variant, and optional note/link	Must	• User can add an item in <30 seconds even when link preview fails.
• Fields clearly distinguish required (name + retailer or link) vs. optional.	—
PR-013	Indicative Price & Freshness Labeling	Prices and stock change constantly without live retailer APIs	Display "Indicative — verify on retailer site" label and "Added/Updated [date]" indicator on every item and cart view; allow members to manually refresh the indicative price	Must	• Every displayed price carries the indicative disclaimer & timestamp.
• Manual edit updates timestamp and logs editor.	BR-003 (BRD)
PR-014	Duplicate Product Warning	Multiple friends often paste the same link independently	Detect matching normalized links within the same room and alert the user before creating a duplicate card	Should	• Prompts "This link may already be in this room — View existing or Add anyway."
• Does not silently discard user input.	—
PR-015	Official Affiliate Feed / Live Price Sync	Improves price freshness and explores monetization later	Integrate official affiliate APIs/feeds (e.g., Amazon Creators API, Admitad/Cuelinks) only once approved, with mandatory disclosures	Could	• Only official, ToS-compliant sources used.
• Clear disclosure badge shown on affiliate links.	Affiliate approvals & legal entity (Phase 2)
8.4 Shared Wishlist, Comments & Decisions
ID	Title	User Problem / Need	Expected Product Behavior	Priority	Acceptance Criteria	Dependencies / Open Decisions
PR-016	Structured Shared Wishlist View	Replaces scrolling through chaotic WhatsApp media threads	Displays all proposed items with name, retailer, indicative price, suggester, vote counts, comment count, status badge, and direct link	Must	• Easy to scan on mobile screens.
• Simple sort/filter by status, retailer, or suggester.	—
PR-017	Item-Level Comments & Alternative Suggestions	Opinions get separated from the exact item in group chats	Anchored comment thread per product plus ability to link an existing/new item as an "Alternative to [Item]"	Must	• Comments appear under the exact product with author & timestamp.
• Alternatives remain visibly grouped/linked for comparison.	Guest commenting pending POQ-03
PR-018	Simple Voting (Approve / Reject / Maybe)	Groups need fast, unambiguous opinion signals without rigid bureaucracy	One vote per participant per item (Approve, Reject, Maybe); visible tally and voter breakdown; editable anytime (A3)	Must	• Single tap to vote or change vote.
• Live totals reflect latest state.
• No hard unanimous/majority block prevents progressing in MVP.	A3 confirmed
PR-019	Configurable Group Approval Rules	Larger groups (families/weddings) may want formal sign-off thresholds	Allow room owners to opt into Unanimous, Majority, or Owner Final Approval modes	Could	• Off/optional by default.
• Clear explanation shown inside room when active.	Phase 2 demand validation
PR-020	Side-by-Side Product Comparison View	Comparing 2–3 similar outfits/gifts across stores on mobile is clumsy	Lightweight comparison drawer/view showing price, retailer, size note, suggester, and vote counts side by side	Should	• Works cleanly on narrow mobile viewports.
• Supports comparing at least 2–3 selected items.	—
8.5 Unified Shared Cart & Payment Responsibility
ID	Title	User Problem / Need	Expected Product Behavior	Priority	Acceptance Criteria	Dependencies / Open Decisions
PR-021	Unified Multi-Retailer Shared Cart	No single overview of approved buys scattered across retailers	Consolidates selected items across retailers with quantities, variant/size notes, suggester, approval summary, retailer groupings, and estimated combined total	Must	• Estimated total recalculates immediately on quantity/price/item changes.
• Disclaimer states retailer checkout totals (tax, shipping, coupons) may differ.	—
PR-022	Three Payment-Responsibility Arrangements	Groups split gifts, outfits & shared buys in different ways	Supports switching between: (1) One person pays all, (2) Item-based split, (3) Custom rupee split across signed-in room members	Must	• All 3 modes available in Shared Cart.
• Clear per-person amount owed summary.
• Shows warning if custom split ≠ estimated total.	BR-006 (BRD)
PR-023	External Settlement Disclaimer & Tracking	CONNECT must never imply custody or trigger RBI PA obligations	Prominent notice: "Settle externally via UPI/cash — CONNECT does not process or hold money." Members can mark shares "Settled externally" and payer can confirm	Must	• Notice visible on every split summary.
• Zero bank/UPI credential collection inside MVP.
• Changing cart post-assignment flags splits for re-review.	Regulatory boundary (BRD Sec. 20)
PR-024	Automated Split Collection / Non-Custodial Deep-Links	Eliminates manual follow-ups at scale	Explore pre-filled P2P UPI deep-links or RBI-compliant PA partner flows only after legal/regulatory clearance	Later	• Not activated without formal legal sign-off & required licensing/partnerships.	Legal counsel, entity & PA partner (Phase 3)
8.6 Retailer-Specific Purchasing Handoff
ID	Title	User Problem / Need	Expected Product Behavior	Priority	Acceptance Criteria	Dependencies / Open Decisions
PR-025	Direct Retailer Outbound Handoff	Users keep loyalty perks, COD, returns & trust with retailers	Prominent Open on [Retailer] button opens original official retailer URL cleanly in a new tab/app; warns if URL appears broken/missing	Must	• 100% of purchase buttons redirect to originating retailer URL.
• Never mimics a retailer checkout page or generates fake invoices.	—
PR-026	Manual Purchase & Cancellation Status Tracking	Prevents duplicate gift buying & reflects real-world order changes	Members can mark items Purchased (with buyer name + optional personal note), Cancelled, or Returned; reflects updated status across cart & split summary	Must	• Purchased items clearly separated from pending items.
• Marking Cancelled/Returned flags related split amounts for adjustment.	—
PR-027	Official Order / Tracking Sync & ONDC Evaluation	Users would love automatic shipping updates inside CONNECT later	Evaluate official partner APIs or ONDC Buyer App participation only in Phase 3	Later	• No unauthorized scraping, email parsing, or credential collection used.	Commercial partnerships / ONDC (Phase 3)
8.7 Notifications, Profiles & Privacy Controls
ID	Title	User Problem / Need	Expected Product Behavior	Priority	Acceptance Criteria	Dependencies / Open Decisions
PR-028	In-App Activity Indicator & WhatsApp Update Share	Users miss updates without notifications, yet push/email adds MVP bloat	Simple unread activity indicator inside room list + one-tap "Share update to WhatsApp" generating a privacy-safe text summary (no private chat dump) (A6)	Must	• Unread updates visibly highlighted in-app.
• WhatsApp share text is previewed/user-initiated—never sent automatically.	A6 confirmed
PR-029	Optional Push / Email Notifications	Brings members back when votes or items change after MVP	User-controlled, granular notification preferences (invites, votes, comments, split changes)	Could	• Opt-in only; easy mute per room.
• Quiet/digest defaults to avoid fatigue.	Notification infra & PWA platform limits (Post-MVP)
PR-030	Minimal Profile & Personal Preferences	Users need lightweight identity inside rooms without public social profiles	Editable display name, optional avatar/initials, and room-relevant preferences; no public follower graph or public profile in MVP	Must	• Profile info visible only inside rooms the user joined.
• Zero public directory searchability.	—
PR-031	Privacy Controls, Data Export & Account Deletion	Privacy is Principle #5 (non-negotiable) and DPDP-aligned	Dedicated Privacy & Data panel displaying plain-language collection summary, consent toggles (e.g., optional analytics), and self-service Delete Account flow anonymizing past room items as "Deleted Member" (A5)	Must	• User can toggle optional analytics anytime.
• Account deletion removes personal identity/credentials and anonymizes shared-room contributions as "Deleted Member".	A5; legal review of DPDP erasure SLA
PR-032	Explicit External-Data Consent Gate	Future personalization must never quietly read purchase histories	Dedicated opt-in flow explaining exact data scope, purpose, retention, and 1-tap revocation before any external purchase history integration exists	Later	• Off by default; core app works fully if declined.	Legal review & official partner API (Phase 2/3)
8.8 AI, CONNECT WRAPPED & Social Sharing (Deferred — Post-MVP / Future)
ID	Title	User Problem / Need	Expected Product Behavior	Priority	Acceptance Criteria	Dependencies / Open Decisions
PR-033	Opt-In CONNECT WRAPPED Summaries	Memorable, identity-driven recap strengthens retention post-PMF	Seasonal/occasion summary of consented in-app shopping taste (categories, brands, style habits, memorable picks) — generated only after meeting minimum activity threshold	Could	• Explicitly opt-in.
• Shows "Still learning your taste" when data is sparse instead of fabricating insights.	Sufficient Phase 1/2 usage data; POQ-08
PR-034	Explainable Shopping Compatibility	Fun duo/group insight—must feel honest, never pseudo-scientific	Deterministic, explainable compatibility estimate with plain-language basis ("Based on X shared items") and disclosed limitations	Could	• Hidden until minimum shared-item threshold met.
• Requires mutual consent for duo/group visibility.	POQ-08 methodology decision
PR-035	Privacy-First AI Recommendations & Alternatives	Helps discover better options & balance group preferences later	Opt-in discovery suggestions derived from consented room signals, clearly labeled "AI Suggestion" with reason & feedback control	Later	• Never overrides user control or exposes private rooms to external models without safeguards/consent.	AI budget/economics + legal review
PR-036	User-Controlled Social Share Cards	Optional organic growth format via Instagram Stories / WhatsApp	User selects which highlights/cards to export; strips exact prices, private comments, and other members' identities by default unless mutually approved	Could	• 100% manual preview-and-share.
• Zero auto-posting or accidental private-data leaks.	Phase 2 design + WRAPPED validation
9. Product Quality Expectations

(Separating Actual Requirements from Proposed Targets—no unverified industry claims.)

Quality Area	Actual Product Requirement	Proposed Beta Target (Hypothesis — Measure & Adjust)
Ease of Use & Low Friction	First-time user creates a room or casts a guest vote without reading documentation; clear plain-language labels everywhere.	Create room + add first item in ~60–90 seconds; guest opens link → votes in <20 seconds (proposed UX goal).
Mobile Usability & Responsiveness	Designed mobile-first (A1) for common Android/iOS smartphone viewports with comfortable tap targets, readable text, and usable desktop/tablet layout.	Smooth experience on mid-range Android devices & mobile browsers used by Indian college students.
Accessibility	Strong color contrast, readable font sizes, semantic labels for assistive tools, never relying on color alone to show Approve/Reject status (always pair icon + text).	Align design checks with standard accessible contrast & keyboard/screen-reader usability practices.
Performance & Reliability	Core room views, voting, and cart updates must feel snappy on typical Indian 4G connections; clear loading states and graceful failure recovery.	Fast usable initial load & reliable save feedback without silently dropping votes or comments (exact ms budgets belong in TRD).
Feedback & Error Recovery	Every user action (save, vote, split edit, copy link, delete) gives visible confirmation or actionable recovery guidance—zero silent failures or cryptic errors.	Clear empty states, inline validation, and retry buttons on network issues.
Privacy & User Control	Private-by-default rooms, transparent consent notices, zero third-party ad trackers, easy self-service account deletion, and guest boundary clarity.	Zero unintended private-room exposure incidents during Private Beta.
Trustworthy Product & Payment Info	Indicative-price disclaimers, freshness timestamps, explicit non-custodial payment notice, direct official retailer links, and no fabricated invoices/scores.	Users consistently understand CONNECT coordinates rather than sells/holds funds (verify in beta interviews).
International Scalability Readiness	Avoid unnecessarily locking product copy/concepts to a single currency, retailer list, or payment app so future multi-country support remains clean.	Keep India-first labels natural (₹, UPI examples) while structuring terminology generically in UX design.
10. MVP Scope and Product Roadmap

IMPORTANT

Solo-Founder Scope Discipline: Building as a beginner solo developer at ~2–3 hours/day with ₹0–₹2,000/month (A1) means every unnecessary screen delays real user learning. The MVP exists strictly to answer one question: Do real groups prefer CONNECT over coordinating shopping in WhatsApp + Instagram + retailer apps + UPI?

Scope Tier	Included Capabilities	Explicit Rationale
MVP (Phase 1 — Months 1–6 target, A1)	Private rooms & invite link/code (PR-004–006); 18+ minimal auth & guest view/vote (PR-001–002, PR-007); URL submission + best-effort preview + manual fallback + indicative labels (PR-010–013); shared wishlist, comments/alternatives & simple Approve/Reject/Maybe (PR-016–018); unified shared cart & 3-mode payment responsibility ledger (PR-021–023); outbound retailer links + manual purchased/cancelled tracking (PR-025–026); in-app activity indicator + WhatsApp share summary (PR-028); privacy/deletion controls (PR-030–031)	Minimum complete loop from discovery → consensus → cart → split → retailer handoff → settlement record needed to beat WhatsApp honestly.
Post-MVP (Phase 2 — Only if MVP validates retention)	Optional occasion presets (PR-009); configurable approval rules (PR-019); official affiliate API/feeds + mandatory disclosures (PR-015); opt-in push/email notifications (PR-029); rule-based CONNECT WRAPPED & explainable Compatibility Score (PR-033–034); user-controlled social share cards (PR-036)	Adds monetization, retention delighters & larger-group flexibility only after core rooms prove repeat usage and data density.
Future Vision (Phase 3 — Scale, partnerships & funding)	Compliant payment collection / non-custodial deep-links (PR-024); official retailer order/tracking sync or ONDC (PR-027); external-data opt-in & AI shopping companion (PR-032, PR-035); trips/events/non-shopping collaboration; localization & international expansion	Requires entity registration, commercial partnerships, regulatory approvals, AI unit economics, and team bandwidth.

Explicitly Excluded from MVP: Native iOS/Android app-store apps, CONNECT WRAPPED, AI chatbots/recommendations, automated ordering, universal checkout, invoice generation/parsing, holding/pooling customer money, push/email notifications, mandatory occasion templates, public social feeds, ads, and paid subscriptions.

11. Edge Cases and Failure Scenarios
Edge Case / Failure Scenario	Expected Product Handling	Who Controls Resolution?
Invalid, expired, or unsupported product link	Validate format inline; if preview fails/unsupported, auto-open manual entry keeping URL attached as reference; never block saving.	CONNECT (graceful fallback) vs. Retailer (URL availability)
Duplicate products added	Soft warning when normalized URL matches an existing room item (View existing vs. Add anyway for different size/color).	CONNECT
Price or availability changes after adding	Display "Indicative — verify on retailer site" + timestamp; let members manually edit price or flag Out of Stock.	Retailer (live truth); CONNECT (honest disclaimer & manual update)
Product goes unavailable after approval	Member marks item Unavailable; item shifts visibly out of ready-to-buy total with prompt to pick a linked alternative.	Retailer (stock); CONNECT (status visibility)
Different retailer listings for similar items	Kept as distinct items (different URLs/policies) linked via Alternative tagging so users compare price/trust side by side.	CONNECT (comparison) & User (choice)
Members disagree or change votes	Votes stay editable; tie/split state remains visibly neutral so group can discuss in comments and decide without rigid lockout (A3).	CONNECT (transparency) & Group (decision)
Room owner becomes inactive or leaves	Leaving prompts ownership transfer or room archival. Inactive owner (e.g., 30+ days) remains Open Question POQ-04.	CONNECT
Expired, revoked, or forwarded invitations	Revoked/regenerated link immediately blocks new entrants; friendly message asks user to request a fresh invite.	CONNECT (access control)
Unauthorized access attempt	Private room returns access-denied/not-found without leaking room name, member count, or contents.	CONNECT
Payment responsibility changes after cart approval	Editing item prices, quantities, or membership marks the split "Needs review" and alerts room members via in-app indicator.	CONNECT
Partial purchases & incomplete settlements	Individual items toggle Purchased independently; pending items & unpaid shares remain clearly visible until resolved.	CONNECT (tracking); Users/UPI (actual transfer)
Retailer-side cancellations, refunds & returns	Members toggle Cancelled / Returned inside CONNECT; prompts group to adjust external UPI settlement. CONNECT cannot force retailer refunds.	Retailer / Payment Provider (real refund); CONNECT (ledger update)
User leaves room or deletes account	Leaving warns of open balances. Deleting account anonymizes contributions as "Deleted Member" (A5) while preserving active room usability.	CONNECT (subject to DPDP counsel review)
Connectivity failures / interrupted sessions	Preserve typed drafts where feasible, show clear retry option, prevent duplicate submissions/votes on repeated taps.	CONNECT (resilience) & Network
Conflicting edits by multiple members	Reflect latest saved update cleanly with subtle notice if another member updated the same price/cart/split moments earlier.	CONNECT
12. Product Analytics and Success Metrics

Important Note: All numerical targets proposed in BRD.md (Section 22.1) are unproven hypotheses, not validated industry benchmarks. Phase 1 uses lightweight, consented analytics strictly to establish honest baselines.

Metric Category	Metric Definition	Why It Matters	Proposed Baseline Experiment / Validation Method
Activation	% of signed-up creators who create 1st room AND add ≥2 items	Separates curiosity from genuine shopping intent	Track first 30 beta signups; interview users who drop off before item #2.
Invitation Acceptance	% of shared invite links opened & resulting in a vote or join	#1 existential metric—tests whether WhatsApp friends actually click into CONNECT	Compare guest-vote flow vs. signup-prompted attempts; log drop-off step.
Room Creation & Participation	Rooms created/user & % of rooms with ≥2 active participants (track Duo 2-person vs. Group 3+ separately)	Distinguishes true collaborative rooms from solo bookmark lists	Segment campus cohorts by room size during 60-day beta window.
Product Sharing	Items added per active room; % auto-preview vs. manual fallback; median time to add	Checks whether link friction or broken previews kill momentum	Compare abandonment rates when preview succeeds vs. fails.
Decision Completion	% of active rooms with ≥1 vote & ≥1 item moved into Shared Cart	Validates core upgrade over messy WhatsApp threads	Observe whether groups use Approve/Reject/Maybe organically without coaching.
Shared Cart Usage	% of rooms reaching Shared Cart & selecting a payment arrangement	Tests Pillar #2 (simplified group purchasing)	Track split mode mix: 1-person vs. item-based vs. custom split.
Purchase Handoff	% of Shared Cart items generating outbound retailer clicks + % marked Purchased	Closest non-integrated proxy to real commercial intent	Cross-check click logs with post-occasion user interviews (detect silent drop-off).
Repeat Usage & Retention	% of activated users returning to any room within 30 days (D30)	Primary PMF gate—proves habit beyond one-time curiosity	Cohort view across weeks 1–8; inspect why returning users came back.
User Satisfaction	Post-occasion quick pulse + qualitative question: "Would you use this instead of WhatsApp next time?"	Measures emotional preference honestly vs. polite compliments	Short interview with 15+ active rooms after real events (fests/birthdays/trips).
Privacy & Trust Incidents	Count of unauthorized-access reports, unconsented exposure bugs, or deletion failures	Non-negotiable Principle #5 health check	Target 0 confirmed incidents; immediate pause/fix if any occurs.
13. Privacy, Safety and Trust
Requirement	Concrete Product Safeguard	Legal Review Flag
Private rooms by default	Zero public listing, zero search indexing, non-guessable invite codes/links, owner revoke control (PR-004, PR-006).	—
Explicit invitation & membership control	Only holders of active link/code access room; owner removes members cleanly (PR-008).	—
Zero unconsented room exposure	Private items, comments, budgets, and member preferences never appear in external previews, analytics exports, or future share cards without explicit consent.	—
Transparent consent for optional data	Plain-language notice explaining what data is collected & why; optional analytics toggleable anytime (PR-031).	Legal review (DPDP Act 2023 & Rules 2025)
Explicit authorization for external history	Future purchase-history or order integrations are strictly opt-in, off by default, revocable (PR-032).	Legal review (DPDP + retailer ToS)
Self-service user privacy controls	In-app view of key data collected, consent settings, and account deletion anonymizing room history as "Deleted Member" (A5, PR-031).	Legal review (DPDP erasure scope vs. shared-room integrity)
User-controlled social sharing	Future share cards previewed manually before export; hide prices/chats/peer identities unless mutually allowed (PR-036).	—
Transparent AI explanations	Future WRAPPED/compatibility outputs clearly label data source, sample size, and limitations (PR-033–035).	Legal review (profiling/AI notices)
Younger-user safeguards	Private Beta restricted to 18+ (A4) until verifiable parental-consent requirements are legally reviewed.	Legal review (mandatory before allowing <18)
Moderation & abuse baseline	Basic ability for Owner to remove members/comments and a simple in-app "Report Issue / Abuse" contact path for IT Rules readiness.	Legal review (IT Rules 2021 Grievance Officer obligations)

No claim in this document constitutes definitive legal compliance certification. Engage qualified Indian legal counsel before public expansion, monetization, or lowering the 18+ gate.

14. Dependencies and Constraints
Dependency / Constraint	Current Status	Fallback Experience if Unavailable
Retailer product-link previews (Open Graph / metadata)	Variable / Unassured — retailers may throttle or restrict previews	Always-on fast Manual Product Entry (PR-012) keeping the pasted URL intact.
Official retailer APIs & commercial partnerships	None exist today (BRD Sec. 19)	User-submitted URLs + direct outbound redirects (PR-025); indicative price disclaimers.
Affiliate programmes (Admitad, Cuelinks, Amazon Associates)	Not onboarded yet (Post-MVP)	MVP stays 100% free/unmonetized; standard non-affiliate outbound links work cleanly.
Payment-provider / UPI collection rails	Not permitted in MVP without PA/regulatory readiness	Pure responsibility ledger + "Settle externally via UPI/cash" workflow (PR-023).
Notification infrastructure (push/email)	Deferred (A6)	In-app activity indicator + manual "Share update to WhatsApp" summary (PR-028).
AI services & sufficient preference data	Deferred (Phase 2+)	Core shopping collaboration runs with zero AI dependency and ₹0 AI cost.
Privacy, copyright & legal review	Required before public expansion	Private small 18+ campus beta + strict no-scraping / no-image-rehosting posture.
Solo founder resources (A1)	Confirmed constraint: beginner dev, ~2–3 hrs/day, ₹0–₹2k/mo	Strict MVP exclusions (Section 10); cut optional Should/Could items before compromising core flow or privacy.
15. Competitive Differentiation

CONNECT does not win merely by "putting wishlist + chat + split in one app." It earns switching only if the specific end-to-end experience below feels demonstrably better on mobile:

Existing Alternative	What It Does Well	Where CONNECT Must Be Demonstrably Better
WhatsApp Groups	Zero switching cost, instant replies, universal habit	Zero link burial: every item stays structured with side-by-side prices, votes, alternatives, and a clean Shared Cart total instead of disappearing under memes and chat noise.
Instagram Sharing & Saved Posts	Rich trend discovery & fast Reels sharing	Cross-platform decision hub: Instagram is great for finding looks; CONNECT brings IG-inspired finds from Myntra, Ajio, Nykaa & Amazon together with group voting & splits.
Retailer Wishlists & Carts	Native live prices, loyalty perks & instant checkout	Retailer neutrality: real groups rarely shop from only one store. CONNECT coordinates across stores and hands off checkout back to each retailer cleanly.
Screenshots & Spreadsheets	Full flexibility, custom columns	Effortless mobile interaction: zero pinching/zooming Excel sheets or re-reading cropped screenshots; 1-tap voting, clean live cart total, and direct clickable links.
UPI Manual Split Coordination	Instant free money transfer (no fees)	Pre-purchase context + zero paywall: connects which agreed items belong to whom before anyone pays—without Splitwise's daily free-tier cap backlash.
16. Validation and Launch Strategy

(Audience selection—including college students/Gen Z—remains a Hypothesis to test with real behavior, not an assumed winner.)

Step 1 — Problem Interviews (Pre-Build, ~1–2 Weeks):
Conduct 10–15 short conversations across Tier-1 college friend groups and 3–5 couples/family coordinators.
Ask about their last real group purchase (not hypotheticals): "Show me the WhatsApp chat. What got lost? How did you split money?"
Pinpoint the 1–2 most acute, recurring scenarios (test whether fashion/outfits/gifting truly beats trips/electronics/dorm buys).
Step 2 — Clickable Prototype Test (~1–2 Weeks):
Test a lightweight visual flow (paste link → vote → cart → split → open retailer) with 6–10 people to catch confusing terms, onboarding friction, and guest-access reactions before writing product code.
Step 3 — Small Private Beta (18+ Tier-1 Campus Network):
Seed 8–15 intact real friend/duo groups facing an actual upcoming purchase (fest, birthday, trip, wedding-guest outfit).
Observe real behavior (not polite feedback): Do friends click the link? Do they vote? Do they finish inside CONNECT—or quietly slip back to WhatsApp?
Step 4 — Abandonment & Expansion Gate:
Interview every room that stalls after Day 1 to uncover exact drop-off triggers (link preview broke? friends refused? forgot to open PWA?).
Expand to Post-MVP ONLY if real behavior shows repeatable multi-player engagement and returning rooms (see BRD Gate 1 hypotheses: e.g., multi-player rooms, invite conversion, and D30 return rate). Otherwise, iterate on UX/wedge or pivot segment (e.g., lean harder into 2-person duo rooms or gifting/weddings).
17. Open Questions for Founder Approval
ID	Open Question	Why It Matters	Analyst Recommendation (NOT a Founder Decision)
POQ-01	Initial target segment & sharpest use case — Keep broad campus fashion/gifting wedge or narrow strictly to group gifting / fest outfits / couples?	A sharper launch hook makes WhatsApp-switching pitch clearer and drives faster interviews.	Recommendation: Keep rooms open/free-form, run pre-build interviews across both friend groups and duo/couples, and let real pain dictate the beta headline.
POQ-02	Exact MVP Should cutline — Include PR-003 (orientation), PR-011 (auto link preview), PR-014 (duplicate alert), and PR-020 (side-by-side compare) in Beta v1, or ship pure Must items first?	Solo dev at 2–3 hrs/day risks slipping past 6 months if all Should items sneak in upfront.	Recommendation: Ship all Must items first to real beta users; add PR-011/PR-020 fast-follow once core room/invite loop works end-to-end.
POQ-03	Guest permissions detail — Can unauthenticated guests leave text comments (higher engagement, higher spam risk), and what should an unjoined invited user see before entering?	Balances WhatsApp-to-CONNECT conversion against privacy/moderation safety (A2).	Recommendation: Guests can view + vote only in MVP (commenting requires quick signup to deter spam). Pre-join screen shows "You're invited to a private CONNECT room" without exposing items until opened via valid link.
POQ-04	Room editing & inactive-owner governance — Can any Member edit cart/splits, or Owner only? And what happens if an Owner stays inactive for 30+ days?	Prevents stuck rooms and awkward permission conflicts inside casual friend groups.	Recommendation: Allow any signed-in Member to edit Shared Cart/splits (with visible edit attribution) for casual ease; transfer inactive ownership to the longest-active Member after warning (Phase 2).
POQ-05	Legal posture for retailer Open Graph previews	Automated fetching of retailer thumbnails touches Copyright Act 1957 & retailer ToS (especially Amazon).	Recommendation: Consult Indian tech lawyer before enabling automated thumbnail storage; default to text/domain preview cards + user-editable details if uncertain.
POQ-06	Long-term approval/voting defaults — When Post-MVP adds configurable rules, should 2-person rooms ever auto-default to Unanimous?	Shapes Phase 2 UX simplicity vs. group control.	Recommendation: Decide strictly after analyzing MVP vote behavior in duo vs. group rooms.
POQ-07	Post-MVP notification preferences — Web Push vs. Email vs. WhatsApp-assisted reminders?	Affects re-engagement cost, browser support, and privacy expectations.	Recommendation: Keep A6 (in-app + manual WhatsApp share) in MVP; test opt-in email digests before investing in cross-browser push infra.
POQ-08	CONNECT WRAPPED & compatibility score methodology	Arbitrary percentages erode trust; sparse data undermines value.	Recommendation: Defer to Phase 2; commit to deterministic, transparent weights with a hard minimum shared-item threshold before showing scores.
POQ-09	When to lower the 18+ beta gate	First-year college students include 17-year-olds.	Recommendation: Keep 18+ (A4) until legal counsel signs off on verifiable parental-consent flows under DPDP Rules 2025.
POQ-10	Monetization impact on product UX	Undecided revenue model affects future disclosure UI, sponsored slots, and trust.	Recommendation: Keep MVP 100% free & ad-free. If Phase 2 tests affiliate links, show prominent CCPA/ASCI disclosure labels and never distort private room ordering or rankings.
POQ-11	Future launch platform beyond PWA	If PWA push/share-sheet limits hurt retention post-beta, should CONNECT invest in a mobile wrapper/native app?	Recommendation: Re-evaluate strictly after Phase 1 beta data—avoid native app-store overhead before PMF.
18. Final Product Scope Summary
Dimension	Summary
Product Vision	"Shopping together, without having to be together" — shopping-first private collaborative rooms evolving gradually into social commerce & broader group collaboration.
Primary Users (Beta)	Tier-1 Indian college students & Gen Z friend groups (18+), with couples/partners tracked closely alongside and families/relatives as long-term expansion.
Core Problems Solved	Link/screenshot burial in WhatsApp, lack of multi-retailer comparison, unclear item-level approval consensus, and clumsy pre-purchase payment-split coordination.
Essential MVP Capabilities	Mobile-first PWA; private rooms + revocable invite links/codes; 18+ minimal signup & guest view/vote; multi-retailer URL submission + manual fallback + indicative labels; shared wishlist, anchored comments/alternatives & simple Approve/Reject/Maybe; unified cart & 3-mode split ledger (external UPI settlement); outbound retailer links + manual purchase/cancellation tracking; in-app activity + WhatsApp share summary; DPDP-aligned privacy & account deletion ("Deleted Member" anonymization).
Explicitly Excluded from MVP	Native apps, CONNECT WRAPPED, AI chatbots/recommendations, automated ordering, universal checkout, invoice fabrication/parsing, money pooling/processing, push/email notifications, mandatory templates, public feeds, ads, subscriptions.
Key Dependencies	Compliant link-preview access vs. manual fallback; user invite participation; future affiliate/API approvals (Post-MVP); legal/DPDP/copyright review; solo-founder bandwidth (2–3 hrs/day, ₹0–₹2k/mo).
Main Product Risks	Losing to WhatsApp's zero switching cost; multi-player invite drop-off; one-and-done retention; broken retailer previews; solo-dev scope creep; privacy/copyright/minor-age compliance mistakes.
Success Criteria	Behavioral evidence from real campus occasions—invite conversion, multi-player room rate, decision/cart completion, outbound clicks, D30 retention, and zero privacy/trust incidents. (Specific BRD targets remain hypotheses.)
Open Decisions	POQ-01–POQ-11 (most urgent pre-build: POQ-02 Should cutline, POQ-03 guest commenting/pre-join view, POQ-04 member edit/owner rules, POQ-05 legal review of previews).
19. Consistency Check Against Part 1, Part 2 & CONNECT-BRD-001
Check Item	Status	Notes / Highlighted Tension
BRD proposals vs. PRD Part 2 warning	Resolved & Flagged	PRD Part 2 warned not to automatically approve BRD proposals (PWA, ₹0–₹2k/mo, 4–6 mo, fashion/gifting wedge). They are included as MVP baseline only because the founder explicitly re-confirmed them in A1 on 2026-12-28—not copied blindly from the BRD.
Audience priority vs. validation caution	Aligned	Launch emphasizes college students/Gen Z (Founder Decision), while Section 4 & Section 16 explicitly treat segment superiority as a hypothesis to verify (and track duo/couples separately).
Guest access (A2) vs. Private-by-default rooms	Consistent (1 Sub-Item Open)	Valid invite link grants view + vote without signup; no public room discovery. Exact guest commenting rule & pre-join screen left open (POQ-03) rather than silently invented.
Account deletion (A5) vs. DPDP erasure	Consistent (Legal Review Flagged)	"Deleted Member" anonymization preserves active rooms while stripping personal identity; flagged for Indian legal review to ensure statutory DPDP Act compliance.
Core value priority order	100% Consistent	Shared cross-platform space → Simplified group buying → Collective decisions → Personalized social/AI. No AI or social bloat forced into MVP.
Non-custodial payment boundary	100% Consistent	All 3 payment arrangements supported as ledger-only in MVP; external UPI settlement; zero conflict with RBI PA Directions 2025.
No-code / No-TRD / No-FRD bleed	Clean	Zero source code, DB schemas, API specs, or exhaustive UI state machines included.
Single unresolved contradiction to monitor	Flagged	18+ Beta Gate (A4) vs. College Student Audience: Restricting beta to 18+ protects DPDP compliance now, but excludes 17-year-old first-year college students in India. Track whether this affects campus beta groups (POQ-09).

End of CONNECT — Product Requirements Document (CONNECT-PRD-001, v0.1). Resolve POQ-02, POQ-03, POQ-04, and POQ-05 before authoring FRD.md.
