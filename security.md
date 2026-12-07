# NEXUS — Security Policy

**Policy revision:** 6.0  
**Effective date:** 07-12-2026
**Security contact:** ntgyt4996@gmail.com
**Operator:** FOURFOLD

## 1. Purpose

NEXUS is a Discord bot and web dashboard with server-authorized information and administrative capabilities. This Policy explains how to report security issues, the safeguards implemented in NEXUS 6.0, and the production security requirements for operators.

## 2. Supported versions

| Version | Security reporting |
| --- | --- |
| NEXUS 6.0, current public release | Reports accepted |
| Earlier versions | Upgrade to the latest maintained release where possible |
| Independently modified deployments | Contact their operator; report reproducible upstream issues to NEXUS |

This table describes the intended reporting scope, not a guarantee of indefinite support or a particular patch schedule.

## 3. Responsible vulnerability disclosure

Report a suspected vulnerability privately to **[PRIVATE SECURITY EMAIL OR PRIVATE REPORTING URL]**. Do not post credentials, session cookies, user information, exploit results or access details publicly.

A useful report includes:

1. A clear description and affected feature or version.
2. The environment and conditions required to reproduce the issue.
3. Minimal, non-destructive reproduction steps using your own test server and accounts.
4. The estimated impact and any suggested mitigation.
5. Sanitized screenshots or logs, if useful.
6. A safe way to contact you for clarification.

Remove secrets and third-party personal information from your evidence. If you encounter accidentally exposed information, stop accessing it and report the issue without downloading additional records.

## 4. Scope and safe testing

Relevant issues include authentication or permission bypass, cross-server data exposure, session or CSRF weaknesses, credential disclosure, privilege escalation, unsafe uploads, injection, server-side request issues, command abuse that bypasses permissions, transaction manipulation, and security defects in the dashboard, bot or API.

Only test systems, accounts and servers you own or have express permission to test. This Policy does not authorize testing Discord, hosting providers or third-party infrastructure.

Do not:

- Perform denial-of-service, high-volume requests, mass messaging or resource exhaustion on production.
- Access, extract, modify or retain other users' or servers' data.
- Conduct phishing, credential theft, social engineering or unauthorized account access.
- Establish persistent access, evade detection or disrupt legitimate use.
- Publicly disclose exploit details in a manner that puts users at immediate risk.

Good-faith reports will be reviewed on their merits. No bounty or reward is promised. We encourage coordinated disclosure and ask researchers to allow a reasonable opportunity for investigation and remediation.

## 5. Implemented safeguards

The reference implementation includes the following measures. These do not represent a security certification or a guarantee of complete protection.

| Area | Safeguards |
| --- | --- |
| Discord authentication | OAuth authorization-code flow, independent random browser-bound temporary states, single-use consumption, validated same-origin callback and limited OAuth scopes. |
| Sessions | Random session identifiers, hashed server-side lookup, expiry, logout invalidation, HttpOnly and SameSite cookies, Secure cookies for HTTPS deployments. |
| HTTP APIs | Helmet security headers, request-size limits, rate limiter, origin and CSRF validation for authenticated modifying requests. |
| Permissions | Current Discord membership, native permissions and scoped staff access rules; actual-owner-only backup, dashboard access, audit and critical security/recovery controls; command permission and role/target hierarchy checks. Reserved access roles cannot be assigned through ordinary public role automation. |
| Database | Guild-scoped operations, unique indexes, collection validation, transactions for sensitive operations and duplicate-protection controls. |
| User content | Embed/message validation, safe regex engine for relevant filters, limited attachment/feed requests, escaped ticket transcript HTML, bounded classic/advanced Discord component layouts and restricted link actions. |
| Logging | Structured error summaries, configuration audits, metadata retention, privacy-aware log destinations and conservative actor attribution. Raw event message text is opt-in and restricted to non-public log destinations. |
| Reliability | Runtime lease, cooldowns, bounded operations and graceful shutdown. |

The operator remains responsible for securing the hosting environment, database, credentials and server settings.

## 6. Production security checklist (operator guide)

### A. Secrets and access

- Store DISCORD_TOKEN, DISCORD_CLIENT_SECRET, MONGODB_URI and optional provider credentials only in protected secret environment variables or a private local environment file.
- Never commit real .env files, database exports, authentication cookies or private keys. Rotate exposed credentials immediately.
- Restrict developer portal, hosting and database access to trusted maintainers; use MFA.
- Limit BOT_OWNER_IDS to authorized application operators.

### B. HTTPS, cookies and proxies

- Set PUBLIC_URL to the exact HTTPS production origin, for example https://nexus-bot.fadehost.app if that is still the active address.
- Register the exact DISCORD_REDIRECT_URI in the Discord Developer Portal. The app accepts /auth/callback or /api/auth/callback on its configured origin.
- Use the assigned hosting port (3000 in the reference deployment) and prevent unintended access to the origin behind a trusted proxy.
- Set TRUST_PROXY_HOPS only to the verified trusted hop count. Do not enable blind proxy trust to suppress a warning.
- Verify secure cookies, HTTPS termination and CSRF/origin enforcement.

### C. MongoDB and data protection

- Use a supported replica set or MongoDB Atlas. Restrict connectivity to the application and authorized operators; do not expose the database to the public.
- Use narrowly scoped credentials and TLS for production connections.
- Confirm encryption at rest for database storage, volumes and backup media. Application source code does not prove hosting-level encryption.
- Encrypt backups, restrict access, establish retention and perform periodic restore tests.
- Establish an authenticated data-access, correction and deletion process for all applicable collections. The existing self-service profile deletion is not full database erasure.
- Apply deletion obligations to backups when feasible and required, and prevent deleted records from becoming active again during restoration.
- Set appropriate retention for event logs, activity analytics, heat/invite records and evidence. Review persistent case, audit, ticket, tag entitlement, access policy, snapshot and guild records without universal expiry.

### D. Discord permissions and configuration

- Grant only the permissions required by enabled modules; avoid unnecessary Administrator permissions.
- Enable only required privileged intents and obtain Discord approval when applicable.
- Limit moderation, evidence, ticket and log channels to authorized staff; only the actual Discord guild owner may administer NEXUS protected backup, access, audit and critical safety/recovery workspaces; check channel and category permission overwrites.
- Avoid unnecessary personal information in custom forms, logs, messages and evidence.
- Review automated sanctions for mistakes or abuse and avoid unexpected data disclosures through public channels or webhooks.

### E. Maintenance and testing

- Track security updates and advisories for Node.js, Discord.js, Express, MongoDB drivers, frontend packages and hosting services.
- Review and test dependency updates before deployment.
- Run npm run check, npm run build and npm test. For a suitable integration test environment, run RUN_MONGO_TESTS=1 npm test.
- Validate OAuth, live permission checks, dashboard access, module behavior and failure handling in an isolated, authorized Discord test server.
- Monitor gateway status, health endpoints, operation failures and error summaries without publishing private logs.
- Repeat security review whenever features, permissions or infrastructure materially change.

## 7. Incident response

When an issue or suspected compromise is reported, the operator should:

1. **Triage:** identify affected components, information and users.
2. **Contain:** restrict compromised access, disable vulnerable functions where necessary and revoke or rotate exposed credentials.
3. **Preserve:** securely retain only the evidence necessary for investigation.
4. **Remediate:** correct the underlying issue, deploy the fix and test it.
5. **Notify:** promptly inform Discord when its API data or related systems may be compromised; notify affected users as required by Discord Developer Terms and applicable law, and authorities where required.
6. **Recover:** safely restore service and monitor for recurrence.
7. **Document:** record impact, actions and follow-up; coordinate disclosure with the reporter.

We aim to acknowledge valid reports as soon as reasonably practicable. Resolution depends on severity, reproducibility and available resources. No fixed response time is guaranteed.

## 8. Limitations

NEXUS cannot guarantee uninterrupted uptime, protection from every attack or immunity from unsafe server configurations. The owner-only boundary protects NEXUS operations; it does not revoke Discord-native Administrator privileges, hosting control or database access. Backups and restore operations remain sensitive. Its actions depend on Discord permissions and availability.

The latest implementation represented by public release 6.0 passed 91 automated tests, including isolated local MongoDB replica-set integration and Discord/API fixtures; syntax, production build and footer rendering tests also passed. The previous dashboard release also passed compiled DOM fixtures. Those tests do not constitute penetration testing, a production security audit or independent verification of the operator's infrastructure.

## 9. Contact and related policies

Private security reports: **[PRIVATE SECURITY EMAIL OR PRIVATE REPORTING URL]**.

- [Terms of Service](TERMS_OF_SERVICE.md)
- [Privacy Policy](PRIVACY_POLICY.md)
- [Discord Developer Terms](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service)
- [Discord Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy)

<!-- OPERATOR: Fill identity, date and contact fields. Establish a monitored private reporting channel. Section 6 is a generic deployment checklist; retain or separate it as appropriate. Do not reveal secrets, private network diagrams or sensitive infrastructure information. -->
