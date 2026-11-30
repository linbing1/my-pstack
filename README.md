# my-pstack

Personal distribution of [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack) adapted for **Google Antigravity**, with clean upstream syncing and support for private custom skill overlays.

## Structure

- [`pstack/`](./pstack/) — verbatim read-only mirror of upstream `cursor/plugins/pstack` (do not edit directly).
- [`.pstack-upstream.json`](./.pstack-upstream.json) — tracks the synced upstream commit, version, and timestamp.
- [`adapters/antigravity.md`](./adapters/antigravity.md) — harness adapter mapping Cursor tools, subagent fields, model tiers, rules, and paths to Antigravity.
- `custom/` *(optional)* — your private skills, overrides, or extra files overlaid on top of the generated plugin tree without touching `pstack/`.
- [`harness/pstack/antigravity/`](./harness/pstack/antigravity/) — generated Antigravity plugin (`plugin.json`, `.antigravity-plugin/plugin.json`, `skills/`, adapted `agents/`, `docs/harness/antigravity.md`, `docs/guide/`).
- [`scripts/`](./scripts/)
  - [`sync-pstack.mjs`](./scripts/sync-pstack.mjs) — sparse-clones `pstack/` from `cursor/plugins`, updates `.pstack-upstream.json`, and regenerates the Antigravity plugin tree.
  - [`generate-pstack-harness-trees.mjs`](./scripts/generate-pstack-harness-trees.mjs) — validates adapter coverage & links and generates `harness/pstack/antigravity/` (`--check` for CI).
  - [`install-antigravity.sh`](./scripts/install-antigravity.sh) — installs or symlinks the generated plugin into Antigravity.

## Install in Antigravity

```bash
# Recommended for local maintenance (symlinks ~/.gemini/config/plugins/pstack)
./scripts/install-antigravity.sh --symlink

# Global copy (~/.gemini/config/plugins/pstack)
./scripts/install-antigravity.sh

# Workspace-only install (<repo>/.agents/plugins/pstack)
./scripts/install-antigravity.sh --workspace /path/to/your/repo

# Or via Antigravity CLI
./scripts/install-antigravity.sh --cli
```

Start a new Antigravity session and run:
1. `/setup-pstack` — writes your per-role model tier overrides to `~/.gemini/config/rules/pstack-models.md` (with `trigger: always_on` frontmatter).
2. `/poteto-mode <your task>` — routes your task to the matching playbook and skills.

## Adding Custom Skills or Overrides

Never edit `pstack/` directly. Instead, place your additions or overrides under `custom/` mirroring the plugin layout:

```text
custom/
└── skills/
    └── my-custom-skill/
        └── SKILL.md
```

Then regenerate the plugin tree:

```bash
node scripts/generate-pstack-harness-trees.mjs
```

If installed with `--symlink`, changes take effect in your next Antigravity session immediately.

## Syncing from Upstream

Run locally at any time:

```bash
node scripts/sync-pstack.mjs
```

Or trigger the **Sync pstack from cursor/plugins** GitHub Action manually (it also runs weekly on Mondays at 02:00 UTC and opens a PR automatically when upstream updates).

Verify the generated tree is up to date (also enforced in CI):

```bash
node scripts/generate-pstack-harness-trees.mjs --check
```

## License

MIT (see [`pstack/LICENSE`](./pstack/LICENSE)).
