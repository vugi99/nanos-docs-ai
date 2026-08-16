# nanos-docs-ai

Nanos World documentation for AI agents.

## Cloning the repository

```
git clone --recurse-submodules https://github.com/vugi99/nanos-docs-ai.git
```

The official references are tracked as git submodules under `official/`:
- `official/api/` — official API JSON schemas (https://github.com/nanos-world/api.git)
- `official/config-files/` — official configuration file templates (https://github.com/nanos-world/nanos-world-server.git)
- `official/docs/` — official Docusaurus docs source (https://github.com/nanos-world/docs.git)
- `official/native-lua-library/` — community's official Lua utilities library (https://github.com/nanos-world/native-lua-library.git)

## 🤖 AI Instructions

If you are an AI coding agent or developer working in this repository, please review the **[AI Instructions & Repository Navigation Guide](ai-instructions.md)**. It contains:
1. A complete map of files in this repository.
2. Directives on how to read and query the official API definitions inside `official/api/` without hallucinating methods.
3. Architecture summaries and key implementation patterns for Nanos World packages (Lua script structures, events, client-server authority, etc.).
