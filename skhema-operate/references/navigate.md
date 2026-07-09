# Find things in a workspace

Before you change or reason about a strategy, you have to locate it. This
capability is the reading half of the environment: which workspace, what's
in it, where a thing lives, and what a strategy actually contains.

## Start at the workspace

```sh
skhema workspace list                 # every workspace you can reach
skhema workspace get <workspace-id>   # one workspace's detail
skhema workspace use <workspace-id>   # set it as default; drop --workspace after
```

If you're unsure which workspace holds the thing you want, `list` first and
read the names. Everything below assumes a default is set (or you pass
`--workspace <id>`).

## The hierarchy, top to bottom

```
workspace
└── component        (Diagnosis, Method & Positioning, Portfolio, Measures, Support)
    └── element      (one typed judgment / decision / thing)
        ├── link         (element → element: addresses, supports, tracks…)
        └── resource     (files, URLs, citations backing the element)
strategy             (a committed snapshot of elements/components)
```

Learn the shape of a workspace by walking it:

```sh
skhema component list                  # the five-part structure in this workspace
skhema element list                    # CAUTION: org-corpus read — see below
skhema document list                   # workspace documents (correctly scoped)
skhema component-link list             # component-to-component relationships
```

## Search instead of scrolling

When you know roughly what you're after but not where it is, search beats
listing. It's full-text over the workspace's elements:

```sh
skhema element search "renewal churn" --limit 10
skhema element search "pricing" --workspace <id>
```

Use search to answer "have we already said this somewhere?" before authoring
a duplicate, and to find the element an id-less request refers to ("update
the onboarding challenge").

## Read one thing in full

```sh
skhema element get <element-id>        # content, type, and metadata
skhema resource list --element <id>    # what evidence is attached
```

There is no read path for element-to-element links: you can create links but
not enumerate them, so you cannot list "what connects to this element" after
the fact. Capture relationship context in the element's `reasoning` (or the
link's `notes`) at write time — you can't recover it from the links later.
Component-to-component links *do* have a read path (`skhema component-link
list`).

Reconstruct the argument, not just the parts, by reading each element's
`reasoning` and walking the five components in order (Diagnosis → Method →
Portfolio → Measures → Support). Because element links can't be enumerated, the
`reasoning` field and the component structure — not a link graph — are how you
rebuild why each element is there.

## Read a whole strategy

A strategy is a committed set of elements — the durable, shareable artifact.

```sh
skhema strategy list                   # strategies in the workspace
skhema strategy get <strategy-id>      # the strategy WITH its committed elements
```

`strategy get` is the fastest way to see "what did we actually commit to?"
as one object, versus the live, in-progress elements in the workspace.

## Get results as data

Add `--json` to any read command and parse the `{ ok, command, data }`
envelope instead of scraping the human table. For agents this is the default
posture: `data` on a `list` or `search` is an array you can iterate; `data`
on a `get` is the object. Read ids off `data`, then act.

## When a read returns nothing or the wrong org

- Empty list where you expected content → wrong workspace (check
  `skhema workspace use` / `--workspace`) or wrong org.
- Right workspace, wrong org's data → the credential is bound to another
  org. `skhema auth status`, then `skhema auth switch` (OAuth) or use the
  right key. See `references/auth.md`.

## Known platform gap: element reads are not workspace-scoped

`element list` and `element search` currently return the ORGANIZATION's
element corpus regardless of `--workspace` (first page = oldest elements,
which is usually a different workspace's set). Until fixed:

- Trust `component list` (correctly workspace-scoped; `elementCount` tells
  you what's really in each component) and `element get <id>` (reliable
  by id).
- Track the ids of anything you create; never infer a workspace's contents
  from `element list` output.
