# nanos-docs-ai

Nanos World documentation for AI agents.

## Cloning the repository

```
git clone --recurse-submodules https://github.com/vugi99/nanos-docs-ai.git
```

The references and changelogs are tracked as git submodules:
- `official/api/` — official API JSON schemas (https://github.com/nanos-world/api.git)
- `official/config-files/` — official configuration file templates (https://github.com/nanos-world/nanos-world-server.git)
- `official/docs/` — official Docusaurus docs source (https://github.com/nanos-world/docs.git)
- `official/native-lua-library/` — community's official Lua utilities library (https://github.com/nanos-world/native-lua-library.git)
- `changelogs/` — archived and indexed game changelogs (https://github.com/vugi99/nanos-changelog.git)

## 📜 Changelogs

Historical game release notes and updates are archived in [`changelogs/`](changelogs/):
- **[Changelog Map & Index](changelogs/CHANGELOG_MAP.md)**: Browse all releases organized by version series with release dates and highlights.
- Individual release notes are stored in [`changelogs/changelogs/`](changelogs/changelogs/).

## 🤖 AI Instructions

If you are an AI coding agent or developer working in this repository, please review the **[AI Instructions & Repository Navigation Guide](ai-instructions.md)**. It contains:
1. A complete map of files in this repository.
2. Directives on how to read and query the official API definitions inside `official/api/` without hallucinating methods.
3. Architecture summaries and key implementation patterns for Nanos World packages (Lua script structures, events, client-server authority, etc.).
