# Novelist Marketplace - Claude Code Instructions

## Current status

This repository preserves the retired marketplace. See [README.md](README.md).
No active app or homepage build uses these files. Submission and publishing workflows are archived in docs/archive/workflows.

## Historical implementation

## Tech Stack

- **Repository model**: GitHub repository with PR-based submissions
- **Former automation**: GitHub Actions
- **Scripts**: Node.js + TypeScript + pnpm
- **Validation**: schema validation for manifest/registry data, ZIP structure checks
- **Testing**: Vitest for validation/build scripts
- **Data formats**: TOML, JSON, Markdown, ZIP

## Repository Shape

```text
.
├── CLAUDE.md
├── docs/
│   ├── README.md
│   ├── project-overview.md
│   ├── architecture.md
│   └── registry-spec.md
├── plugins/
│   └── <plugin-id>/
│       ├── manifest.toml
│       ├── README.md
│       └── icon.png            # optional, 128x128
├── categories.json
├── registry.json               # generated, DO NOT EDIT
├── scripts/
│   ├── validate.ts
│   ├── build-registry.ts
│   └── shared/
└── .github/
    └── PULL_REQUEST_TEMPLATE.md
```

**Note:** This repository stores metadata only — no plugin code or binary assets. Plugin ZIPs are hosted as GitHub Release assets on each plugin author's own repository.

## Core Contracts

- `plugins/<id>/manifest.toml` — plugin metadata submitted by authors
- `plugins/<id>/README.md` — plugin documentation shown to reviewers/users
- `plugins/<id>/icon.png` — plugin icon (optional, 128x128)
- `categories.json` — canonical marketplace categories (10 categories with CJK names)
- `registry.json` — generated index formerly consumed by `Novelist-app` and `Novelist-homepage`

Plugin binaries (`<plugin-id>-<version>.zip`) are hosted on each plugin author's GitHub Releases, not in this repository.

## Working Rules

- `registry.json` should be generated, not edited by hand
- Plugin IDs should be globally unique, stable, and kebab-case
- Plugin releases (on author repos) should be immutable once published
- The former CI was the authoritative gate for format validation
- Archived CI fetched and validated plugin ZIPs from authors' GitHub Releases during PR validation
- Review should focus on safety, clarity, and installability — not only schema correctness

## Commands

```bash
pnpm install
pnpm validate
pnpm build:registry
pnpm test
pnpm typecheck
```

## Former integration points

- **Previously received from authors**: plugin PR submissions
- **Previously served to Novelist-app**: `registry.json`, release ZIP download URLs
- **Previously served to Novelist-homepage**: `registry.json`, plugin metadata, docs assets
- **Durable contracts**: [Registry specification](docs/registry-spec.md) and [architecture](docs/architecture.md)

