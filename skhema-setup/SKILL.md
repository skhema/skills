---
name: skhema-setup
description: "Use when onboarding a runtime into the Skhema environment for the first time — installing the CLI, verifying a credential, installing the Skhema skills, or registering the Skhema MCP server. The one-time setup before any Skhema work; for actual work in the environment use skhema-operate."
---

# Setup

This is the one-time onboarding of a runtime into the Skhema environment. It
does three things: verify a credential, install the Skhema skills, and
register the Skhema MCP server. One command does all three —
`skhema init` — and this skill is the decisions and checks around it. Once a
runtime is set up, actual work happens through `skhema-operate`, not here.

## Install the CLI first

```sh
skhema --version || npm install -g @skhema/cli
```

## The one command

```sh
skhema init --yes --json
```

- `--yes` — non-interactive: do everything possible, never prompt. This is
  the right posture for an agent or CI. Drop it only for a human who wants
  to be walked through each choice.
- `--json` — parse the `{ ok, command, data|error }` envelope to confirm
  what happened instead of scraping text.
- `--force` — overwrite an existing stored key or a conflicting MCP entry.
  Use only when re-onboarding a runtime that's already partly set up.

What it does: verifies (and optionally stores) a credential, installs the
bundled skills to every detected agent platform, and registers the MCP
server. Narrow it with `--skip-skills` or `--skip-mcp` if you only want part
of it.

## Decision 1 — which credential lane?

`skhema init` needs a credential to verify. Choose before running:

- **Agent, CI, or headless box → API key.** Pass it straight in:
  `skhema init --yes --json --api-key sk_live_…`. The key stores itself as
  the CLI credential. No browser required. This is the default for any
  non-interactive runtime.
- **Human at a terminal → OAuth.** Run `skhema init` (or `skhema auth login`
  first), and consent in the browser. On a remote box with no local browser,
  use the device-code flow: `skhema auth login --headless`, then
  `skhema init --yes`.

If you have no key and can't open a browser, you can't finish setup — get an
API key issued (`skhema auth key create` from an already-authenticated
session, or from the dashboard) and use the API-key lane.

## Decision 2 — which platforms get the skills?

By default `skhema init` installs skills to every agent platform it detects.
To see what it found and where skills land:

```sh
skhema skills platforms
```

To install to just one platform, do setup with `--skip-skills`, then:

```sh
skhema skills install --platform <id>
```

`skhema skills list` shows what's bundled; `skhema skills update` refreshes
installed skills to the latest bundled versions later.

## Verify — setup isn't done until these pass

**1. The credential resolves and points at the right org:**

```sh
skhema auth status
```

Exit **3** here means no credential resolved — the verify step of init
didn't land one. Re-run the credential lane you chose. If it resolves but
names the wrong org, an OAuth session can be moved with
`skhema auth switch <org-slug>`; an API key is bound to its own org and must
be reissued for a different one.

**2. A real read succeeds** (proves the credential actually works, not just
that it's stored):

```sh
skhema workspace list --json
```

`ok: true` with a `data` array → the environment is live. Exit **4**
(permission/plan denied) means the credential is valid but under-scoped —
check the key's permission and the org's plan; setup is otherwise fine.

**3. The MCP server is registered** (if you didn't `--skip-mcp`): confirm it
appears in the host's MCP server list. If registration conflicted with an
existing entry, re-run with `--force`.

## Exit codes to expect during setup

| Code | During setup it means |
|---|---|
| 0 | step succeeded |
| 2 | bad flag or argument — fix the command |
| 3 | no usable credential — pick and supply a lane above |
| 4 | credential valid but denied — under-scoped key or plan gate |

## Registered-agent enrollment (autonomous runtimes only)

If this runtime should act as its own signed identity rather than carry a
shared key, enroll it once with a one-time token from the dashboard:

```sh
skhema agent enroll <token> --name "my-runtime" --mode delegated
skhema agent status --verify
```

This is separate from `skhema init` and only for runtimes that need their
own agent identity. Most setups use an API key and can skip it.
