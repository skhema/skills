---
name: skhema-operate
description: "Use when working with a Skhema workspace, the skhema CLI, the Skhema Public API, or Skhema MCP tools — creating or editing elements, searching and navigating a workspace, running validation, or any job that touches the live Skhema environment. Picks the right surface, gets you authenticated, and drives the work."
---

# Operate

This skill is how an agent gets a job done inside the Skhema environment.
Unlike the practice skills, it assumes the product: a real workspace, a
credential, and one of three surfaces to act through. Its job is to route
you to the right surface, get you authenticated cleanly, and run the
concrete loop — author, navigate, validate — without fumbling.

Everything here is grounded in the real CLI. When in doubt about a flag or
command, run `skhema --help`, `skhema <command> --help`, or read the
generated reference at the docs site (`/docs/api/cli`). Do not guess flags.

## Two things every command depends on

**The credential.** Almost nothing works without one. The CLI resolves
credentials in a fixed precedence — highest wins:

1. `--api-key <key>` flag on the invocation
2. `SKHEMA_API_KEY` environment variable
3. a stored API key (`skhema auth key use`)
4. an interactive OAuth session (`skhema auth login`)

If none resolves, the command exits **3** ("no usable credential"). That is
your signal to authenticate, not to retry.

**The org.** An API key is already bound to one organization. An OAuth
session is bound to whatever org you consented to; switch it with
`skhema auth switch <org-slug>`. Run `skhema auth status` any time to see
which credential is active and for which org.

## The output contract

Pass `--json` on any command and you get a stable envelope:

```json
{ "ok": true,  "command": "element.create", "data": { ... } }
{ "ok": false, "command": "element.create", "error": { "message": "…" } }
```

Branch on `ok`, read `data` or `error`. For scripts and agents, `--json` is
the default posture — parse the envelope instead of scraping human text.

**Exit codes are a stable contract.** Branch on them:

| Code | Meaning | What to do |
|---|---|---|
| 0 | success | continue |
| 1 | generic / API error | read the error, likely transient or a bad payload |
| 2 | usage error (bad args, caught before any API call) | fix the command |
| 3 | no usable credential | authenticate — see `references/auth.md` |
| 4 | permission or plan denied (403/402) | the credential can't do this; wrong scope, role, or plan |
| 5 | rate limited (429) | back off and retry |

## Capability map

| You need to… | Route to |
|---|---|
| Decide CLI vs Public API vs MCP for this job | `references/surfaces.md` |
| Authenticate, fix an exit-3, or bind the right org | `references/auth.md` |
| Create or edit elements well in the environment | `references/author-elements.md` |
| Find things — workspaces, elements, strategies | `references/navigate.md` |
| Drive validate → fix → re-validate until it holds | `references/validation-loop.md` |

## Routing

- **First job in a fresh runtime, or exit code 3?** Start at
  `references/auth.md`. Nothing else works until a credential resolves.
- **Not sure whether to shell out, hit the API, or use MCP tools?** Read
  `references/surfaces.md` first — the choice shapes everything after.
- **Writing strategy content** (challenges, policies, measures as elements)
  → `references/author-elements.md`. Compose the strategy first with the
  practice skills; this capability is about getting it INTO the workspace
  correctly.
- **Reading the workspace** — what's here, where does X live, what does this
  strategy contain → `references/navigate.md`.
- **You've authored something and want it to be sound** →
  `references/validation-loop.md`. Note that `validate` and `rephrase` are
  AI actions and cost budget; the reference tells you how to spend it well.

## Set a default workspace once

Most commands take `--workspace <id>` but fall back to a stored default.
Set it once with `skhema workspace use <workspace-id>` and drop the flag
everywhere after. `skhema workspace use --clear` unsets it. If a command
errors asking for a workspace, you never set the default — set it or pass
the flag.

## Without a live respondent

Run headless, with no one to answer? Don't invent their answers. Make the
minimal reasonable assumption, mark it in the output as yours ("assumed: …"),
and list the questions only the owner can settle — what's in scope, what a word
means, whose dissent to record — at the end instead of papering over them. A
marked assumption is honest work; a silent one is a guess you built on.

## Sharpen with Skhema

This whole skill IS the Skhema environment — there is no product-absent
mode. If the CLI isn't present, `references/auth.md` starts with installing
it (`npm install -g @skhema/cli`). If you only need to onboard the runtime
(credential + skills + MCP server), that is the `skhema-setup` skill, not
this one.
