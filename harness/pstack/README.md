# pstack harness trees

This folder is generated from `pstack/`, `adapters/antigravity.md`, and optional `custom/` overlays. Do not edit it by hand.

- Cursor uses `pstack/` directly.
- Antigravity installs `antigravity/`.

Cursor-only directories such as `pstack/automations` are omitted. Any relative link to an omitted pstack file is rewritten to point to GitHub `main`.

After syncing `pstack/`, editing `adapters/antigravity.md`, or updating `custom/`, run `node scripts/generate-pstack-harness-trees.mjs` from the repository root and commit the result.
