## Moe Corp

We build **MoeLog**: monitoring for logs, errors and process health that can report how your
process died, because the reporter does not live inside it.

Your application writes to a local socket and forgets. A separate process, the sidecar, persists,
retries and uploads. It outlives the app it watches, so it can report the failures an in-process
SDK never sees: a SIGKILL or an out-of-memory kill, a blocked event loop, a process that died before
its instrumentation ran.

| Repository | What it is | License |
|---|---|---|
| [MoeLog.js](https://github.com/Moe-Corp/MoeLog.js) | The SDK for Node and Bun, published on npm as `@moecorp/moelog-*` | Apache-2.0 |
| [MoeLog.server](https://github.com/Moe-Corp/MoeLog.server) | The ingest API and the dashboard, self-hostable with Docker | AGPL-3.0 |
| [MoeWebsite](https://github.com/Moe-Corp/MoeWebsite) | [moecorp.org](https://moecorp.org) | |

```bash
npm i @moecorp/moelog-node
```

**Status: alpha.** The wire protocol (MLWP) can still change between releases.

Questions and ideas go to each repository's Discussions. Pull requests are welcome: read
[how we take contributions](https://github.com/Moe-Corp/.github/blob/main/CONTRIBUTING.md) first,
and report vulnerabilities [privately](https://github.com/Moe-Corp/.github/blob/main/SECURITY.md).
