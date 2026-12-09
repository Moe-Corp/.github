# Security policy

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for a security problem.**

Report it privately through GitHub: open the **Security** tab of the affected repository, then
**Report a vulnerability**. For example, for the SDK:
<https://github.com/Moe-Corp/MoeLog.js/security/advisories/new>.

Please include:

- the affected repository and version,
- what an attacker can do, and under which conditions,
- the steps or code that reproduce it.

## What happens next

- **Within 7 days** you get an answer confirming that the report was received and whether it is
  accepted as a vulnerability.
- The fix is developed in a private security advisory. You are invited to it and can review the
  fix before it is released.
- Once the fixed version is published, the advisory is made public and you are credited, unless
  you prefer not to be.

Please keep the details private until the advisory is published.

## Supported versions

| Stage | Versions that get security fixes |
|---|---|
| Before 1.0 | The latest `0.X` minor release only. Alphas (`-alpha.N`) are fixed by the next alpha |
| From 1.0 on | Every major that still has an LTS branch (`release/X.x`) |

A fix is never backported to an older `0.X` line. Upgrade to the latest minor to get it.
