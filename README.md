<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg?v=b171fe9a"><img alt="sathew: junior security engineer. AppSec, DevSecOps, SOC." src="assets/header-light.svg?v=17a44ee0" width="100%"></picture>

<p>
<a href="https://github.com/sathew1337/authzmap"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/authzmap-dark.svg?v=aeeaeeec"><img alt="authzmap: every route in a Python web app with the authorization that guards it" src="assets/authzmap-light.svg?v=4d43de45" width="49%"></picture></a>
<a href="https://github.com/sathew1337/ciflakes"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ciflakes-dark.svg?v=bfa61749"><img alt="ciflakes: flaky GitHub Actions jobs and the CI time they cost" src="assets/ciflakes-light.svg?v=4cfc4e0b" width="49%"></picture></a>
</p>
<p>
<a href="https://github.com/sathew1337/holecheck"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/holecheck-dark.svg?v=41de0454"><img alt="holecheck: links checked against the CERT Polska Warning List" src="assets/holecheck-light.svg?v=44a122ba" width="49%"></picture></a>
<a href="https://github.com/sathew1337/sathew1337/tree/main/findings"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/findings-dark.svg?v=e57923fc"><img alt="findings: security research log" src="assets/findings-light.svg?v=a3a225ba" width="49%"></picture></a>
</p>

### What I look for

- Broken access control: IDOR, missing checks on one HTTP method, privilege boundaries between roles
- OAuth 2.0 and OIDC flows, token validation, redirect handling
- SSRF and the trust between backend services
- Security checks that run in CI, so the same bug does not come back

I mostly read Python web code (Flask, FastAPI, Django, Pyramid) and the TypeScript around it.

### Findings

| ID | Date | Program | Class | Status |
|---|---|---|---|---|
| SA-2026-001 | 2026-11-08 | hack.cert.pl (target withheld) | SSRF, CWE-918, pre-auth | reported |
| SA-2026-002 | 2026-12-05 | open source (withheld) | auth flow, 6 items | in disclosure |

Write-ups go to [`findings/`](findings) once the owner has shipped a fix.

<details>
<summary>Audits that found nothing</summary>

| When | What | How | Result |
|---|---|---|---|
| 2026-11 | MWDB 2.20.0 (mwdb-core) | source review: authz, tokens, OIDC | clean |
| 2026-12 | MWDB 2.20.1, variants of a published advisory | source review | clean |
| 2026-11 | www.gov.pl public surface | black box | clean |
| 2026-12 | moje.cert.pl organization model | grey box, own account | clean |

</details>

### Writing

- [How much CI time do popular open source repos lose to flaky jobs?](https://dev.to/sathew1337/how-much-ci-time-do-popular-open-source-repos-lose-to-flaky-jobs-3ld5) Data from 50 repositories, made with ciflakes.

### Toolbox

`Python` `TypeScript` `Bash` `Linux` `Docker` `GitHub Actions` `Burp Suite` `Caido` `nuclei` `semgrep` `Wireshark` `Splunk` `ELK` `Active Directory`

### Rules I test by

1. Authorized scope only: bug bounty programs and code I am allowed to test.
2. No user data touched, no denial of service, rate limits respected.
3. Details stay private until the owner ships a fix.
