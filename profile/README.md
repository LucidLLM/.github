# LucidLLM

**LucidLLM Memory** is an open-source, self-hosted memory layer from Lucid Nodes for applications and AI agents that need to remember facts across sessions. Your application decides what to save, who can access it, and which memories to pass to a model.

Memory runs on PostgreSQL 16 and ships with TypeScript and Python SDKs and an optional React integration.

## What you can build

- **Recall across sessions.** Save facts explicitly and retrieve them within a workspace and user scope. Keyword search works without model credentials. Optional semantic search uses local Ollama embeddings stored in PostgreSQL.
- **Trace and correct facts.** Attach evidence to memory revisions, guard edits against concurrent changes, and opt in to bounded revision history.
- **Review source withdrawal.** Preview which memories depend on an evidence ID before approving its withdrawal. Facts supported only by that evidence leave recall. Facts with independent evidence stay available.
- **Build profiles from live evidence.** Derive structured profile fields from current memories and inspect the revisions supporting each value.
- **Review cleanup before applying it.** Preview exact-duplicate consolidation and scoped retention changes before they modify stored records.

## Try source withdrawal

Run a TypeScript example that saves two synthetic facts, previews a source withdrawal, and waits for your approval. Then verify that one fact disappears from recall, the independently supported fact stays, and the derived profile reflects the change.

[Run the source withdrawal walkthrough](https://github.com/LucidLLM/memory/blob/main/docs/source-withdrawal-walkthrough.md)

## Get started

LucidLLM Memory is licensed under Apache-2.0.

- [Browse the source](https://github.com/LucidLLM/memory)
- [Set up a self-hosted instance](https://github.com/LucidLLM/memory/blob/v1.1.0/docs/getting-started.md)
- [Download the v1.1.0 SDKs and read the release notes](https://github.com/LucidLLM/memory/releases/tag/v1.1.0)
- [Contact Lucid Nodes for support](mailto:support@lucidllm.dev)
- Copyright 2026 **[Vitaly Yakovlev](https://linkedin.com/in/vityakovlev)** - the original LucidLLM Memory implementation 
- [LucidLLM website](https://lucidllm.dev)
