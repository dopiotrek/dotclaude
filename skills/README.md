# Skills

Reusable procedures Claude Code can run. Each skill is a directory with a
`SKILL.md` (frontmatter + instructions) and optional `references/` and
`scripts/`. `install.sh` symlinks this whole directory to `~/.claude/skills/`,
so these are **user-level** skills available in every project.

## How a skill is invoked

- **By command:** type `/<directory-name>` (e.g. `/ship`). The command
  is the **directory** name, not the `name` field — keep them the same to avoid
  confusion.
- **Automatically:** Claude reads each skill's `description` every turn and loads
  the body when it matches your prompt. Add a `paths` glob to auto-trigger only
  when working with matching files.

Unlike agents (which run in their own context), a skill's body loads into the
current conversation when it runs.

## Frontmatter

| Property                   | Required | Purpose                                                               |
| -------------------------- | -------- | --------------------------------------------------------------------- |
| `name`                     | yes      | Listing label. Keep equal to the directory name.                      |
| `description`              | yes      | When Claude should auto-load it; trigger phrases.                     |
| `paths`                    | no       | Glob(s) that scope auto-activation to matching files.                 |
| `allowed-tools`            | no       | Tools pre-approved while the skill is active.                         |
| `disable-model-invocation` | no       | `true` = only you can run it (`/name`), never auto-loaded.            |
| `user-invocable`           | no       | `false` = hidden from the `/` menu; Claude-only background knowledge. |

## Installed skills

Grouped for orientation; run `/` in Claude Code for the live list.

**Stack & dev**

- `supabase` — any Supabase task: Database, Auth, Edge Functions, Realtime, Storage, RLS, CLI/MCP, `supabase-js` / `@supabase/ssr`. (official, from supabase/agent-skills)
- `supabase-postgres-best-practices` — Postgres performance & schema optimization rules from Supabase. (official)
- `superforms-reference` — sveltekit-superforms + Zod patterns (scoped to Svelte/TS files).
- `svelte-component-architecture` — component decomposition for SvelteKit / Svelte 5.
- `shadcn` — React shadcn/ui: CLI, components, registries, presets. Not for Svelte repos. (official, from shadcn/ui)
- `migrate-radix-to-base` — move a React shadcn project from Radix UI to Base UI. (official, ships with `shadcn`)
- `test-audit` — value gate for new tests; audit and prune low-value, duplicate, or implementation-coupled tests. (adapted from openclaw)
- `turborepo` — Turborepo monorepo build/pipeline/caching guidance.
- `frontend-design` — "Technical Swiss" UI constraints. Manual only (`/frontend-design`).
- `awwwards-hero` — award-tier hero sections from reference images; hero only.
- `awwwards-sections` — below-the-fold landing sections (features, pricing, proof, FAQ, footer); companion to `awwwards-hero`.
- `awwwards-motion` — award-tier animation: easing, scroll choreography, micro-interactions, reduced-motion.
- `uiverify` — verify pixel-level UI changes with computed-style measurements instead of screenshot judgment.
- `shaders` — WebGPU effects with the `shaders` npm library (Svelte included); only fires in projects that use it or when the library is named. (official, from shader-effects-inc/shaders; trigger narrowed)
- `security-audit` — security guidance by default; full multi-agent codebase audit with verified findings only when asked. Reports go to `~/security-audit-skill/<repo>/`. (official, from cloudflare/security-audit-skill)

**SEO & growth**

- `ai-seo` — optimize content to be cited by AI search (AEO / GEO / LLMO).
- `seo-audit` — technical and on-page SEO audit.
- `programmatic-seo` — generate SEO pages at scale from templates + data.
- `find-keywords` — keyword research, difficulty, intent, prioritization. Manual only.
- `free-tool-strategy` — plan/evaluate/build free tools for lead gen.
- `google-search-console` — analyze GSC data and search performance.
- `web-design-guidelines` — review UI against Web Interface Guidelines.

**Writing & content**

- `deep-dive-burst` — copilot for learning-in-public company deep dives.
- `writing-linkedin-posts` — author engaging LinkedIn posts.
- `twitter-algorithm-optimizer` — optimize tweets for reach.
- `session-mining` — mine session history into content ideas.

**Workflow**

- `agent-handoff` — write a handoff doc so the next agent can continue.
- `ship` — commit, push, deploy with the project's own command, then check the live site.
- `tutor` — rigorous tutor that checks you understand before ending.

**Video**

- `hyperframes` — router for HyperFrames video work (HTML-based compositions rendered to MP4); installs a specialized workflow on demand. Helpers: `hyperframes-*`, `media-use`. (official, from heygen-com/hyperframes; update with `npx hyperframes skills update`)

## Create your own

```
skills/<skill-name>/
├── SKILL.md          # frontmatter + instructions
├── references/       # optional supporting docs
└── scripts/          # optional helper scripts
```

```markdown
---
name: my-skill
description: Use when [scenario]. Triggers on [phrases].
# paths: ["src/**/*.ts"]        # optional: scope auto-activation
# disable-model-invocation: true  # optional: manual-only
---

# My Skill

What it does, the workflow, and examples.
```

Keep one skill single-purpose, give it a specific `description` (that's what
makes auto-activation reliable), and put long reference material in
`references/` so it only loads when the skill runs.

### Writing for Claude 5-generation models

A skill's job is to encode **opinions and procedures the model can't infer** —
how we do it here, which library we settled on, the step that's easy to skip.
General best practice is already in the model; writing it down again just costs
context.

- **Stay lightweight.** Constrain hard only where being wrong is expensive
  (destructive operations, security, a convention that breaks the build).
  Everywhere else, state the preference and let the model use judgment
- **Split long skills.** Keep `SKILL.md` to the decision path and push detail
  into `references/` — the model loads a reference when it needs it. A
  400-line `SKILL.md` pays its full cost every time the skill triggers
- **Design over examples.** Before adding a third example to pin down usage,
  check whether clearer naming or a more explicit step ordering does the same
  job in fewer tokens
- **Don't add verification steps.** These models check their own work. A skill
  that appends "now verify your changes" causes redundant passes. Point at an
  external signal instead — a command to run, a test that must go green
- **Say how long the output should be.** Skills that produce documents get long
  documents unless they calibrate length to substance

## Manual only

These set `disable-model-invocation: true`. They cost nothing in the skill
listing and run only when you type the command: `/thermo-nuclear-code-review`,
`/find-keywords`, `/oklch-skill`, `/frontend-design`, `/review-animations`.

`ai-sdk` lives in `factory/skills/`. A repo that uses the AI SDK opts in through
`.claude/factory-sync.json`.
