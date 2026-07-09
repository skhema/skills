# Pick the right surface

Skhema exposes the same environment through three surfaces. They are not
ranked — each wins for a different situation. Pick before you start; the
choice shapes how you authenticate, how you read results, and how you
recover from errors.

## The three surfaces

**CLI — `skhema` in a terminal.** The default for an agent with shell
access. One binary, the credential precedence and exit-code contract are
built in, `--json` gives you a parseable envelope. Best for: interactive
work, CI steps, shell-driven agents, one-off commands, anything scriptable.

**Public API — `api.skhema.com/v1`.** Raw HTTP. Best for: code running
inside an application (not a shell), a language without the CLI installed,
or when you need a route the CLI doesn't wrap yet. It is self-describing —
`GET /v1/openapi.json` returns the full live route surface. You still need
a credential (an API key in the `Authorization` header, or a JWT obtained
by key exchange).

**MCP — Skhema tools inside the agent.** Best when you are already an agent
in an MCP-capable host and want Skhema as native tools rather than shelling
out. Registered by `skhema init` or `skhema-setup`. No terminal, no HTTP
plumbing — the host handles auth and transport.

## How to choose

| Situation | Surface |
|---|---|
| You have a shell and the CLI is (or can be) installed | **CLI** |
| You're inside application code, no shell | **Public API** |
| The CLI doesn't wrap the route you need | **Public API** (`skhema api …` or raw HTTP) |
| You're an MCP-host agent and want native tools | **MCP** |
| CI pipeline step | **CLI** with `--api-key` or `SKHEMA_API_KEY` |
| You need to discover what routes exist | **Public API** — `GET /v1/openapi.json` |

When two fit, prefer the CLI: it centralises the credential precedence, the
`{ ok, command, data|error }` envelope, and exit codes 0–5 so you don't
reimplement them.

## The CLI is a thin client over the same API

`skhema element create` and `POST /v1/.../elements` do the same thing. So
you can mix: script the common path with the CLI, and reach for a raw route
only where the CLI has no wrapper. The escape hatch is built in:

```sh
skhema api routes                       # list every live gateway route
skhema api GET /workspaces              # raw authenticated GET (leading /v1 optional)
skhema api POST /workspaces --data @body.json
skhema api GET /workspaces/<workspace-id>/elements --query limit=10
```

`skhema api` uses the same credential precedence as every other command, so
you get authenticated raw access without hand-rolling headers. The gateway
does NOT infer your organization from the path — the org comes from the
credential (an API key's binding, or your consent-selected OAuth org). If a
raw call returns the wrong org's data, fix the credential, not the path.

## Don't fight the surface

- Reading one field off one object from a shell → CLI, not raw HTTP.
- Bulk work across hundreds of objects from app code → Public API, drive it
  with real code, not a shell loop over the CLI.
- Already have MCP tools bound → use them; shelling out from an MCP agent
  just adds a credential you have to manage separately.
