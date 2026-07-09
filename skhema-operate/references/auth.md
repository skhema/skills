# Authenticate and bind the right org

Almost every command needs a credential. This is how to get one, how the
CLI decides which one to use, and how to read the org binding so you act on
the right organization.

## First, is the CLI even installed?

```sh
skhema --version
```

If that fails, install it:

```sh
npm install -g @skhema/cli
```

## Two credential lanes

**API key — for headless, CI, and agents.** A long-lived `sk_live_…` string
bound to one organization. No browser needed. This is the right lane for any
non-interactive runtime.

- Store one: `skhema auth key use sk_live_…`
- Or pass per-invocation: `skhema … --api-key sk_live_…`
- Or set the env var: `export SKHEMA_API_KEY=sk_live_…`
- Create a new key (needs an interactive login first):
  `skhema auth key create --name "ci-runner" --permission read-write --scope org --use`
  (`--permission` is `read | write | read-write`; `--scope` is `org | user`;
  `--use` stores it as the CLI credential immediately.)
- List / revoke: `skhema auth key list`, `skhema auth key revoke <key-id>`

**OAuth session — for a human at a terminal.** A browser login bound to the
org you consent to.

- `skhema auth login` (interactive browser flow)
- `skhema auth login --headless` (device-code flow — no local browser; use
  on a remote box or in a container)

## Credential precedence (highest wins)

The CLI resolves ONE credential per invocation, in this fixed order:

1. `--api-key <key>` flag
2. `SKHEMA_API_KEY` environment variable
3. stored API key (`skhema auth key use`)
4. OAuth session (`skhema auth login`)

Consequence: a stray `SKHEMA_API_KEY` in the environment silently overrides
your stored key and your OAuth session. If a command acts as the wrong
identity, check the env var first.

## Always know who you are

```sh
skhema auth status
```

Prints which credential is active and which org it resolves to. Run it
whenever a result looks like it came from the wrong organization, or before
any write you can't easily undo.

## The org binding — the trap on the OAuth lane

- An **API key** is bound to its org at creation. You cannot switch it; to
  act on a different org, use a key issued for that org.
- An **OAuth session** acts on the org you consented to. Change it:

```sh
skhema auth switch <org-slug>
skhema auth switch                 # no slug: pick from consented orgs
skhema auth switch --headless      # device-code consent fallback
```

If writes land in the wrong org on the OAuth lane, you skipped
`auth switch`. There is no per-command org override for the OAuth session —
switch it, confirm with `auth status`, then act.

## Handling exit code 3

Exit **3** means no usable credential resolved. Do NOT retry the same
command — it will keep failing. Instead:

1. `skhema auth status` — confirm nothing is active.
2. Headless / CI / agent? Set an API key (lane 1). Human at a terminal?
   `skhema auth login`.
3. Re-run the original command.

## The other credentialed exit codes

- **4** (permission/plan denied, 403/402): the credential is valid but not
  allowed to do this — wrong permission on the key (`read` key attempting a
  write), wrong role, or a plan gate. Don't re-auth; change what you're
  asking or which key you use.
- **5** (rate limited, 429): back off, then retry.

## Registered-agent identity (autonomous runtimes)

If this runtime was enrolled as a registered agent, it signs its own
requests instead of carrying a key:

```sh
skhema agent status --verify     # show and verify this runtime's identity
skhema agent rotate              # rotate the signing key; identity + grants unchanged
```

Enrollment (`skhema agent enroll <token>`) is a one-time onboarding step —
see the `skhema-setup` skill. Never cache a derived agent JWT; let the CLI
sign per request.
