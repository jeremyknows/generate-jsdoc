# generate-jsdoc

Add inline JSDoc comments and module-level architecture docs to TypeScript and JavaScript projects. Auto-discovers project structure, spawns parallel agents per module, creates JSDoc on all exports and `docs/architecture/*.md` files with mermaid diagrams.

- Works with **TypeScript and JavaScript** projects (Next.js, React, Express, NestJS, plain Node, etc.)
- Spawns parallel subagents for large codebases (one per module)
- Respects existing JSDoc — only adds or updates, never overwrites accurate documentation
- Creates per-module architecture docs with mermaid diagrams and API summary tables
- Merges results into a master module index with cross-references

## Install

### Claude Code

```bash
git clone https://github.com/jeremyknows/generate-jsdoc.git ~/.claude/skills/generate-jsdoc
```

### OpenClaw

```bash
cd ~/.openclaw/skills
git clone https://github.com/jeremyknows/generate-jsdoc.git
```

### Other Agents (Cursor, Windsurf, etc.)

Clone the repo and point your agent's skill loader at the `SKILL.md` file:

```bash
git clone https://github.com/jeremyknows/generate-jsdoc.git ~/generate-jsdoc
```

## Usage

### Natural Language

Just tell Claude what you need:

- "Add JSDoc to this project"
- "Document my TypeScript code"
- "Generate inline docs for this codebase"
- "I need module architecture docs"

### CLI Command

```bash
/generate-jsdoc
```

## What It Generates

| Output | Location | Description |
|--------|----------|-------------|
| Inline JSDoc | Source files (`.ts`, `.tsx`, `.js`, `.jsx`) | `@param`, `@returns`, `@example`, `@throws`, `@see` on all exports |
| Module architecture docs | `docs/architecture/{module}.md` | Per-module: purpose, patterns, mermaid diagram, API summary table, gotchas |
| Module index | `docs/architecture/INDEX.md` | Master index with overview, module table, and cross-module data flow diagram |

## How It Works

1. **Discover** — Reads `package.json`, `tsconfig.json`, and `CLAUDE.md` to understand the project
2. **Group** — Identifies 3-6 logical modules from the directory structure
3. **Parallel agents** — Spawns one agent per module to add JSDoc and write architecture docs
4. **Merge** — Creates master index, adds cross-references between modules, verifies mermaid syntax
5. **Report** — Lists what was documented, leaves changes for user review (never commits)

## Coexistence with update-docs

| Scenario | Use |
|----------|-----|
| TypeScript/JavaScript project needing inline JSDoc | `generate-jsdoc` |
| Any project needing CLAUDE.md, README, codebase map | `update-docs` |
| TypeScript project needing both | Run both — `generate-jsdoc` for JSDoc, `update-docs` for architecture |

`generate-jsdoc` creates inline JSDoc comments and per-module architecture docs in `docs/architecture/`.
`update-docs` creates standalone project-level docs: `CLAUDE.md`, `docs/CODEBASE_MAP.md`, `README.md`.

They complement each other without overlap.

## Limitations

- **TypeScript and JavaScript only** — Does not support other languages. For language-agnostic documentation, use `update-docs`.
- **No token counting** — Unlike `update-docs`, this skill does not pre-scan for token counts. Very large modules may exceed agent context limits.
- **Requires `package.json`** — Uses it to detect project type and framework. Plain `.js` scripts without a package manifest may not be fully detected.
- **Architecture docs are secondary** — The primary output is inline JSDoc. The `docs/architecture/` files are a useful byproduct but not as comprehensive as `update-docs`' CODEBASE_MAP.md.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| No JSDoc added to a file | File has no exports | Only exported symbols get JSDoc |
| Agent skipped a module | Module had fewer than 3 files and was merged | Check the parent module's architecture doc |
| Mermaid diagrams don't render | Node IDs contain special characters | File an issue — the sanity check should catch this |
| Existing JSDoc was overwritten | Agent didn't detect existing docs | File an issue — respecting existing JSDoc is a core rule |

## File Structure

```
generate-jsdoc/
├── SKILL.md                  # Main skill — orchestration instructions
├── README.md                 # This file
├── LICENSE.txt               # MIT
├── .gitignore
└── references/
    └── jsdoc-conventions.md  # JSDoc style guide with TypeScript examples
```

## License

MIT — see [LICENSE.txt](LICENSE.txt)
