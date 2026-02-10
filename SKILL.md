---
name: generate-jsdoc
description: |
  Use when: (1) user says "add JSDoc", "document my TypeScript", or "/generate-jsdoc",
  (2) user asks for inline documentation on a TypeScript or JavaScript project,
  (3) user wants module-level architecture docs for a TS/JS codebase,
  (4) user says "generate docs for my code" in a TypeScript or JavaScript project.
  TypeScript and JavaScript projects only. For language-agnostic CLAUDE.md, README,
  or codebase maps, use update-docs instead.
license: MIT
metadata:
  author: jeremyknows
  version: "1.0.0"
---

# generate-jsdoc: Parallel JSDoc & Module Architecture Generation

Add inline JSDoc comments and module-level architecture docs to any TypeScript or
JavaScript project. Auto-discovers project structure, groups source files into logical
modules, spawns parallel agents (one per module), then merges results into a master
architecture index with mermaid diagrams.

---

## Step 1: Discover Project Structure

The project root is the current working directory unless the user specifies a different path.

Read these files from the project root to understand the codebase:

### 1a. Package manifest

Read `package.json` to determine:
- Project name and description
- Framework (Next.js, React, Express, Fastify, NestJS, plain Node, etc.)
- Key dependencies that shape documentation (e.g., Supabase, Prisma, tRPC)

### 1b. TypeScript configuration

Read `tsconfig.json` to determine:
- Source root (`rootDir`, `baseUrl`, `paths`)
- Whether `src/` or project root is the source directory

### 1c. Project conventions

If `CLAUDE.md` exists in the project root, read it for:
- Project-specific terminology
- Architecture decisions already documented
- Naming conventions or patterns to follow

### 1d. Source directory scan

Using the source root identified above, scan for top-level directories:
- Use Glob to list first-level directories: `{sourceRoot}/*/`
- Then second-level if needed: `{sourceRoot}/*/*/`
- Note directory names and rough file counts per directory
- Identify the primary language (.ts, .tsx, .js, .jsx)

### 1e. Existing documentation

Check for existing docs:
- `docs/` or `docs/architecture/` — if architecture docs exist, read one to learn the existing style
- Any `*.md` files in the project root beyond README

---

## Step 2: Identify Modules

Group the discovered directories into logical modules. Target **3-6 modules** total.

### Grouping guidelines

Common module groupings (adapt to actual project structure — these are examples, not requirements):

| Pattern | Typical grouping |
|---------|-----------------|
| Next.js App Router | `app/` routes, `components/`, `lib/`, `hooks/`, `api/` |
| React SPA | `components/`, `hooks/`, `services/`, `utils/`, `pages/` |
| Express/Fastify API | `routes/`, `controllers/`, `middleware/`, `models/`, `utils/` |
| Monorepo package | `packages/{name}/src/` treated as its own module |
| Scripts/CLI | `scripts/` or `bin/` as a standalone module |

### Merge small directories

If a directory has fewer than 3 source files, merge it into the nearest logical parent module rather than giving it its own agent. For example:
- `src/types/` (2 files) → merge into `lib` module
- `src/middleware/` (1 file) → merge into `api` or `routes` module
- `src/config/` (1 file) → merge into `lib` module

### Output of this step

A list of modules, each with:
- Module name (lowercase, kebab-case)
- Directories included
- Approximate file count

---

## Step 3: Load Style Reference

Determine which documentation style to follow:

### If existing architecture docs found (Step 1e)

Read one existing architecture doc and extract conventions:
- Heading structure and depth
- Mermaid diagram style (flowchart direction, subgraph usage, arrow annotations)
- Table formatting
- Level of technical detail
- Tone

Use these conventions for all generated docs.

### If no existing docs

Load `references/jsdoc-conventions.md` from this skill's directory (the directory containing this SKILL.md) for JSDoc style guidance. For architecture docs, use these defaults:
- H1 = module name, H2 = major sections, H3 = subsections
- Mermaid diagrams use `flowchart TB` with descriptive arrow labels
- Tables for API summaries (function/component name, purpose, key params)
- Clear, direct language written for developers

---

## Step 4: Spawn Parallel Agents

Use the **Task** tool with `subagent_type: "general-purpose"` to spawn one agent per module. These agents need full tool access (Read, Edit, Write) to add inline JSDoc and create architecture docs. **All agents must be spawned in a single message** (parallel Tool calls).

### Agent prompt template

Each agent receives a prompt built from this template. Fill in the bracketed values per module:

```
Document the [{MODULE_NAME}] module in [{PROJECT_ROOT}].

FILES TO DOCUMENT:
{LIST_OF_FILE_PATHS}

---

INLINE JSDOC INSTRUCTIONS:

For each .ts/.tsx/.js/.jsx file in this module:
- Add JSDoc to every EXPORTED function, class, component, hook, type, interface, and constant
- Use @param with description for each parameter
- Use @returns with description of what is returned
- Add @example showing basic usage for non-obvious functions
- For React components: document with a one-line summary, then document the Props interface
- For hooks: explain what data they provide and where it comes from
- For API routes/handlers: document request/response shape and HTTP method
- Add @throws only when the function explicitly throws
- Add @see for cross-references to related functions in other modules
- CRITICAL: RESPECT existing JSDoc — update only if incomplete or inaccurate, never overwrite accurate documentation

JSDOC STYLE:
{Paste the full contents of references/jsdoc-conventions.md here, or the extracted conventions from existing docs if found in Step 3}

---

ARCHITECTURE DOC INSTRUCTIONS:

Create docs/architecture/{MODULE_NAME}.md with:
1. Module title and one-paragraph purpose
2. Key patterns section — how code in this module is organized and why
3. Mermaid diagram showing internal structure (component tree, data flow, or dependency graph — whichever fits best)
4. Public API summary table:
   - For components: component name | purpose | key props | used by
   - For hooks: hook name | purpose | return type | data source
   - For lib/utils: function name | purpose | params | returns
   - For routes/API: endpoint | method | purpose | request/response shape
   - For scripts: script name | purpose | frequency | key dependencies
5. Important implementation details or gotchas
6. Leave a placeholder comment <!-- CROSS_REFS --> at the bottom (will be filled in Step 5)

{If existing architecture docs were found in Step 3, paste the extracted style conventions here. Otherwise omit this section.}

---

REPORT:

When done, report:
- Total files processed
- Total functions/components/hooks documented (new JSDoc added)
- Total existing JSDoc left unchanged
- Any files skipped and why
```

### Agent count limits

- Maximum: 6 agents (beyond this, merge modules until you're at 6)
- If the project has only 1 logical module, spawn 1 agent

---

## Step 5: Merge and Cross-Reference

After all agents complete, perform these coordinator tasks yourself (not as subtasks):

### 5a. Create module architecture index

Create `docs/architecture/INDEX.md`:

~~~markdown
# {PROJECT_NAME} — Module Architecture

**Generated:** {YYYY-MM-DD}

## Overview

{2-3 paragraph summary synthesized from all module docs. Describe what the system does,
how data flows through it, and the key architectural patterns. Write for someone new to
the codebase.}

## Modules

| Module | Description | Docs |
|--------|-------------|------|
| {name} | {one-line description} | [View]({name}.md) |
| ... | ... | ... |

## Cross-Module Data Flow

```mermaid
flowchart TB
    {diagram showing how data/control flows between ALL modules}
```
~~~

### 5b. Add cross-references

Replace the `<!-- CROSS_REFS -->` placeholder in each module doc with a "Related Modules" section:

~~~markdown
## Related Modules

- **[{other_module}]({other_module}.md)** — {one-line description of relationship}
~~~

Only add references where modules actually interact (shared types, function calls, data flow).

### 5c. Verify mermaid syntax

For every mermaid code block in every generated doc:
- Ensure valid flowchart/graph syntax
- Ensure node IDs use only alphanumeric characters and underscores
- Ensure arrow labels use pipe delimiters: `-->|label text|`

---

## Step 6: Report Results

Display a summary in this format:

```
Documentation generated!

Inline JSDoc:
  {module_name}: {n} exports documented across {m} files
  ...

Architecture docs created:
  docs/architecture/{module_name}.md
  ...
  docs/architecture/INDEX.md (module index)

Review the changes and commit when ready.
```

---

## Rules

1. **Auto-discover everything.** Never hardcode project paths, module names, or directory structures. Everything comes from reading the project.
2. **Respect existing JSDoc.** If a function already has accurate JSDoc, leave it alone. Update only if incomplete, inaccurate, or missing.
3. **Do NOT commit.** Leave all changes for user review.
4. **Do NOT add dependencies.** This skill only reads source files and writes documentation.
5. **Use mermaid diagrams** in every architecture doc — at minimum one per module doc plus one cross-module diagram in the index.
6. **TypeScript-aware JSDoc.** Complement the type system, don't duplicate it. Focus on explaining *what* and *why*, not restating type signatures.
7. **Adapt to the project.** If the project uses a pattern not covered here (monorepo, custom framework, unusual structure), adapt the approach. These instructions are guidelines, not rigid rules.
8. **Existing style wins.** If the project already has architecture docs with an established style, match that style exactly rather than imposing a new one.
