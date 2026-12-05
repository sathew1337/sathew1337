```text
  ██████  ▄▄▄     ▄▄▄█████▓ ██░ ██ ▓█████  █     █░
▒██    ▒ ▒████▄   ▓  ██▒ ▓▒▓██░ ██▒▓█   ▀ ▓█░ █ ░█░
░ ▓██▄   ▒██  ▀█▄ ▒ ▓██░ ▒░▒██▀▀██░▒███   ▒█░ █ ░█
  ▒   ██▒░██▄▄▄▄██░ ▓██▓ ░ ░▓█ ░██ ▒▓█  ▄ ░█░ █ ░█
▒██████▒▒ ▓█   ▓██▒ ▒██▒ ░ ░▓█▒░██▓░▒████▒░░██▒██▓
▒ ▒▓▒ ▒ ░ ▒▒   ▓▒█░ ▒ ░░    ▒ ░░▒░▒░░ ▒░ ░░ ▓░▒ ▒
░ ░▒  ░ ░  ▒   ▒▒ ░   ░     ▒ ░▒░ ░ ░ ░  ░  ▒ ░ ░
░  ░  ░    ░   ▒    ░       ░  ░░ ░   ░     ░   ░
      ░        ░  ░         ░  ░  ░   ░  ░    ░

  web security research  //  source review  //  coordinated disclosure
```

```console
sathew@void:~$ whoami
sathew. I read other people's auth code until something does not add up.

sathew@void:~$ cat focus.txt
[+] broken access control, IDOR, privilege boundaries
[+] OAuth 2.0 / OIDC flows and token validation
[+] SSRF and trust between backend services
[+] source review of Python web stacks (Pyramid, Flask, FastAPI, Django)

sathew@void:~$ cat rules.txt
[1] authorized scope only: bug bounty programs and code I am allowed to test
[2] no user data touched, no denial of service, rate limits respected
[3] details stay private until the owner ships a fix
```

```console
sathew@void:~$ ls -l findings/
┌─────────────┬────────────┬─────────────────────────┬─────────────────────────┬───────────────┐
│ ID          │ DATE       │ TARGET                  │ CLASS                   │ STATUS        │
├─────────────┼────────────┼─────────────────────────┼─────────────────────────┼───────────────┤
│ SA-2026-001 │ 2026-11-08 │ hack.cert.pl (withheld) │ SSRF, CWE-918, pre-auth │ reported      │
│ SA-2026-002 │ 2026-12-05 │ open source (withheld)  │ auth flow, 6 items      │ in disclosure │
└─────────────┴────────────┴─────────────────────────┴─────────────────────────┴───────────────┘

# full write-ups land in findings/ after disclosure
```

```console
sathew@void:~$ cat reviews.log    # audits that found nothing are still audits
┌─────────┬────────────────────────────────┬─────────────────────────────┬────────┐
│ WHEN    │ WHAT                           │ HOW                         │ RESULT │
├─────────┼────────────────────────────────┼─────────────────────────────┼────────┤
│ 2026-11 │ MWDB 2.20.0 (mwdb-core)        │ source: authz, tokens, OIDC │ clean  │
│ 2026-12 │ MWDB 2.20.1, advisory variants │ source                      │ clean  │
│ 2026-11 │ www.gov.pl public surface      │ black box                   │ clean  │
│ 2026-12 │ moje.cert.pl org model         │ grey box, own account       │ clean  │
└─────────┴────────────────────────────────┴─────────────────────────────┴────────┘
```

```console
sathew@void:~$ tail -1 /var/log/status
[*] currently: hack.cert.pl, edition 12/2026
sathew@void:~$ █
```
