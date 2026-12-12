---
type: integration
title: Skills System
description: How Brijio skills are structured, loaded from servers/mcp/skills directories, exposed as MCP resources and a session-start prompt, and used by agents to guide browser actions.
tags: [skills, mcp, resources, prompts, agent-guidance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:10:22.612Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-9d0286f606200dfc6de654df
    resource: repo://servers/mcp/skills/navigation/SKILL.md
  - id: openwiki-source-0e2fefeaecdd03cb7671fcf2
    resource: repo://servers/mcp/skills/using-brijio/SKILL.md
  - id: openwiki-source-36c61251055ea6d2f82f0b4e
    resource: repo://servers/mcp/src/mcp-server.ts
  - id: openwiki-source-f6b088e2981f8515a4ff267b
    resource: repo://servers/mcp/src/skills.test.ts
  - id: openwiki-source-13054dea741b794a82597d0c
    resource: repo://servers/mcp/src/skills.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:10:22.612Z" }
---

# Skills System

Brijio **skills** are short markdown workflow guides that teach an agent _when_ and _how_ to use the browser tools before it acts. They are not executable code; each skill is a directory under `servers/mcp/skills/` containing a `SKILL.md` file. At MCP server startup these directories are parsed by `skills.ts` and re-exposed to MCP clients as readable resources and as a session-orientation prompt, so any MCP client (not just Brijio's own) can discover and read them.

## Skill Layout

Each skill lives in its own directory named after the skill, e.g. `servers/mcp/skills/form-filling/`. The only required file is `SKILL.md`. A `SKILL.md` may begin with optional YAML frontmatter and then markdown body:

```
---
name: form-filling
description: "Complete forms on authenticated pages..."
---

# Smart Form Filling
...
```

- `name` — skill identifier. Defaults to the **directory name** when omitted from frontmatter.
- `description` — short summary used in MCP resource/prompt listings. Defaults to the **first non-heading paragraph** of the body when omitted (whitespace-collapsed, truncated at 200 characters).
- The body is the full markdown content served to agents; the title is extracted from the **first `# H1`** heading.

Frontmatter is parsed by a small line-based YAML reader in `parseFrontmatter` that only recognizes `name` and `description` keys, strips surrounding single/double quotes from values, and ignores unknown keys. If no `---`-delimited frontmatter is present, the entire file is treated as the body. See [skills.ts](../../servers/mcp/src/skills.ts).

## Loading

[`loadSkills(skillsDir)`](../../servers/mcp/src/skills.ts) in `servers/mcp/src/skills.ts` performs discovery and parsing:

1. Reads the entries of the skills root directory and keeps only **subdirectories** (files are ignored).
2. For each subdirectory, reads `<dir>/SKILL.md`. A subdirectory without a `SKILL.md` is **skipped** (returns `null` and is filtered out).
3. Parses frontmatter, derives `name`/`title`/`description`, and keeps the markdown body as `content`.
4. Returns the parsed skills **sorted alphabetically by `name`** (`localeCompare`).

If the skills root directory does not exist or cannot be read, `loadSkills` returns an empty array rather than throwing. `resolveSkillsDir()` computes the skills root as `../skills` relative to the compiled module location (`import.meta.dirname`), so it resolves correctly next to both the TS source and the compiled JS output.

## Exposure as MCP Resources

In [`createBrijioMcpServer`](../../servers/mcp/src/mcp-server.ts), after tools and page resources are registered, the server loads the skills once and registers each one as an MCP **resource**:

```ts
const skillsDir = resolveSkillsDir();
const skills = await loadSkills(skillsDir);

for (const skill of skills) {
  const uri = skillResourceUri(skill.name); // skill://brijio/{name}
  server.registerResource(
    skill.name,
    uri,
    {
      title: skill.title,
      description: skill.description,
      mimeType: "text/markdown",
    },
    async () => ({/* contents: skill.content */}),
  );
}
```

The resource URI format is:

```
skill://brijio/{skill_name}
```

built by [`skillResourceUri(name)`](../../servers/mcp/src/skills.ts). Agents read a skill's full instructions by calling `read_resource` with this URI. Resources are served with `mimeType: text/markdown` and the body is the skill markdown without frontmatter.

## Session-Start Prompt

The server also registers a single MCP **prompt**, `brijio-context`, whose description is "Inject Brijio context: connected browsers, available skills, pitfalls." When an MCP client invokes this prompt, the handler maps each loaded skill to a `{name, title, description}` summary and passes them to [`buildContextMessage`](../../servers/mcp/src/skills.ts), which assembles a user-role message containing:

- A note that Brijio bridges to the user's real browser, and that `list_browsers` should be called to discover connected browsers.
- Multi-tab targeting guidance (`list_tabs`, passing `tabId`).
- The **Available Skills** list, each as `- **{title}** ({name}): {description}`, plus the `skill://brijio/{skill_name}` URI format instruction.
- A **Key Pitfalls** section: password fields return `browser_error`, radios cannot be unchecked, readonly/disabled inputs fail, short-lived IDs expire on page changes, never auto-submit, specify `browserInstanceId` with multiple browsers, and tab-targeting defaults to the active tab.

This prompt is the intended orientation entry point at session start.

## Agent Usage Model

The [`using-brijio`](../../servers/mcp/skills/using-brijio/SKILL.md) skill is the orientation skill agents should read at the start of every session. Its core rule is **progressive disclosure**: an agent should `read_resource` the relevant skill _before_ taking any browser action whenever there is even a small chance the skill applies, then follow its instructions; if it turns out irrelevant, move on.

The standard session flow the `using-brijio` skill prescribes is:

1. **Check connection** — call `list_browsers` first; stop and ask the user if none are connected; specify `browserInstanceId` when multiple browsers are available.
2. **Read the page** — `read_current_page(includeContent: true)` to obtain short-lived element IDs.
3. **Choose and read the right skill** — match user intent to a skill URI (table below) and `read_resource` it before acting.
4. **Act**, then re-read after any navigation or DOM mutation because element IDs are ephemeral and stale actions fail with `stale_context` / `page_navigated`.

User instructions always take precedence over skill defaults.

## Skill Catalog

Skills are loaded from the directories under `servers/mcp/skills/`. The full instructions for each live in its `SKILL.md`; the table lists when each applies. They are exposed in alphabetical order by name.

| Skill             | URI                              | When to apply                                                          |
| ----------------- | -------------------------------- | ---------------------------------------------------------------------- |
| `accessibility`   | `skill://brijio/accessibility`   | Auditing a page for accessibility issues                               |
| `comparison`      | `skill://brijio/comparison`      | Comparing two pages or browser views side by side                      |
| `data-extraction` | `skill://brijio/data-extraction` | Extracting structured data from web pages                              |
| `ecommerce`       | `skill://brijio/ecommerce`       | E-commerce checkout flows (cart, shipping, payment)                    |
| `form-filling`    | `skill://brijio/form-filling`    | Filling out web forms                                                  |
| `monitoring`      | `skill://brijio/monitoring`      | Periodic page monitoring via cron jobs                                 |
| `navigation`      | `skill://brijio/navigation`      | Navigating to a URL directly or via click-through multi-step flows     |
| `onboarding`      | `skill://brijio/onboarding`      | New account registration and profile setup                             |
| `using-brijio`    | `skill://brijio/using-brijio`    | Every session — orientation, tool reference, and skill-discovery rules |
| `web-qa`          | `skill://brijio/web-qa`          | Testing or verifying web app behavior                                  |

Reference each skill's `SKILL.md` for full workflows; do not duplicate their content here. For example, the [`navigation`](../../servers/mcp/skills/navigation/SKILL.md) skill covers both click-through navigation (click → re-read → repeat, since IDs expire after navigation) and direct `navigate_to_url` usage, plus `open_tab` for working in a second tab without disrupting the current one.

## Maintenance Rule

Per `AGENTS.md`, when tool behavior changes, the change must be kept in lockstep across the tool implementation, its tests, MCP registration in `mcp-server.ts`, **relevant skills under `servers/mcp/skills`**, the capability matrix, and relevant OpenWiki workflow pages. Because skills guide agent tool usage, a skill that documents stale tool behavior can mislead an agent into failing or unsafe actions.

## Tests

[`skills.test.ts`](../../servers/mcp/src/skills.test.ts) covers the loader and helpers with temporary directories:

- `loadSkills` returns `[]` for a missing directory; loads only subdirectories containing `SKILL.md`; ignores directories without one.
- `name` falls back to the directory name; `description` falls back to the first body paragraph; frontmatter `description` takes precedence over the body.
- Skills are returned **sorted alphabetically by name**.
- The full markdown body (without frontmatter) is preserved as `content`; empty files yield empty title/description.
- `skillResourceUri` produces `skill://brijio/{name}` (including hyphenated names).
- `parseFrontmatter` handles double/single-quoted values, ignores unknown keys, and treats non-frontmatter files as pure body.
- `extractTitle` returns the first H1 (ignoring H2+); `extractDescription` skips headings/blank lines, collapses whitespace, and truncates at 200 characters.
- `buildContextMessage` includes skill summaries, the `skill://brijio/` URI format, and the Key Pitfalls section even for an empty skill list.
- `resolveSkillsDir` resolves to a path ending in `/skills`.

## Relationships

- Skills are registered inside the same MCP server that owns the browser tools and page resources; see [MCP Server](../domains/mcp-server.md) and the [MCP Extension Flow](../architecture/mcp-extension-flow.md).
- Skill guidance complements the multi-tab workflow described in [Multi-Tab](../workflows/multi-tab.md) and the broader [Development](../workflows/development.md) workflow, where the AGENTS.md co-update rule originates.
