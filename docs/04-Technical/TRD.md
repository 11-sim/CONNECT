CONNECT — Technical Requirements Document (TRD)

Document ID: CONNECT-TRD-001
Version: 0.1
Status: Initial Draft — Pending Founder and Technical Review
Prepared: 2026-12-28
Product: CONNECT (India-first, international scalability considered from day one)
Upstream Sources of Truth: BRD.md (CONNECT-BRD-001, v1.0) · PRD.md (CONNECT-PRD-001, v0.1) · FRD.md (CONNECT-FRD-001, v0.1)
Filename: TRD.md

Document Metadata & Version History
Field	Value
Document ID	CONNECT-TRD-001
Version	0.1
Status	Initial Draft — Pending Founder and Technical Review
Date	2026-12-28
Document Owner	Founder, CONNECT (Solo developer with Python basics; ~2–3 hrs/day; ₹0–₹2,000/month beta budget envelope)
Intended Audience	Founder, Technical Mentors/Advisors, Future Engineers, Security/Privacy Reviewers
Documentation Suite	BRD.md (Why) → PRD.md (What) → FRD.md (How features behave) → TRD.md (Architecture & Engineering Requirements)
Version	Date	Author	Summary of Changes	Status
0.1	2026-12-28	Architecture Draft	Integrated Part 1 & Part 2 TRD with Python-vs-TS stack comparison, conceptual ER diagram (17 entities), SSRF-safe link pipeline, threat model, DPDP privacy architecture, phased AI plan, testing/DR/observability, 5 implementation phases, and OTD-01–OTD-11	Initial Draft
Table of Contents
1. Purpose and Scope
2. Technical Design Principles
3. System Architecture
4. Technology Stack Evaluation
5. Frontend Technical Requirements
6. Backend Technical Requirements
7. Database and Data Architecture
8. Authentication and Authorization Architecture
9. API Architecture
10. External Integrations
11. Product-Link Processing Architecture
12. Real-Time Collaboration Architecture
13. Technical Constraints and Dependencies
14. Security Architecture & Threat Model
15. Privacy and Data Protection Architecture
16. AI and Recommendation Architecture
17. Infrastructure and Deployment Architecture
18. Monitoring, Logging and Observability
19. Backup and Disaster Recovery
20. Testing Strategy
21. Scalability and Performance
22. Technical Risks and Mitigation
23. Technical Implementation Phases
24. Development Standards and Repository Practices
25. Technical Traceability Matrix
26. Open Technical Decisions (OTD-01–OTD-11)
27. Final Technical Architecture Summary
28. Final Quality Review
1. Purpose and Scope

This Technical Requirements Document defines the system architecture, technical requirements, data model, security posture, operational standards, and implementation phasing required to build CONNECT's MVP while keeping future growth practical.

Baseline Scope: Translates PRD.md (PR-001–PR-036) and FRD.md (FR-001–FR-028, BRL-001–BRL-028, F1–F6) into engineering requirements (TR-001–TR-026).
Pre-TRD Founder Context Inputs (2026-12-28 — guide recommendations, NOT locked final stack choices unless flagged):
Prior coding familiarity: Python basics (FastAPI compared directly against Node/TS & Next.js).
Preferred baseline topology to evaluate: Unified Next.js full-stack modular monolith + Supabase PostgreSQL.
Preferred auth direction: Email/password + optional Google Sign-In via managed auth.
User file/image uploads: Excluded from MVP (monogram placeholders + permitted safe previews only).
Real-time direction: Lightweight smart polling / refresh-on-focus.
Repository layout: Single GitHub repo (Windows-friendly, free-tier CI/CD).
Explicit Exclusions: Production code, exact SQL DDL migration files, API secrets, and unapproved vendor contracts.
2. Technical Design Principles
Principle	Status	Practical Meaning for CONNECT
Privacy & security by design	Mandatory	Server-side room isolation, least-privilege access, zero scraping/credential storage, DPDP-aligned deletion.
Modular & maintainable architecture	Mandatory	Clean separation of domain modules inside one deployable unit before ever splitting services.
Beginner-friendly without sacrificing quality	Mandatory	Favor readable conventions, managed auth/DB, and strong typing/validation over clever custom abstractions.
Cost-conscious infrastructure	Mandatory	Target free/minimal tiers aligned with the ₹0–₹2,000/month Private Beta budget (A1).
Mobile-friendly PWA UX	Mandatory	Fast on mid-range Indian Android devices and 4G networks; zero app-store install friction (A1).
Scalable without premature overengineering	Mandatory	No Kubernetes, microservices, message brokers, or Redis until real load demands them.
Reliable data consistency	Mandatory	Atomic transactions for votes, cart changes, split "Needs Review" flags (F3), and deletion anonymization (A5).
Clear Frontend / Backend / External boundary	Mandatory	Frontend renders & collects input; backend owns authorization, validation, rules & outbound link checks.
Avoid unnecessary vendor lock-in	Recommendation	Stick to standard PostgreSQL, standard HTTP/JSON, and thin service wrappers around auth/hosting/metadata providers.
3. System Architecture
3.1 High-Level Architecture Diagram
3.2 Component Responsibilities
Component	Responsibility	Phase
Client PWA	Responsive mobile-first UI, forms, offline banner, share-to-WhatsApp trigger, lightweight polling/refresh.	MVP
Backend Modular Monolith	Enforces all BRL-001–BRL-026 rules, server-side permissions, transactions, split calculations, and audit stamps.	MVP
PostgreSQL Database	Single source of truth for rooms, items, votes, comments, carts, splits, purchase notes, and consent records.	MVP
Managed Auth Service	Password hashing, sessions/tokens, email verification/recovery, optional Google Sign-In.	MVP
Safe Link-Preview Processor	Isolated URL validation, SSRF-blocked outbound fetch, short timeout, metadata extraction fallback to manual entry.	MVP (optional preview)
Monitoring & Consented Analytics	Crash/error tracking, latency metrics, anonymized beta KPI events (respecting user opt-out toggle).	MVP
Object Storage	User avatars or future share-card exports (disabled in MVP per A4 decision — zero upload attack surface).	Post-MVP
Notification Service	Opt-in email digests / web push (MVP uses in-app indicator + manual WhatsApp share per A6).	Post-MVP
Retailer / Affiliate APIs	Official product feeds/live prices/tracked links (Amazon Creators API, Admitad, Cuelinks, ONDC).	Post-MVP / Ph 3
AI / Recommendation Service	Opt-in recommendations, WRAPPED summaries, explainable compatibility (defer until data exists).	Phase 2 / 3
3.3 Modular Monolith vs. Microservices Comparison
Factor	Modular Monolith (Recommended)	Microservices
Solo developer velocity	High — one codebase, one debugger, one deploy	Very low — massive DevOps & networking tax
Data consistency (carts + splits)	Simple — single ACID database transaction	Hard — distributed transactions / eventual consistency
Hosting cost (beta)	₹0–₹2,000/month (fits free tiers)	High (multiple services, queues, observability stacks)
Debugging & refactoring	Straightforward local run	Complex tracing across containers
Future extraction path	Easy if clear module boundaries exist now	Premature before proving product-market fit

Recommendation (TR-001): Build a modular monolith with strict folder/module boundaries (rooms, products, cart, splits, privacy, etc.). Split a service out only when measured traffic, compliance isolation, or heavy AI/background jobs justify the operational cost.

4. Technology Stack Evaluation

Important: Because the founder has Python basics while also favoring a unified Next.js + Supabase topology to minimize moving parts, both paths are evaluated honestly below. Final stack selection remains an Open Technical Decision (OTD-01–OTD-04) pending founder confirmation.

4.1 Frontend Evaluation
Option	Learning Curve	Dev Speed	Cost	Maintainability	Scalability	Notes
Next.js (React + TypeScript) PWA (Recommended)	Medium (new syntax if coming from Python)	High	Free tier friendly	High	High	Huge ecosystem, built-in routing/PWA patterns, single-repo option with API routes
React (Vite SPA) + TypeScript	Medium	Medium–High	Free tier friendly	High	High	Simpler mental model for pure client app, but requires a separate backend server
Python Server-Rendered (HTMX + Jinja)	Low (fits Python)	Medium	Low	Medium	Medium	Great for forms, weaker for rich interactive mobile cart/split/PWA offline UX
4.2 Backend Evaluation (Including Python FastAPI Comparison)
Option	Fit for Python Basics	Dev Speed	Cost	Security / Ecosystem	Scalability	Verdict
Next.js Full-Stack Server/API Layer (TS) (Recommended topology)	Low–Med (learns TS)	Highest (1 language, 1 repo, 1 deploy)	₹0 starter	Strong validation ecosystem	High	Simplest operational stack for solo beta
Python FastAPI (Strong Python Alternative)	Excellent	High (familiar language)	₹0–low (separate host)	Strong typing (Pydantic), OpenAPI docs, best for future AI/data	High	Best choice if founder prefers staying in Python despite 2 deployments
Node.js + Express	Low–Med	High	₹0–low (separate host)	Mature, minimal guardrails (easy to miss patterns)	High	Flexible but more boilerplate than Next.js unified app
Node.js + NestJS	Low (heavy OOP)	Medium	₹0–low (separate host)	Very structured	Very High	Overkill for a solo beginner MVP
4.3 Database, Authentication & Hosting Evaluation
Layer	Recommended Initial Option (Pending Approval)	Key Alternatives	Why Recommended
Database	Managed PostgreSQL via Supabase (standard Postgres; portable!)	Neon Postgres, Railway Postgres, Render Postgres	ACID transactions for carts/splits, relational integrity, generous free tier, optional Row-Level Security (RLS)
Caching / Queue	None in MVP	Redis (Upstash)	Unnecessary at 100–500 beta users; add only when measured slow queries or async jobs require it
Auth	Supabase Auth (Email/Password + Google OAuth)	Clerk, Auth0, Firebase Auth	Managed hashing, recovery, sessions, and OAuth without writing fragile crypto; keeps data aligned with Postgres (watch vendor lock-in via thin auth wrapper)
Hosting	Vercel (free hobby tier) + Supabase (free tier) (check commercial/ToS limits before monetization!)	Cloudflare Pages, Render, Railway, Fly.io	Simplest Git-push CI/CD, automatic preview URLs, HTTPS included; stays inside ₹0–₹2,000/month

Honest Trade-Off Note on A1 (Python Basics) vs. A2 (Next.js Monolith):

Pick Unified Next.js + TypeScript + Supabase if you want the fewest deployments and single language across UI + API (and are comfortable learning basic TypeScript with AI coding assistance).
Pick React/Next.js Frontend + FastAPI (Python) Backend + Managed PostgreSQL if you strongly want to write backend business logic in Python and accept managing two deployments + CORS/JWT bridging (OTD-01, OTD-02).
5. Frontend Technical Requirements (TR-002–TR-005)
Application Structure (TR-002): Organize cleanly by feature domain (auth, rooms, wishlist, cart, splits, privacy) with a shared UI component library (buttons, cards, badges, dialogs, form inputs, empty states).
Routing & Navigation: Mobile-first bottom/compact navigation inside rooms (Wishlist · Shared Cart · Split · Members/Settings), deep-linkable URLs for rooms and invite codes (/join/[code]), preserving destination URLs through login/signup redirects (AC-01).
State Management: Keep server data synchronized cleanly (fetch/cache/invalidate per room after mutations); keep transient UI state (open modal, form draft, active filter) local. Do not adopt heavy global state stores prematurely.
Form Handling & Validation: Client-side inline validation mirrors server rules (URL format, non-empty names, integer qty 1–99, non-negative ₹ amounts) strictly for UX speed—never as the security gate.
API Communication: Single typed API helper handling auth headers, timeouts, structured error parsing, retry affordances, and offline detection.
Mandatory UI States: Every screen handles Loading (skeleton/spinner), Empty (actionable guidance), Error (specific message + retry), Offline (preserve drafts), and Read-Only (Archived room) states.
Responsive & Accessibility: Design for 360px–430px Android screens first, scaling cleanly to tablet/desktop; semantic HTML landmarks, keyboard navigation, readable contrast, ≥44px touch targets, and icon+text status labels (never color alone).
Session Handling: Gracefully handle expired sessions & guest session tokens (clearly distinguishing temporary guest display-name session vs. registered account session).
Frontend vs. Backend Separation: Frontend never owns permission authorization, split-status rules (F3), custom delta truth, invite validity checks, or external URL fetching.
6. Backend Technical Requirements (TR-006–TR-008)

Every domain capability lives in an isolated backend module enforcing BRL-001–BRL-026 consistently on the server:

Backend Module	Core Server Responsibilities
Auth & Profile	18+ gate verification, minimal profile CRUD, privacy isolation, recovery handoff, deletion orchestration (A5).
Rooms & Membership	Private-by-default creation, owner assignment, 20-member beta cap (F6), leave/remove/archive/delete guards (BRL-024).
Invitations	Cryptographically random tokens/short codes, revocation/regeneration, generic pre-join response (F1).
Product Submissions & Links	URL validation, SSRF-safe best-effort metadata fetch, normalized duplicate check, manual entry/override, indicative timestamps.
Wishlist, Comments & Votes	Item attribution, anchored comments, alternative links, atomic single-vote upsert (BRL-011), guest vote guard (F1).
Shared Cart	Uniqueness (BRL-013), qty 1–99 (BRL-014), server-calculated ₹ totals, atomic trigger flipping assigned split → Needs Review (F3).
Payment Responsibility & Settlements	All 3 modes (BRL-016–BRL-021), Guest-payer ban, server-side delta calculation (F4), attribution stamps, dispute notes.
Purchase Handoff	Safe outbound redirect logging (RedirectedToRetailer — never auto-Purchased), self-reported bought/cancel/return updates (BRL-023).
Notifications (In-App)	Unread activity counters per room/item + privacy-safe plain-text summary formatter for manual WhatsApp share (A6).
Privacy, Consent & Audit	Consent toggle log, data export packaging, deletion/anonymization transaction ("Deleted Member"), security audit events.
7. Database and Data Architecture (TR-009–TR-011)

Proposed Conceptual Model — Pending Founder & Technical Review. Exact column types, naming conventions, and SQL migrations will be finalized at Phase 1 kickoff.

7.1 Entity Relationship Diagram (Conceptual)
7.2 Main Entities Inventory (17 Core Entities)
Entity	Purpose & Key Relationships	Data Owner	Phase
Users	Auth identity reference, account status (active/deleted), 18+ confirmation timestamp	Individual User	MVP
Profiles	Display name, optional initials/avatar key (Post-MVP), anonymized flag	Individual User	MVP
Rooms	Name, description, tags, status (Active/Archived/Deleted), owner_user_id, last-updated	Room Owner	MVP
Room Memberships	Links Room ↔ User (or Guest session record), role (Owner/Member/Guest), joined/left/removed state	Room / User	MVP
Invitations	Random token, short code, status (Active/Revoked), created_by, revoked_at	Room Owner	MVP
Products	Canonical retailer domain, normalized URL, title, store label (reusable metadata reference — no bulk scraping)	System / Shared	MVP
Product Submissions	Room-scoped item: product ref, suggester, indicative price (₹), variant note, availability note, status, alternative_of ref	Room (attributed to Suggester)	MVP
Comments	Product-scoped discussion text, author ref (or "Deleted Member"), timestamps, removed flag	Author / Owner moderation	MVP
Approval Decisions	Single active vote per (submission_id, membership_id): Approve/Reject/Maybe, updated_at	Voter	MVP
Shared Carts	1-per-room cart container, currency code (INR default for global readiness), last_edited_by, version stamp	Room	MVP
Cart Items	Line item linked to submission, integer qty (1–99), snapshot/indicative unit price, status, optional assigned member	Room	MVP
Payment Responsibilities	Selected mode (OnePerson/ItemBased/Custom), overall status (Unassigned/Assigned/DraftMismatch/NeedsReview/Finalized), version, last_edited_by	Room	MVP
Contributions & Settlements	Per-member ₹ share amount, settlement status (Pending/ReportedPaidExternally/ConfirmedSettled/Disputed/AdjustmentNeeded), self-reported note	Room / Assigned Member	MVP
Purchase Records	Outbound redirect timestamp, user-reported Purchased/Cancelled/Returned status, buyer ref, optional personal note (zero fake invoices)	Room / Buyer	MVP
Notifications	Recipient user, room/item ref, event type, read/unread state, created_at (in-app only in MVP)	Recipient	MVP
User Preferences	Locale/currency defaults (en-IN/INR), future shopping prefs (categories, brands, price bands), notification prefs	Individual User	Post-MVP (minimal in MVP)
Consent Records	Append-only record of Privacy Notice version, analytics opt-in/out, future AI/external-history opt-in timestamps	Individual User / Audit	MVP
7.3 Integrity, Transactions, Concurrency & Indexing Requirements
Referential Integrity: Foreign keys linking rooms, memberships, items, votes, carts, and splits—preventing orphaned records.
Unique Constraints: Unique invite codes/tokens; unique (room_id, user_id) active membership; unique (submission_id, membership_id) vote; unique (cart_id, submission_id) cart line item.
Transaction Handling (TR-010): Wrap multi-step writes in ACID transactions:
Room creation + Owner membership + initial invite generation.
Cart edit + updating Needs Review split flag (F3).
Account deletion + scrubbing PII + anonymizing display references to "Deleted Member" (A5).
Concurrent Updates (TR-011): Use optimistic concurrency (e.g., updated_at or integer version check) on Shared Cart items and Payment Responsibilities so Member B cannot silently overwrite Member A's edit (EX-07).
Auditability: Store created_at, updated_at, and last_edited_by on rooms, items, carts, and payment splits (F2 attribution); append-only Consent Records.
Money Representation: Store monetary amounts as exact integer minor units (e.g., paise) or exact fixed decimal—never floating-point numbers—to avoid rounding drift (₹0.01 errors).
Indexing Considerations: Index foreign keys (room_id, submission_id, cart_id, user_id), normalized URL per room (duplicate check), active invite code/token lookup, and unread notifications per recipient.
International Readiness: Store ISO currency code (INR) and timezone-aware UTC timestamps from day one (BRD BR-020).
8. Authentication and Authorization Architecture (TR-012–TR-013)
Registration & Login: Managed auth handles salted modern password hashing (Argon2/bcrypt per provider), email verification, generic error messages (preventing account enumeration), and optional Google Sign-In OAuth.
18+ Gate Enforcement (BRL-001): Server requires explicit age_confirmed_18_plus = true flag before creating the application profile record—never trust client-only checkbox.
Session Management: Secure, HttpOnly, SameSite cookies (or short-lived tokens managed strictly by SDK), automatic rotation/expiry, and secure logout invalidating active session state.
Account Recovery: Provider-managed time-limited password reset tokens via email; always return neutral confirmation messages.
Guest Session Architecture (A2, F1): Issue an opaque, signed, room-scoped guest session token bound to one valid room_id + display name. It grants strictly read + vote permissions for that room only—never cross-room access, commenting, adding items, or split editing.
Server-Side Authorization (TR-013): Every API/server handler must:
Authenticate caller (Registered User OR scoped Guest session).
Look up caller's active membership in the target room_id (confirming not Removed/Left).
Verify role/permission matches the exact matrix in FRD.md Sec. 3.2 (plus optional PostgreSQL Row-Level Security as defense-in-depth!).
Verify room state (reject writes on Archived/Deleted rooms).
Access Revocation: Revoking an invite token invalidates future joins instantly; removing a member flips membership to Removed, immediately blocking the next server request.
Account Deletion: Verify fresh authentication (or re-confirm intent) → run deletion transaction (A5) → revoke all auth sessions → delete auth identity via provider admin call.
9. API Architecture (TR-014)
9.1 Core Design Principles
Resource-Oriented HTTP/JSON with predictable nouns, standard HTTP status codes (200, 201, 400, 401, 403, 404, 409, 422, 429, 500), and API version prefix (/api/v1/...) for safe future evolution.
Strict Input Validation: Validate every request body/param on the server against strict schemas (reject unexpected privileged fields like role: "Owner").
Consistent Error Envelope: Return structured JSON errors (code, message [safe human text], fieldErrors, requestId)—never leak stack traces or SQL internals.
Idempotency & Pagination: Protect duplicate-prone actions (add item, create room, comment) against double-taps; paginate comments/wishlists/notifications as rooms grow (e.g., cursor/limit).
9.2 Representative Endpoint Map (Illustrative Design — Not Final Contract)
Domain	Representative Operations	Auth / Guard
Auth	POST /auth/signup, /auth/login, /auth/logout, /auth/recover	Public / Rate-limited (18+ check on signup)
Users / Profile	GET/PATCH /me, DELETE /me (account deletion + anonymize)	Registered User only
Privacy / Consent	GET /me/privacy-summary, PATCH /me/consents, GET /me/export	Registered User only
Rooms	POST /rooms, GET /rooms, GET/PATCH/DELETE /rooms/:roomId, POST /rooms/:roomId/archive	Member (read) / Owner (manage)
Invites & Members	POST /rooms/:roomId/invites, POST /rooms/:roomId/invites/revoke, GET /invites/:code/preview, POST /invites/:code/join, DELETE /rooms/:roomId/members/:id	Generic preview public (F1); join checks cap (F6)
Products / Submissions	POST /products/preview-link, POST /rooms/:roomId/items, GET/PATCH/DELETE /rooms/:roomId/items/:itemId	Signed-in Member (write); SSRF guard on preview
Comments & Votes	POST /items/:itemId/comments, PUT /items/:itemId/vote (upsert), DELETE /items/:itemId/vote	Vote: Member + Guest (F1); Comment: Member only
Shared Cart	GET /rooms/:roomId/cart, POST/PATCH/DELETE /rooms/:roomId/cart/items/:cartItemId	Signed-in Member (F2); returns version + triggers F3
Payment Splits	GET/PUT /rooms/:roomId/split, PATCH /rooms/:roomId/split/shares/:shareId	Signed-in Member (F2); server computes delta (F4)
Purchase Handoff	POST /cart/items/:id/redirect, PATCH /cart/items/:id/purchase-status	Log redirect only; manual status self-report
Notifications	GET /notifications, POST /rooms/:roomId/mark-read, GET /rooms/:roomId/share-summary	Member only; in-app + plain-text WA summary
10. External Integrations (TR-015)
Integration	Purpose	Required Permissions	Data Exchanged	Security / Legal Notes	Fallback if Unavailable	Scope
Retailer Product URLs	Outbound purchase handoff	None (public HTTP links)	Official URL string	Validate http/https only; never inject scripts	User checks/edits link manually	MVP
Link Metadata Extraction	Best-effort title/store/preview on URL paste	Publicly accessible page meta (verify legal posture POQ-05)	URL out → sanitized text meta in	SSRF blocklist, timeout, size cap; no scraping/re-hosting	Instant Manual Entry fallback	MVP (Should)
Official Retailer APIs	Live prices/stock/orders (Amazon Creators API / ONDC)	Approved accounts, OAuth 2.0 keys, entity/sales thresholds	Product IDs ↔ official catalog/offers	Store API keys server-side only; obey live-price TOS	Manual entry & indicative labels	Post-MVP / Ph 3
Affiliate Networks (Admitad, Cuelinks, Amazon Associates)	Tracked outbound links & commission reports	Approved publisher account, entity/PAN/bank	Product URL ↔ affiliate URL + click/order report	Mandatory CCPA/ASCI disclosure (BRL-027); no link cloaking violations	Unmonetized direct outbound links	Post-MVP
Payment Providers / UPI Rails	Future split-payment collection / deep-links	RBI-compliant PA partner, legal entity, KYC (for pooling)	Order/split ref ↔ payment/refund webhook	NOT in MVP — high regulatory risk (BRD Sec. 20)	Ledger-only + external UPI	Phase 3 (Legal gate)
Notification Providers	Opt-in email digests / Web Push	Provider API key, domain DNS (SPF/DKIM)	Email/push token + concise summary	Exclude private room chat/prices from push payloads	In-app unread badge + manual WA share (A6)	Post-MVP
AI / LLM APIs	Recommendations, WRAPPED text polish	Paid API key, strict DPA/no-training terms	Minimal consented taste signals (no PII/raw chats!)	Hard spend caps; prompt-injection defense; disclosure labels	Rule-based summaries or core non-AI rooms	Phase 2 / 3
Analytics & Error Monitoring	Crash tracking & beta funnel KPIs	Project key, consent gate for product analytics	Error traces, anonymized event IDs	Scrub tokens/emails/URLs with PII before sending	Basic server logs	MVP

Explicit Prohibition: CONNECT will never implement headless-browser scraping, automated checkout bots, or collection of users' retailer passwords/session cookies.

11. Product-Link Processing Architecture (TR-016)

Safely handling arbitrary user-pasted URLs is one of the highest-risk technical surfaces in CONNECT. The pipeline operates strictly server-side with fail-safe manual fallback:

Syntax & Scheme Validation: Parse URL strictly; permit only http:// and https:// (block javascript:, file:, data:, ftp:, embedded credentials user:pass@host). Enforce max length (e.g., 2,048 chars).
SSRF & Network Safety Defenses (Critical Mandatory Control):
Resolve DNS and block all private, loopback, link-local, multicast, and cloud-metadata IP ranges (e.g., 127.0.0.0/8, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.169.254, IPv6 ::1/fc00::/7/fe80::/10).
Re-validate destination IP on every HTTP redirect (cap max redirects to e.g. 3–5); reject downgrade/unsafe redirect schemes.
Enforce strict timeout (e.g., 3–4 seconds), response byte cap (e.g., ≤1–2 MB HTML head only), and text/html content-type check (abort on PDFs, binaries, videos).
Rate-limit preview calls per user/IP to prevent abuse as an open proxy.
Retailer Domain Detection & Normalization: Match known domains (amazon.in, myntra.com, flipkart.com, nykaa.com, ajio.com, etc.) to populate store name. Strip noisy tracking parameters (utm_*, known share params) solely for duplicate comparison—preserve clean canonical product link for outbound handoff.
Sanitized Extraction & Fallback: Parse basic Open Graph/meta tags (og:title, optional permitted preview) as plain text only (strip HTML/scripts to block XSS!). Never fetch/save copyrighted product images permanently on CONNECT servers without authorization (BRD Sec. 19; POQ-05). Missing/blocked/malformed tags immediately hand off to the pre-filled Manual Entry Form.
Freshness Tracking: Record price_updated_at and display "Indicative — verify on retailer site" (BRL-010).
12. Real-Time Collaboration Architecture (TR-017)
Approach	Complexity	Cost / Infra	Reliability on Indian 4G	Battery / Free-Tier Impact	Fit for CONNECT MVP
Smart Polling / Refresh-on-Focus (Recommended)	Lowest	Free (standard HTTP)	Highest (stateless, easy retry)	Very light (pause when tab hidden)	BEST MVP FIT (A5)
Server-Sent Events (SSE)	Medium	Low–Med (held connections)	Good (reconnect quirks on mobile proxies)	Serverless timeout limits	Viable Post-MVP if live voting feels laggy
WebSockets / Managed Realtime	High (custom) / Med (Supabase)	Free cap then scales by concurrent conns	Good with backoff	Extra auth/RLS complexity + reconnect state	Post-MVP only if beta users demand instant live chat

Which Events Need Near-Live Updates? Room votes, new items, comments, cart edits, and split changes are asynchronous decisions (seconds to minutes, not millisecond gaming). Smart polling (e.g., refresh on tab focus, after own action, + gentle interval like 15–30s only while room tab is active and visible) delivers a responsive feel with zero WebSocket infrastructure risk.

13. Technical Constraints and Dependencies
Constraint / Dependency	Classification	Scope	Vendor Lock-In / Risk Mitigation
Solo beginner dev (Python basics, 2–3 hrs/day)	Internal Constraint	MVP	Modular monolith + managed auth/DB + AI-assisted reviews; zero microservices
Budget ₹0–₹2,000/month	Internal Constraint	MVP	Free tiers only; hard billing alerts; no file uploads (A4), no paid AI APIs
Retailer anti-bot / metadata blocking & TOS	External Dependency	MVP–Ph 3	Always-ready manual entry; zero scraping
Managed Auth / Hosting Free-Tier Policies	External Dependency	MVP	Verify hobby vs. commercial terms before monetization; abstract auth/DB wrappers
Third-party outages (host/DB/DNS)	External Dependency	All	Graceful offline/retry UI + documented backup/restore
Affiliate & Retailer API approvals	External Dependency	Post-MVP	Standard links work independently
DPDP Rules 2025 & Legal Review	Regulatory Dependency	Pre-Public	18+ beta gate (A4), privacy controls built day one, legal audit before scale
14. Security Architecture & Threat Model (TR-018–TR-020)

Core Reality: HTTPS and using an auth provider do not make an application secure by themselves. CONNECT must enforce authorization, input safety, room isolation, and abuse controls across every endpoint.

14.1 Essential Security Controls
Area	Mandatory Technical Requirement
Auth & Session Security	Managed modern password hashing; HttpOnly + Secure + SameSite session cookies; short-lived access tokens with safe refresh; logout clears server session; re-auth/confirmation before account deletion.
Authorization & Room Isolation	Deny-by-default RBAC checked on every server request (TR-013). Add PostgreSQL Row-Level Security (RLS) where using Supabase as defense-in-depth—ensuring Room A's queries can never leak Room B's rows.
API & Input Safety	Strict server-side schema validation (allowlisted fields only); parameterized queries / ORM (blocks SQL injection); context-safe output escaping & no unsafe HTML rendering (blocks XSS); SameSite cookies / anti-CSRF origin checks (blocks CSRF).
SSRF Protection	Mandatory IP blocklist, redirect re-validation, short timeout & byte cap on link previews (TR-016).
Rate Limiting & Abuse Prevention	Apply sensible per-IP and per-user rate limits on auth, invite-code guessing (prevent brute force!), link preview fetches, comments, and item creation.
File & Image Uploads	Disabled in MVP (A4 founder decision — eliminates malware, EXIF-PII leaks & storage abuse). Post-MVP requirement if enabled: strict MIME/magic-byte check, size cap, strip EXIF metadata, randomized storage names, private signed URLs/CDN, never execute uploaded content.
Secrets & Dependency Security	.env gitignored; secrets stored solely in host secret manager; rotate any leaked key immediately; run automated dependency vulnerability scans (npm audit / pip-audit + lockfiles + Dependabot).
Safe Logging	Never log passwords, session tokens, auth cookies, invite secrets, full emails, or raw private comments.
14.2 Threat Model
Asset to Protect	Threat / Attacker	Attack Surface	Likely Vulnerability	Concrete Mitigation
Private room contents & chats	Curious outsider / attacker	Room URLs, invite codes, API params	Broken Object Level Auth (IDOR) / guessable room IDs	Non-guessable IDs/codes + server-side membership check + RLS
Invite access	Ex-member / leaked WhatsApp group	/invites/:code endpoints	Brute-forcing short codes or reusing revoked link	High-entropy codes, rate limiting, instant revocation (BRL-004)
Backend server / internal network	Malicious user pasting crafted URL	/products/preview-link	SSRF targeting internal IPs / cloud metadata	Block private IPs, re-check redirects, timeout + byte cap (TR-016)
User accounts & sessions	Credential stuffer / XSS	Login form, comments, product titles	Brute force, weak password, stored XSS in comment/title	Managed auth + rate limit + plain-text escaping + CSP headers
Shared Cart / Split integrity	Guest or malicious member	Cart/split endpoints	Guest privilege escalation / floating-point ₹ bugs	Reject Guests server-side (BRL-016), integer paise math, optimistic locking
Privacy & trust reputation	Misconfigured logs / accidental public preview	Error tracker, share links, pre-join page	PII leakage in logs or pre-join room title exposure	Log scrubbing, generic pre-join screen (F1), zero unconsented trackers
15. Privacy and Data Protection Architecture (TR-021)
Data Minimization: Collect only what MVP needs (email/auth ID, display name, 18+ confirmation, room items/votes/splits). No phone number, contacts access, home address, bank details, or UPI PINs.
Explicit Consent Management: Store versioned Consent Records (Privacy Notice version, analytics opt-in/out toggle, future AI/external-data opt-in). Optional tracking stays disabled when opted out.
User Data Access & Export: Self-service endpoint/view summarizing stored profile, joined rooms, user-added items, comments, and consent log (simple structured JSON/human-readable download).
Deletion Propagation Across Layers:
Primary DB: Transaction deletes personal profile/credentials & preferences, anonymizes past room items/comments/votes as "Deleted Member" (A5), clears active sessions & notifications.
Auth Provider: Deletes user identity record from managed auth service.
Analytics / Error Monitoring: Stop associating new events; pseudonymized identifiers carry no raw email/name.
Backups: Document clearly that encrypted historical backups expire on their rolling retention cycle (e.g., 7–30 days) and are never restored over deleted users without re-applying deletion logs.
Room Privacy & Access Revocation: Zero public search indexing (robots / noindex meta headers on app pages), private rooms excluded from any cross-room query, immediate access cut on member removal.
External Data Authorization (Future): Separate dedicated consent record & revocation switch before accessing any future external purchase history.
Audit Trails: Track sensitive mutations (invite_revoked, member_removed, room_deleted, account_deleted, consent_changed) without recording private message bodies.
Legal Review Flags (Non-Legal-Advice): Engage qualified Indian counsel on DPDP Act 2023 / DPDP Rules 2025 (18-month fiduciary duties ~May 2027, 72-hr breach reporting readiness, exact retention periods, "Deleted Member" anonymization validity, and minor-consent obligations if lowering the 18+ gate) plus GDPR/CCPA prior to any international expansion.
16. AI and Recommendation Architecture (Phased — Deferred from MVP, TR-022)
16.1 Approach Comparison
Approach	Data Required	Cost	Explainability	Best Use Case for CONNECT	Phase
Rule-Based / Statistical (Recommended First)	Low–Medium	~₹0	100% transparent	Taste summary counts, category overlap, deterministic Duo Compatibility %	Phase 2
Classical ML / Embeddings	High (thousands of items/users)	Moderate	Medium	Product similarity, clustering, better alternatives	Phase 3 (if scaled)
LLM API (Generative)	Low–Medium (context-stuffed)	Ongoing per-call ₹	Good (with strict prompts)	Natural-language WRAPPED blurbs, conversational group trade-off summaries	Phase 2 late / Ph 3
16.2 Phased Pipeline & Guardrails
Inputs (Consented Only): Liked/approved items, rejected items, categories, brands, indicative price bands, room tags. Never private chat dumps or unconsented external order history.
Minimum Data Gate: Suppress compatibility percentages or personality labels below a defined interaction threshold ("Still learning your taste").
Model/API Selection Criteria (Future): Latency, per-token INR cost, strict zero-data-retention/no-training contractual terms, regional privacy compliance, easy provider swap.
Evaluation & Quality: Measure user thumbs-up/down, click-through on alternatives, hide/dismiss rate, and hallucination/nonsense spot checks.
Bias & Harm Risks: Avoid reinforcing narrow stereotypes, pushing unaffordable price tiers to students, or biasing recommendations toward higher-commission affiliates without disclosure.
Cost Controls & Fallback: Hard monthly API spend cap + per-user rate limit + cached summaries. If AI service is down or over cap, CONNECT falls back gracefully to deterministic room views and rule-based highlights.
17. Infrastructure and Deployment Architecture (TR-023)
Environment	Purpose	Typical Setup (Free/Low-Cost Target)
Development (Local)	Daily coding & unit testing on Windows	Local app server + local/dev DB branch or separate free dev Postgres project; .env.local
Testing / Staging	Pre-beta verification & PR preview checks	Automatic preview deploy URL per Pull Request + isolated staging DB (zero prod PII!)
Production (Private Beta)	Live 18+ Tier-1 campus beta users	Production host (managed HTTPS domain) + separate Production Postgres project + backups enabled
17.1 Hosting Comparison (Solo Budget ₹0–₹2,000/month)
Option	Cost (Beta Est.)	Simplicity	Reliability / HTTPS	Scalability	Notes
Vercel + Supabase (Recommended for Unified Next.js)	₹0 (free tiers; ~$25–$45/mo once upgraded)	Highest	High (auto TLS/CDN)	High	Fastest solo workflow; monitor free-tier pause limits & commercial-use ToS
Cloudflare Pages + Managed Postgres	₹0–low	High	Very High	Very High	Great bandwidth limits; slightly steeper runtime nuances for some Node libs
Render / Railway (for Python FastAPI option)	₹0–₹1,200/mo est.	High	Good	High	Ideal companion host if choosing FastAPI backend (OTD-02)
CI/CD Pipeline (GitHub Actions — Free Tier): On every PR → run lint/typecheck + unit tests + dependency scan. On merge to main → auto-deploy to Staging/Production once checks pass.
Rollback Process: Keep every deployment immutable; roll back instantaneously via host dashboard to previous healthy build. Database schema changes must be backward-compatible (expand-then-contract) so app rollback never breaks live tables.
18. Monitoring, Logging and Observability (TR-024)
Core Tools (Free Tiers): Managed error tracker (e.g., Sentry free tier) + host built-in HTTP/function logs + simple external uptime monitor pinging a lightweight health endpoint.
What TO Log: Timestamp, requestId, endpoint/action name, HTTP status, latency bucket, anonymized error code, internal user_id UUID (only when needed for debug), security events (failed logins, rate-limit hits, revoked-invite attempts, unauthorized room access, SSRF blocks).
What MUST NEVER Be Logged: Passwords, password hashes, session cookies/tokens, OAuth secrets, raw invite codes/tokens, email addresses/PII in plain text, private comment text, or full URL query strings containing personal tracking params.
Early-Stage Operational Metrics: Error rate (5xx), API p95 response time, link-preview success vs. timeout rate, DB connection/storage usage %, auth signup/login failure spike, and uptime %.
19. Backup and Disaster Recovery (TR-025)

Recommendation Notice: Targets below are proposed MVP recommendations requiring founder approval—not contractual SLAs. Free hosting tiers may restrict automated daily backups (verify exact plan before onboarding real beta users!).

Metric / Item	Proposed Beta Recommendation	Notes
Backup Strategy	Daily automated encrypted logical database backups + manual pre-migration snapshot	Store encrypted copy outside primary compute where practical
RPO (Max Acceptable Data Loss)	~24 hours (Recommendation for unpaid Beta)	Upgrade to point-in-time recovery (PITR) before monetization/scale
RTO (Max Acceptable Downtime)	~4–12 hours (Recommendation for solo founder)	Single developer troubleshooting window
Restoration Testing	Run 1 dry-run restore into a blank staging DB before Beta launch and quarterly thereafter	Untested backups are unreliable backups
Third-Party Outage Handling	Retailer blocked → manual fallback; Auth down → friendly retry notice; Monitoring down → app stays online cleanly	Never let non-critical service failure crash core room viewing
20. Testing Strategy (TR-026)

(No mandatory testing framework is locked here—popular options like Vitest/Jest/Pytest/Playwright may be selected at Phase 1 kickoff.)

Layer	Focus Areas	MVP Priority
Unit Testing	BRL-001–BRL-026 business rules, integer-paise ₹ totals, custom split delta (F4), "Needs Review" flag (F3), URL/SSRF blocklist validation, duplicate normalization, permission helpers.	High
Integration Testing	Auth + 18+ gate, room create/join/20-member cap (F6), invite revocation (BRL-004), Guest-vs-Member server enforcement (F1), cart/split ACID transactions, account deletion anonymization (A5), preview timeout fallback.	High
End-to-End (E2E) Testing	Full core flows (TC-001–TC-028): Signup → Room → Invite → Guest Vote → Add Item (preview fail → manual) → Cart → 3 Split Modes → Retailer Redirect → Mark Purchased/Returned → Delete Account.	Medium–High
Security Testing	IDOR attempts across rooms, privilege escalation by Guests, XSS strings inside comments/titles, SQLi payloads, SSRF attempts (127.0.0.1, 169.254.169.254, redirects), rate limits on invite codes & auth.	High (Pre-Beta Gate)
Performance & Mobile Testing	Basic sanity load (e.g., 10–20 concurrent members in 1 room), query latency on wishlist/cart, manual real-device checks on budget Android Chrome + iOS Safari under throttled 4G.	Medium
21. Scalability and Performance
Area	Necessary Now (Private Beta: 100–500 Users)	Wait Until Usage Justifies (Phase 2/3)
Concurrent Users / Rooms	Stateless modular monolith + DB connection pooling basics	Horizontal autoscaling / read replicas
Database Growth & Indexing	Foreign keys, unique constraints, invite/URL indexes, simple pagination	Partitioning, archival cold storage
Product Metadata Processing	Synchronous short-timeout SSRF-safe preview + instant manual fallback	Background worker queue + official API feed sync
Image Storage & Delivery	Zero uploads (A4); clean SVG/CSS placeholders	Object storage + CDN + image resizing pipeline
Notifications	In-app unread counter + manual WA share (A6)	Async queue for email/push fanout
Caching	Lightweight client refresh/caching (TR-017)	Redis cache for hot catalog feeds / rate limiting
Capacity Planning	Monthly check of DB size, request counts & free-tier headroom	Formal load testing & multi-region deployment

Do not optimize for 1 million users today at the cost of shipping a clean, reliable Private Beta.

22. Technical Risks and Mitigation

(Likelihood & Impact are analytical estimates where historical CONNECT telemetry does not yet exist.)

Risk	Likelihood	Impact	Mitigation	Remaining Uncertainty
Retailer integration / API restrictions	High	Medium	Manual entry + direct outbound links; official APIs only post-approval	Future access policies may tighten further
Product metadata reliability	High	Low–Med	Fast manual fallback, editable fields, clean placeholders	Anti-bot changes break previews without notice
Payment-provider / regulatory dependency	Medium	High	Strict non-custodial ledger MVP; legal gate before Phase 3	Future RBI PA rules/costs could shift
Security vulnerabilities (IDOR/SSRF/XSS)	Medium	Very High	Server-side AuthZ + RLS + SSRF IP blocklist + pre-beta security test pass	Solo dev blind spots—seek mentor/peer review
Privacy / DPDP failures	Low–Med	Very High	Data minimization, 18+ gate, "Deleted Member" flow, log scrubbing	Exact statutory interpretation needs Indian counsel
AI cost & reliability (Phase 2+)	Med–High	Medium	Deferred from MVP; rule-based first; hard spend caps	Token pricing & user perception
Third-party outages (host/DB)	Low–Med	Medium	Offline/retry UI, backups, thin provider wrappers	Free-tier SLAs have no uptime guarantee
Data consistency / concurrent edits	Medium	Medium	ACID transactions, integer paise math, optimistic version checks	Complex multi-user split edge cases
Infrastructure cost growth	Low (Beta)	Medium	No file uploads (A4), no Redis/WebSockets/AI in MVP, billing alerts	Free-tier limit shifts (e.g., Supabase/Vercel)
Limited dev experience (solo Python basics)	High	High	Clear modular monolith, managed services, small PRs, peer review	TS learning curve vs. FastAPI dual-deploy trade-off
Vendor lock-in	Medium	Low–Med	Standard PostgreSQL, REST/JSON, thin auth/storage abstractions	Managed auth migration takes effort if leaving
23. Technical Implementation Phases

(No invented calendar dates or extra budget commitments beyond founder's confirmed A1 envelope of 4–6 months / ₹0–₹2k/mo target.)

Phase	Core Deliverables	Prerequisites	Completion Criteria
Phase 1 — Foundation	GitHub repo setup, dev/staging environments, chosen stack skeleton, CI lint/test check, Postgres schema v1, managed Auth + 18+ gate + basic profile	Finalize OTD-01–OTD-04 (stack choice!)	User can register (18+ blocked if <18), log in, view empty Home, delete account cleanly in staging
Phase 2 — Core Collaboration	Private rooms, revocable invite links/codes, 20-member cap (F6), generic pre-join screen (F1), Guest view/vote, URL submit + SSRF-safe preview (if POQ-05 cleared) + manual fallback, Wishlist, comments, alternatives, simple votes	Phase 1 complete + POQ-05 preview decision	Two users + one Guest complete full create → invite → add → discuss → vote loop end-to-end
Phase 3 — Shopping Coordination	Unified Shared Cart (retailer grouping, integer paise math, indicative disclaimers), 3-mode payment split ledger, "Needs Review" (F3), non-blocking delta (F4), retailer outbound handoff + manual purchase/cancel/return, in-app unread + WA summary (A6)	Phase 2 complete	All AC-13–AC-20 pass unit + integration checks
Phase 4 — Reliability & Launch	Security review (IDOR, SSRF, XSS, rate limits), mobile-device QA (TC-001–TC-028), error monitoring, backup dry-run restore, Privacy Policy/Terms published, deploy Production Private Beta	Phases 1–3 complete + basic legal notice review	Zero critical security bugs; live beta accessible on Android/iOS browsers
Phase 5 — Future Capabilities	Official affiliate/retailer APIs (Amazon Creators / networks / ONDC), push/email notifications, rule-based CONNECT WRAPPED & explainable compatibility, opt-in AI recommendations, compliant payments (only if separately justified & licensed)	Validated Phase 4 retention (Gate 1) + entity/legal readiness	Separate Phase 2/3 TRD addendum approved
24. Development Standards and Repository Practices
Single GitHub Repository (A6 confirmed): Windows-friendly setup (avoid Unix-only shell scripts in core commands; document PowerShell setup in README.md).
Recommended High-Level Structure (create folders only when needed!):
docs/ — BRD.md, PRD.md, FRD.md, TRD.md (moved here once repo initialized)
src/modules/ — domain modules (auth, rooms, invites, products, cart, splits, notifications, privacy)
src/components/ — shared mobile-first UI primitives
src/app/ (or frontend/ + backend/ only if picking Python FastAPI option)
tests/ — unit, integration, and E2E test suites
Branching & PRs: main (always deployable) + short-lived feature branches (feat/rooms, fix/split-delta). Use Pull Requests even solo to trigger CI checks and self-review diffs cleanly.
Commits: Clear Conventional Commit style (feat:, fix:, docs:, security:, test:).
Env & Secrets: Commit .env.example (placeholder keys only); .gitignore all .env* secret files; never paste secrets into commits, issues, or chat logs.
Code Quality & Dependencies: Consistent formatter/linter, clear TypeScript/Python naming conventions, minimal dependencies (check maintenance + license before adding packages), monthly vulnerability check, GitHub Issues to track bugs & Should/Could backlog.
25. Technical Traceability Matrix

(Connects existing verified IDs from PRD.md and FRD.md to TR- requirements — zero fabricated IDs.)

PRD Ref (PR-)	FRD Ref (FR-)	TRD Ref (TR-)	System Component(s)	Testing Focus
PR-001, PR-002	FR-001, FR-002	TR-012	Auth Service, Auth/Profile Module, Client PWA	Unit (18+ gate) + E2E (TC-001–002)
PR-004–PR-006, PR-008	FR-005–FR-008	TR-009, TR-013, TR-014	Rooms/Membership/Invites Modules, Postgres + RLS	Integration (IDOR, cap F6, revoke)
PR-007	FR-006	TR-012, TR-013	Scoped Guest Session, AuthZ Guard	Security + Integration (TC-007–008)
PR-010–PR-014	FR-009–FR-012	TR-015, TR-016	Link-Preview Processor, Product Module	Security (SSRF) + Recovery (TC-011–014)
PR-016–PR-018, PR-020	FR-013–FR-017	TR-002, TR-006, TR-017	Wishlist/Comments/Votes Module, Polling	Unit + Concurrency (TC-015–016, TC-026)
PR-021	FR-018–FR-020	TR-009, TR-010, TR-011	Shared Cart Module, Postgres Transactions	Unit (paise math) + Optimistic lock (TC-017–018)
PR-022, PR-023	FR-021–FR-023	TR-010, TR-011, TR-013	Payment Splits Module (BRL-016–021)	Unit (F3/F4 math) + AuthZ (TC-019–023)
PR-025, PR-026	FR-024	TR-014, TR-015	Purchase Handoff Module	E2E (TC-024–025)
PR-028	FR-025	TR-017, TR-024	In-App Notifications + WA Summary	Integration + Manual UI check
PR-030, PR-031	FR-004, FR-026	TR-010, TR-021	Privacy/Consent Module, Auth Deletion	Integration ("Deleted Member" TC-028)
PR-015, PR-029	BRL-027 (Post-MVP)	TR-015, TR-023	External APIs / Notification Provider	Post-MVP phase
PR-033–PR-036, PR-032, PR-035	FR-027, FR-028	TR-022	Future AI / WRAPPED / Share Engine	Phase 2 / 3
PR-024, PR-027	(Sec. 22 Future)	TR-015	Future Regulated Payment / ONDC	Phase 3 (Legal Gate)

(Note: PR-003, PR-009, PR-019 are covered indirectly via UI components TR-002 and Post-MVP config rules; PR-028 / BR-010 traceability note from FRD.md Sec. 23 remains unchanged.)

26. Open Technical Decisions (OTD-01–OTD-11)

(Every decision below requires Founder / Technical Approval before Phase 1 coding begins — recommendations are not pre-approved locks.)

ID	Technical Decision	Why It Matters	Options Compared	Recommendation	Cost / Learning / Maint. Impact	Approval
OTD-01	Frontend Framework	Core UI speed, PWA & mobile UX	Next.js (React+TS) · Vite React · HTMX	Next.js (React + TS)	Free; moderate TS curve; best PWA/routing ecosystem	Founder + Tech
OTD-02	Backend Framework	Balances solo Python skill vs. deployment simplicity	Next.js unified server · Python FastAPI · Express · NestJS	Next.js unified (if okay learning TS) OR FastAPI (if prioritizing Python basics)	Unified = 1 deploy, lowest ops; FastAPI = 2 deploys, familiar language & AI readiness	Founder + Tech
OTD-03	Database & Hosting Provider	Reliability, ACID txns, free-tier terms	Supabase Postgres · Neon · Railway	Supabase PostgreSQL	₹0 starter; verify inactivity-pause & backup rules before beta	Founder
OTD-04	Authentication Approach	Security, OAuth, recovery & lock-in	Supabase Auth · Magic-link only · Clerk · Custom	Supabase Auth (Email/pw + Google)	₹0 starter; fast & safe; wrap behind thin adapter	Founder
OTD-05	Initial Deployment Platform	HTTPS, previews, CI/CD ease	Vercel · Cloudflare Pages · Render/Railway	Vercel (unified) + Render/Railway if FastAPI	₹0 beta; watch hobby vs. commercial ToS	Founder
OTD-06	Product Metadata Extraction	Link quality vs. SSRF/copyright risk	Text-only OG meta · No auto-fetch (manual only) · Paid preview API	Minimal text-only OG meta + manual fallback (pending POQ-05 legal review!)	₹0; strict SSRF defense required	Founder + Legal
OTD-07	Real-Time Communication	UX freshness vs. complexity	Smart polling · SSE · WebSockets/Realtime	Smart polling / refresh-on-focus	₹0; lowest maintenance	Founder
OTD-08	Notification Infrastructure	Post-MVP re-engagement	None/in-app (A6) · Resend/email · Web Push	Keep in-app + WA share in MVP; evaluate email first in P2	₹0 in MVP	Founder
OTD-09	AI Provider & Model Strategy	Phase 2+ cost, privacy & quality	Rule-based · Hosted LLM API · Open-source	Rule-based first (Phase 2); hosted LLM only with zero-training DPA & caps	₹0 in MVP/early P2	Founder (P2)
OTD-10	Analytics & Monitoring Tools	Beta KPI visibility + crash debugging	Sentry + privacy-first analytics (e.g., Plausible/PostHog) · Host logs only	Sentry (free) + consented lightweight events	₹0 beta; strict PII scrubbing	Founder
OTD-11	Payment Integration Strategy	RBI PA compliance & liability	Ledger-only (A5) · Non-custodial UPI deep-links · PA partner	Ledger-only MVP; legal review before any deep-link or PA rail	₹0 MVP; prevents regulatory exposure	Founder + Legal
27. Final Technical Architecture Summary
Recommended MVP Architecture: Modular monolith, mobile-first PWA, server-side permission checks + PostgreSQL defense-in-depth, zero microservices, zero file uploads (A4), zero custody of funds, zero AI dependencies.
Recommended Initial Stack (Pending OTD-01–OTD-05): Next.js (React + TypeScript) + Supabase PostgreSQL + Supabase Auth (Email/Password + Google OAuth) + Vercel, single GitHub repo (with Python FastAPI clearly documented as the strongest alternative if staying in Python).
Main Components: Client PWA, Backend Domain Modules, SSRF-Safe Link Processor, PostgreSQL (17 conceptual entities), Managed Auth, Error Monitoring & Consented Analytics.
Main External Dependencies: Retailer public URLs, best-effort metadata tags, hosting/auth free tiers, legal/DPDP review; zero assumed retailer APIs or payment integrations.
Security & Privacy Priorities: Deny-by-default room AuthZ + RLS, SSRF protection, 18+ beta gate, generic pre-join invite screen (F1), "Deleted Member" anonymization (A5), zero PII in logs, DPDP-aligned deletion.
Deployment Approach: Local dev → PR preview staging → Production Private Beta with free-tier CI/CD, daily backups, and dry-run restore test.
Key Technical Risks: Retailer link-preview blocking, IDOR/SSRF mistakes by solo dev, DPDP/copyright uncertainty, Python-vs-TS learning curve, free-tier policy changes.
Implementation Phases: Foundation → Core Collaboration → Shopping Coordination → Reliability & Launch → Future Capabilities.
Unresolved Decisions: OTD-01–OTD-11 (most urgent pre-code: OTD-01/OTD-02 Next.js unified vs. FastAPI, OTD-03/OTD-04, and OTD-06 pending POQ-05 legal review).
28. Final Quality Review
#	Quality Check	Status	Notes
1	Part 1 & Part 2 form one coherent TRD.md	Pass	Unified Sections 1–28
2	Architecture matches PRD.md & FRD.md	Pass	Exact alignment incl. A1–A6 & F1–F6
3	No unapproved feature silently entered scope	Pass	Uploads off, push/email deferred, AI/payments deferred
4	Recommendations distinguished from approved choices	Pass	All stack items marked pending OTD-01–OTD-11
5	Conceptual DB design supports all workflows	Pass	All 17 required entities + Mermaid erDiagram
6	Security & privacy woven throughout	Pass	AuthZ, RLS, SSRF, Threat Model, DPDP deletion
7	Payment tracking distinct from processing	Pass	Ledger-only + integer paise math + RBI flag
8	Retailer integrations never assumed	Pass	Manual fallback + zero scraping/password storage
9	Appropriate for solo beginner developer	Pass	Python basics honored; modular monolith recommended
10	No premature microservices / Redis / K8s	Pass	Explicitly rejected for MVP
11	Technical requirements testable	Pass	Mapped in Sec. 20 & Sec. 25 Traceability Matrix
12	Costs, RPO/RTO & risks labeled estimates/recommendations	Pass	Clearly flagged throughout
13	Open decisions & legal flags documented	Pass	OTD-01–OTD-11 + DPDP/copyright flags

End of CONNECT — Technical Requirements Document (CONNECT-TRD-001, v0.1). Complete documentation suite now available in BRD.md, PRD.md, FRD.md, and TRD.md. Confirm OTD-01–OTD-06 before initializing the project repository.
