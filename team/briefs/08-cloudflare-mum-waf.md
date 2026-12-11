# Brief 08: Cloudflare bot traffic, mumcentral / mumspantry (Haxor, opsSec)

Client: Australian client (Belinda). Zones: `mumcentral.com.au`, `mumspantry.com.au`. Keep this client separate from KLY in all output.

## Why
On 2026-12-10 GA showed 3,727 users, only 438 Australian. The rest (US, UK, DE, JP, NL, IN, FR, RO) have 0-18% engagement and 0-14 s on site, a bot pattern. The earlier CN/SG rule worked but the bots moved. Belinda also worries about site speed. The CTO approved the plan below on 2026-12-11.

## Access
- API token and account ID: `herdr-office/cf-mum-token.md` (line 1 token, line 2 account ID). Excluded from git on this machine. **Never print the token, copy it into chat, the vault, a commit or a report.**
- Scope: only the two zones above. Permissions: Zone Read, Zone Analytics Read, Zone WAF Rules Edit. No DNS, SSL or Zone Settings; no `bot_management` access.
- Expires 2026-12-14. When the work is done, tell the CTO so the token is deleted in the dashboard and the file removed.

## Done so far (by Acro, 2026-12-11)
- mumcentral custom WAF rules now: `Challenge CN/SG` (existing, managed_challenge) and `Challenge Moreover crawler (2026-12-11)` (new, managed_challenge, `http.user_agent contains "Moreover"`; about 25k requests/day).
- mumspantry has no custom rules. Not analysed yet.
- Backup and rollback: vault `ACROREBYC/Reports/attachments/`: `cf-mumcentral-waf-BEFORE-2026-12-11.json`, `...-AFTER-B-2026-12-11.json`, `cf-mumcentral-rollback.sh --list` or `<description substring>` (disables the matching rule, never deletes).
- 23h traffic (mumcentral, requests): US 111k, AU 100k, SG 16k, GB 10.6k, DE 9.5k, CN 6.7k. ASN and firewall-event fields are not available through the API on this plan; use the dashboard (Security > Analytics/Events).

## Your tasks, in order
1. **Monitor rule B** for a few hours in Security Events. If real users or integrations are challenged, disable it with the rollback script and report.
2. **Find out before rule A:** what is `nginx-ssl early hints` (31k requests; maybe own origin/CDN traffic that must not be challenged), and which integrations must pass (Zapier, webhooks, uptime monitors, payment). Ask the CTO/Belinda if unknown.
3. **Rule A** (only after 1 and 2 are clear, and the CTO says go): managed_challenge for
   ```
   (not ip.geoip.country in {"AU" "NZ"} and not cf.client.bot
    and not starts_with(http.request.uri.path, "/feed")
    and not starts_with(http.request.uri.path, "/wp-json")
    and not http.request.uri.path contains "sitemap"
    and not http.request.uri.path eq "/robots.txt")
   ```
   Add exceptions for anything found in step 2. Then test: Googlebot (Search Console live test), feed, homepage from outside AU. After it is stable, disable the old CN/SG rule (disable, do not delete).
4. **Rule C** (`/xmlrpc.php` block) only if the CTO confirms Jetpack or the WordPress app is not used.
5. **mumspantry:** analyse its traffic first (same queries as mumcentral), then propose rules to the CTO. Do not copy rules blindly.

## Not yours / do not do
- **Bot Fight Mode:** the CTO turns it on in the dashboard (Security > Settings, filter "Bot traffic"). It cannot be skipped by WAF rules and may challenge Zapier/RSS/API traffic. No token permission for it.
- No DNS, SSL, zone-settings or other-zone changes. No deleting rules. Only add/disable rules listed here; every other WAF change needs CTO approval first.
- Failed WordPress logins, plugin/theme updates and server load are outside Cloudflare: report them as a need for WP/hosting access (wp-engineer), do not try workarounds.
- Free plan has no "Log" action: rules go live immediately, so deploy one at a time and watch Security Events right after.

## Reporting
Per `Team/Working Rules.md`: result first, short. Mark numbers VERIFIED (API/dashboard) or UNVERIFIED. Write a dated line in `Daily/<date>.md`, update the project note, overwrite `Team/Handoff/Haxor.md`. Client-facing text, if any, is drafted for the CTO in first person singular ("I"), diplomatic, English; the CTO sends it. End with `DONE: <path>` or `BLOCKED: <need>`.
