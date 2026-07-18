# harness.json — a manifest for AI coding-harness configuration

**Version 1 · Draft for public release · Reference implementation: [baselane](https://baselane.sh)**

Every AI coding tool reads per-repo configuration — `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`,
`.github/copilot-instructions.md`, skills, subagents, MCP servers, permissions. Today that
configuration has no manifest: nothing declares what a repo *expects* its harness to look like,
where it came from, or what version it's on. `harness.json` is that manifest — `package.json`
for your AI harness.

It is useful with **no tooling at all**: a human (or an agent) opening a repo can read one small
JSON file and know which workflow packs the repo uses, at which exact versions, resolved from
where. Tools can then build on it: install, update, drift-check, audit.

## Design rules

1. **Declarative, exact, boring.** The manifest declares *what* a target uses — exact pins only
   in v1, never ranges. Resolution and materialization are a tool's job; the manifest is data.
2. **Lives with the target.** Repo targets commit `harness.json` at the repo root, beside
   `package.json`. Machine targets keep it at `~/.baselane/harness.json`.
3. **Small core, ignorable extras.** Three required fields (`version`, `target`, `packs`).
   Everything else — registry, capabilities, materialized receipts — is optional, and a tool
   that only *reads* manifests can ignore `materialized` entirely.
4. **Never a lockfile replacement for your code.** It manifests harness config only; it does not
   describe your application's dependencies.

## The shape

Minimal valid manifest:

```json
{
  "version": 1,
  "target": { "kind": "repo", "id": "my-service" },
  "packs": { "github:acme/disciplined-workflow": "v1.4.0" }
}
```

Full shape:

```json
{
  "version": 1,
  "registry": "https://registry.example.com",
  "target": { "kind": "repo", "id": "my-service" },
  "packs": {
    "github:acme/frontend-taste": "v2.1.0",
    "@acme/security-review": "1.2.0"
  },
  "capabilities": { "wiki": { "store": "repo" } },
  "materialized": {
    "vendored": [{ "path": ".claude/skills/tdd/SKILL.md", "sha256": "…" }],
    "managedRegions": [
      { "path": "AGENTS.md", "regions": [{ "packId": "frontend-taste", "version": "v2.1.0", "sha256": "…" }] }
    ],
    "derivedCommitted": ["CLAUDE.md"],
    "resolutions": {
      "github:acme/frontend-taste": { "ref": "v2.1.0", "sha": "…", "packId": "frontend-taste" }
    },
    "capabilities": {}
  }
}
```

### Fields

| Field | Required | Meaning |
|---|---|---|
| `version` | yes | Manifest schema version. Only `1` is defined. |
| `target` | yes | What this manifest configures: `{ kind: "repo" \| "machine", id }`. Repo id is the repo name; machine id is the hostname. |
| `packs` | yes | Map of pack reference → **exact** pin. Git references (`github:owner/repo`) pin a tag/ref; registry references (`@scope/name`) pin an exact version. |
| `registry` | no | Base URL used to resolve `@scope/name` references. `null`/absent = git-only. |
| `capabilities` | no | Free-form JSON configuration for per-target capabilities (e.g. wiki, graph, system-map settings). |
| `materialized` | no | Install receipts (below). Read-only provenance; reader tools may ignore it. |

### `materialized` — receipts, not requests

Everything under `materialized` records what an installing tool actually wrote, so that drift is
detectable later:

- **`vendored`** — files copied into the target verbatim, with their `sha256` at write time.
- **`managedRegions`** — human-editable files (like `AGENTS.md`) that contain a pack-owned
  managed region. Only the region belongs to the pack; content outside it must never be
  rewritten by tooling. Each region receipt carries `packId`, `version`, `sha256`.
- **`derivedCommitted`** — files fully derived from packs and committed (e.g. a one-line
  `CLAUDE.md` adapter).
- **`resolutions`** — the exact commit `sha` each pack reference resolved to at install time.
- **`capabilities`** — receipts for centrally computed artifacts (system-map, wiki, graph):
  source sha, generation timestamp, written paths + hashes.

## Semantics for tools

- **Readers** (audit tools, dashboards, agents orienting in a repo): parse `version`, `target`,
  `packs`, `registry`. Ignore the rest. Unknown top-level fields must not be an error.
- **Writers** (installers): validate strictly, write the full shape, keep pins exact, update
  `materialized` receipts atomically with the files they describe.
- **Drift checkers**: compare on-disk hashes against `materialized` receipts; a hash mismatch
  is *developer-owned change*, to be surfaced, never silently reverted.
- The reference validator is `validateManifest` in
  [baselane](https://baselane.sh) (`packages/packs/src/manifest.ts`): normalizing, throwing,
  never mutating. A JSON Schema mirroring it lives at
  [`harness.schema.json`](./harness.schema.json) (`$id: https://baselane.sh/harness.schema.json`).

## Examples

All examples live in [`examples/`](./examples) and validate against
[`harness.schema.json`](./harness.schema.json). Each starts with
`"$schema": "https://baselane.sh/harness.schema.json"`, which gives you
validation and autocomplete in any JSON-Schema-aware editor (VS Code, JetBrains)
with zero tooling installed.

| Example | Shows |
|---|---|
| [`minimal.json`](./examples/minimal.json) | The smallest valid manifest: one repo, one git-pinned pack. |
| [`git-only.json`](./examples/git-only.json) | No registry at all — packs resolved straight from GitHub tags/refs (e.g. a personal side project pinning a public skills repo). |
| [`frontend-service.json`](./examples/frontend-service.json) | A team repo layering an org-wide baseline pack with role-specific packs from a private registry. |
| [`machine.json`](./examples/machine.json) | A `machine` target — a developer laptop's global harness (`~/.baselane/harness.json`), materializing into `~/.claude/`. |
| [`security-hardened.json`](./examples/security-hardened.json) | The full shape in real use: security pack + org baseline, vendored skills with hashes, managed regions in `AGENTS.md`, resolution receipts, and a centrally-generated system map. |
| [`full.json`](./examples/full.json) | Every field populated once — the reference for writers. |

## Compatibility promise

- `version: 1` manifests will validate forever against v1 tooling.
- New optional fields may be added; required fields will not change within v1.
- Breaking changes require `version: 2` — and a written migration.

## Relationship to AGENTS.md

`AGENTS.md` is the prose: the conventions an agent reads. `harness.json` is the manifest: where
that prose (and the rest of the harness — skills, rules, subagents, permissions) came from, at
which version, and what owns which region of it. They are companions, not competitors — a repo
with both has a harness that is readable *and* reproducible.

## Governance

The spec is versioned in the open; changes are proposed as issues/RFCs on the spec repository.
v1 is intentionally small — the bar for adding a field is that at least one real tool needs to
read or write it.
