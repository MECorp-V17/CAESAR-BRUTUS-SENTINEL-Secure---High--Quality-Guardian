# Mandatory extended assurance controls

Applies to all projects, adapted to the actual stack and enabled features. This is a control catalogue and agent workflow, not an executable scanner or legal certification. Do not add dependencies, Docker, cloud services or product features merely to satisfy a checklist.

## Production readiness

| ID | Required verification |
|---|---|
| PROD-01 | Server-side rate limits, atomic per-account quotas, request/upload size, concurrency, timeout, retry and spend budgets; test boundary and concurrent requests with synthetic fixtures. Verify provider limits, alerts and safe degradation; no live stress tests. |
| PROD-02 | Validate required environment configuration at startup/build as appropriate; fail closed for missing critical configuration, separate dev/staging/prod, least-privilege credentials; never expose privileged variables in client builds or logs. |
| PROD-03 | Consistent error boundary for server, client and asynchronous jobs; redact sensitive details, return safe messages, correlate sanitized events, preserve correct status and transaction outcomes. Test failure and recovery paths. |
| PROD-04 | Verify actual database connection strategy, pooling where applicable, limits, timeouts, cleanup and bounded readiness/health checks; avoid leaking infrastructure or secrets. Managed SDK/API architectures need not add a direct pool. |
| PROD-05 | Document release rollback/forward recovery, compatible migrations, backup scope including object storage, encryption/access, RPO/RTO and isolated restore drill; validate signing and artifact identity. Docker only if already justified by architecture. Never restore over live data without authorization. |

## Security and business logic

| ID | Required negative and positive checks |
|---|---|
| SEC-01 | Admin routes, API/RPC and direct database operations deny ordinary users; authorized roles retain intended access. |
| SEC-02 | Object identifiers never grant authority: test cross-account and tenant read/write/delete/list/search/media access with two synthetic identities. |
| SEC-03 | Scan source, history (when accessible), artifacts and logs for credentials; distinguish public client keys from privileged keys; redact and escalate rotation. |
| SEC-04 | Trusted server/store catalogue determines price, currency, product and entitlement; reject manipulated client pricing. |
| SEC-05 | Validate quantities, amounts, precision, ranges and state transitions; reject negative/overflow/invalid values and verify legitimate transactions. |
| SEC-06 | Verify payment proof with trusted provider, signature, account/product/environment binding, replay resistance, idempotency, refund/revocation reconciliation; no real charges in tests. |
| SEC-07 | Enforce coupon eligibility, expiry, maximum use and atomic redemption; test concurrent duplicate redemption and valid discounts. |
| SEC-08 | Reject role/owner/entitlement mass assignment on signup/profile update; privileged changes only through authorized server paths. |
| SEC-09 | Verify OTP/reset code expiry, entropy, single use, account binding, attempt limits and enumeration resistance using bounded fixtures; no brute-force testing. |
| SEC-10 | If AI is used, treat prompts, retrieved text and tool outputs as untrusted; enforce tool permissions independently, isolate tenants, prevent sensitive output and unapproved external actions; bound costs. |
| SEC-11 | Validate lengths/types and encode untrusted names/text for each output context; prevent script/template/command execution; preserve legitimate Unicode. |
| SEC-12 | Enforce upload authorization, size/count, actual content type, safe paths, decoding limits, quarantine/scanning where appropriate, metadata privacy and private object access. Use harmless synthetic fixtures. |
| SEC-13 | Prevent .env, credentials, debug artifacts and source maps containing secrets from being published; verify ignore rules, history and packaged output; never log values. |
| SEC-14 | Parameterize database/search queries and safely construct filters, sorting and pagination; verify authorization and bounded resource use; test harmless invalid inputs and normal searches. |

## Privacy, legal and commercial assurance

These checks identify evidence and legal review blockers; agents do not give legal approval. Determine applicable jurisdictions, actual controller/operator, age policy, feature scope and current official requirements. Do not assume Turkish law applies to every project. For Turkey review KVKK 6698, applicable 6502/6563/5651 and secondary regulations, current regulator decisions, and operator status with qualified counsel. Official starting points: https://www.kvkk.gov.tr/ ; https://www.mevzuat.gov.tr/ ; https://ticaret.gov.tr/ ; https://iys.org.tr/ . Record date, exact source and applicability; do not invent legal conclusions.

- PRIV-01: inventory personal data, collection method, purpose, legal basis, recipient, access, retention and deletion. Trace derived copies in logs, caches, search, exports, backups and notifications. Verify account deletion and legal retention exceptions; test restore does not silently resurrect revoked access.
- PRIV-02: map all outbound domains/SDKs including remote fonts, maps/geocoding, email, push, analytics, crash reporting, CDN and hosting. Record actual regions, subprocessors, IP/coordinate/token exposure and transfer mechanism; unknown provider facts remain unresolved. Where feasible bundle appropriately licensed fonts locally without changing design. For cross-border transfers require jurisdiction-specific legal review and actual lawful mechanism, not blanket consent.
- PRIV-03: minimize precise/background location, use contextual permissions, verify denial/revocation, remove unnecessary metadata, prevent cross-account location inference and notification leakage. OS permission is not automatically legal consent.
- PRIV-04: enforce content visibility and private media authorization end-to-end; disable other-user download/export UI if required by product, protect object links and caches, test capture/recording protections per OS where required; disclose residual copying risk and do not claim absolute prevention. Public posting is not a blanket reuse license or waiver of privacy rights.
- PRIV-05: verify full accessible, versioned terms, community rules, privacy notice and required disclosures before acceptance; store server-side version/hash/time and applicable consent or notice-delivery evidence. Separate mandatory terms, statutory notice and freely given optional consent. Do not treat age attestation as verified identity. Provide reporting, moderation and appeal mechanisms proportionate to product.
- PRIV-06: separate transactional communications from marketing; optional channel-specific preferences and easy withdrawal, suppression and applicable registries (e.g. IYS); no unsolicited marketing or forced consent. Do not collect phone numbers merely to implement an unused channel.
- PRIV-07: before monetization verify clear tax-inclusive pricing, precontractual disclosure, purchase obligation, renewal/frequency, cancellation, refunds/cooling-off exceptions, notices and durable confirmation under applicable law and store policy. Do not implement blanket no-refund or unlawful automatic renewal. Disable unapproved payment features; never store card details unless separately authorized and compliant.
- PRIV-08: verify incident response owner, evidence preservation, containment, credential revocation, affected-user/regulator notification deadlines, communication and recovery drills. For Turkey verify current KVKK breach reporting rules and applicability with counsel. No liability waiver substitutes for security controls. Review business registration, tax, insurance and operator legal restrictions separately with professionals.
- PRIV-09: reconcile app store privacy/data safety disclosures, actual runtime data flows and promises in policy. No invented provider names or assurances. Missing required legal approval or unlawful processing blocks affected release; a free release still requires applicable privacy compliance.

## Independent evidence workflow (adapted from Cloudflare)

Reference: https://github.com/cloudflare/security-audit-skill (README and skills/security-audit/). This is an original adaptation, not a vendored installation or claim of Cloudflare certification. Verify upstream revision before any optional adoption; no automatic install or external code execution.

1. Reconnaissance: architecture, trust boundaries, asset/source/artifact identity and coverage ledger. Ledger units have stable ID, applicable control IDs, source paths, actor/resource, method, owner, status, evidence and exact blocker. Include untested areas.
2. Coverage-led hunting: assign isolated reviewers per trust boundary; a coverage critic identifies omissions, not just findings. Deduplicate by root cause and affected boundary. Prefer source review and bounded synthetic local evidence.
3. Candidate verification: fresh reviewer not involved in discovery tries to refute each candidate. Require concrete actor, preconditions, resource, source trace, actual security consequence and safe observed result. No production probing, real data, unbounded fuzzing or unauthorized third-party testing. Run target-controlled code only in OS-enforced isolated sandbox with network off, sanitized environment, read-only source, scratch-only writes and resource/time limits; if unavailable use source-only review and record blocker.
4. Structured results: maintain coverage-ledger.json and findings.json. Findings require stable ID, root cause, linked control/coverage IDs, source commit and location, actor/resource, preconditions, impact, evidence references, verifier identity, verdict and blocker or severity as applicable. Verdicts confirmed / needs_validation / rejected; severity only for confirmed, exact blocker for needs_validation, refutation evidence for rejected. Record defense-in-depth observations separately. Validate JSON syntax, required fields, enums, unique IDs, links and independent reviewer identity; if validator unavailable report NOT RUN. Never claim schema compliance without running the relevant validator.
5. Independent final-record verification: fresh reviewer checks current source, evidence and claims; invalidate stale records after material changes. If independent agents/tools are unavailable, disclose limitation and block approval where independence is required. BRUTUS fixes confirmed root causes with regression tests; SENTINEL must not be the implementer or sole discovery reviewer.
6. Report: derive REPORT.md, FINDINGS-DETAIL.md and NEEDS-VALIDATION.md from verified records and ledger, alongside existing role reports. Preserve rejected records, coverage gaps, actual commands/versions/exit codes, dates and evidence scope. Store sensitive evidence privately. Keep prior runs additive, revalidate changed paths, stop with explicit gaps rather than endless cycles.

## Acceptance rules

Record each PROD, SEC and PRIV ID as PASS / FAIL / PARTIAL / NOT RUN / BLOCKED / N/A with reason, source or configuration evidence, test evidence, candidate identity and reviewer. N/A requires verified feature absence or justified non-applicability; future payment/AI features must be re-gated on activation. Existing controls are verified, not rewritten needlessly. Unresolved Critical/High, missing mandatory high-risk evidence, unlawful processing or missing required legal approval block release. Only authorized human owners approve production operations; no agent may waive these blockers. No certification of absolute security or immunity from penalties.
