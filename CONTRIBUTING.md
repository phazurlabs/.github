# Contributing to Phazur Labs projects

This is the org-wide default. **A repository's own `CONTRIBUTING.md` always takes
precedence** — read that first if it exists.

## Before you open a pull request

Every Phazur Labs repository that accepts outside contributions requires a signed
**Contributor License Agreement**. Open your pull request; an automated check posts the
document and instructions if you have not signed yet. You sign by replying on the pull
request with the exact phrase the check gives you.

**You keep full ownership and copyright of your contribution.** The CLA is a license
grant to Phazur Labs LLC, not an assignment away from you. You remain free to use,
license, and sell your own work however you like.

Also sign off your commits to certify you have the right to submit them:

```bash
git commit -s -m "your message"
```

## Ground rules

- **Only submit code you have the right to submit.** Do not paste in code from another
  project, your employer, or a client engagement unless you are certain of its license
  and you disclose that license in the pull request description.
- **No GPL, AGPL, SSPL, or similar copyleft dependencies.** They conflict with
  Apache-2.0 distribution, and AGPL is especially disqualifying because network access
  counts as distribution. If you need a copyleft dependency, open an issue first.
- **New source files need an SPDX header** matching the repository's license, e.g.
  `// SPDX-License-Identifier: Apache-2.0`.
- **Do not modify `LICENSE`, `NOTICE`, or `TRADEMARKS.md`** in a pull request. Those are
  maintained by Phazur Labs LLC, and a CI check will fail the build if they drift.

## Security

Never report a vulnerability through a public issue or pull request. See
[SECURITY.md](SECURITY.md).

## Trademarks

Contributing grants you no right to use the Phazur Labs name or marks. Repositories
carry a `TRADEMARKS.md` setting out what is and is not permitted. In short: you may
refer to a project by name truthfully, but a modified fork must be renamed.

## Licensing of Phazur Labs repositories

| What it is | License |
|---|---|
| SDKs, MCP servers, connectors, plugins, examples | Apache-2.0 |
| Core product | Source-available or private |
| Written material — methodology, prompt libraries | CC-BY-4.0 |

Apache-2.0 rather than MIT because it carries an express patent grant and retaliation
clause; MIT is silent on patents.
