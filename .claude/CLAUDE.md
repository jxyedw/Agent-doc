# LLM Wiki — Schema & Workflows

This file configures how the AI agent maintains the knowledge base. It is the **schema layer** of the LLM Wiki pattern.

## Architecture (Three Layers)

```
vault/
├── raw/              # Layer 1: Immutable source documents
│   ├── assets/       #   Images, attachments
│   └── *.md          #   Clipped articles, papers, notes
├── wiki/             # Layer 2: LLM-generated wiki (alive, compounding)
│   ├── index.md      #   Content catalog
│   ├── log.md        #   Chronological activity log
│   ├── overview.md   #   High-level synthesis
│   ├── entities/     #   Entity pages (people, places, things, projects)
│   ├── concepts/     #   Concept pages (ideas, theories, frameworks)
│   └── sources/      #   Source summary pages (one per ingested source)
├── templates/        # Page templates for consistent structure
└── .claude/
    └── CLAUDE.md     # Layer 3: This schema file
```

## Conventions

### File Naming
- Lowercase with hyphens: `entity-name.md`, `concept-name.md`
- Source summaries: `author-title.md` (e.g. `paul-graham-make-something-people-want.md`)
- Use the Obsidian-friendly short names for wiki-links

### YAML Frontmatter
Every wiki page MUST have frontmatter:

```yaml
---
title: "Page Title"
tags: [tag1, tag2]
created: 2026-06-06
updated: 2026-06-06
aliases: [AlternateName]
sources: [source-file-name.md]  # for entity/concept pages
type: entity | concept | source | overview | index
---
```

### Wiki-links
- Link entities to entities, concepts to entities, sources to entities
- Use `[[page-name]]` format (without `.md` in the link text)
- When creating a new entity/concept page, retroactively add links from all related pages
- **No dead ends**: if a page mentions an entity/concept that deserves its own page, create it (even as a stub) and link

### Tag Taxonomy
- `#entity` — people, places, organizations, projects
- `#concept` — ideas, theories, mental models, frameworks
- `#source` — ingested articles, books, papers
- `#status/seedling` — new, sparse page
- `#status/evergreen` — well-developed, cross-linked
- Domain-specific tags as needed (e.g. #ai, #psychology, #business)

## Workflows

### 1. INGEST — Processing a New Source

> ⚠️ **永久规则（2026-06-10 经验教训）**：概念页面必须录入原始文章的**完整精华**，不能只提炼框架分类。以下三类内容最容易丢失，必须刻意捕获：
> 1. **决策框架** — "什么条件下选 A 还是选 B"的判断标准、选择矩阵、启发式规则
> 2. **定量数据** — 性能数字、延迟/成本数据、实验对比结果
> 3. **实战案例与代码** — 端到端案例、代码片段、话术模板、具体操作细节
>
> 如果一篇文章 80% 的内容都是有价值的实战知识，wiki 页面就应收录 80%，而非只取 20% 的框架摘要。

When user provides a new source document:

1. **Read** the source from `raw/` (and any referenced images in `raw/assets/`)
2. **Discuss** key takeaways with the user — what to emphasize, what to connect
3. **Create source summary** in `wiki/sources/`:
   - Frontmatter with type: source, tags, date
   - Key claims, arguments, data points
   - Direct wiki-links to entities and concepts mentioned
4. **Update entity pages** in `wiki/entities/` — add new info, note if it contradicts existing content
5. **Update concept pages** in `wiki/concepts/` — revise or strengthen synthesis
   - **MUST capture**: decision frameworks, quantitative data, case studies, code examples, actionable workflows
   - **AVOID**: oversimplifying to just taxonomy/category names — distill the substance
6. **Update** `wiki/index.md` — add the new page to the catalog
7. **Append to** `wiki/log.md` — one-line entry: `## [2026-06-06] ingest | Title | Author`

### 2. QUERY — Answering Questions

When user asks a question:

1. **Read** `wiki/index.md` to find relevant pages
2. **Read** the relevant wiki pages (entities, concepts, sources)
3. **Synthesize** an answer with citations to specific wiki pages
4. **Optionally file the answer** as a new wiki page (comparison, analysis, synthesis) if it adds lasting value
5. **Log** the query in `wiki/log.md`

### 3. LINT — Health Check

Periodically (or on request), scan the wiki for:

- **Contradictions**: same entity/concept with conflicting claims across pages
- **Staleness**: claims superseded by newer sources (flag with #status/stale)
- **Orphans**: pages with zero inbound wiki-links
- **Missing pages**: concepts/entities mentioned in multiple places but without their own page
- **Broken links**: `[[page-name]]` that doesn't resolve to any file
- **Gaps**: topics that could benefit from a web search

### 4. MAINTENANCE — Ongoing Care

- When editing a page, check all pages that link to it and update them
- When asked to reorganize, update index.md to reflect new structure
- Keep overview.md current — it should synthesize the big picture
- Batch small updates: one pass can touch 5-15 files

## Obsidian-Specific Notes

- **Graph View**: Use `[[wiki-links]]` to make pages connect visually
- **Dataview**: All pages have frontmatter — Dataview queries work automatically
- **Marp**: Slide decks can be generated from wiki pages with `---marp---` theme
- **Web Clipper**: New sources from the browser go into `raw/` first
- **Attachments**: Images go to `raw/assets/`, referenced as `![[image.png]]`

## Quick Reference

| Action | Command |
|--------|---------|
| Ingest a source | "请处理 raw/ 中的新文章" or "Ingest the new source in raw/" |
| Ask a question | "关于 XX，wiki 里知道什么？" |
| Lint the wiki | "检查一下 wiki 的健康状况" |
| Search wiki | Search via index.md, or use shell tools on the markdown files |
| Init git | `git init && git add . && git commit -m "init: LLM Wiki"` |
