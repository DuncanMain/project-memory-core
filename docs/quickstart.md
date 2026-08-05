---
title: Project Memory Quickstart
---

# Quickstart

Project Memory gives Codex a durable, Obsidian-compatible knowledge source for each code project. Normal use is conversational; no terminal commands are required.

## 1. Install Project Memory

Install **Project Memory** from the Codex Plugins Directory. For a local development build, open its plugin page from the local marketplace and install it there.

Start a new Codex task after installation so the skill is available.

## 2. Create a local Codex project

Create or edit a local project in Codex:

1. Add your code repository.
2. Make the code repository the **primary** folder.
3. Open **Edit project**.
4. Select **Add folder** and add your Obsidian vault as a secondary folder.

This makes both folders available to future chats in the project. Git operations and automatic repository instructions continue to use the primary code folder.

## 3. Run one-time setup

Choose one of these starter requests:

```text
Create a new Project Memory vault for this repository.
```

or:

```text
Connect my existing Obsidian vault to this repository.
```

Codex will ask only for paths or names it cannot infer safely. It will create machine-local path mappings and a minimal project landing page without reorganising an existing vault.

## 4. Enable automatic orientation

Say once:

```text
Use the attached vault automatically in future chats for this repository.
```

After you approve the repository-instruction change, Project Memory adds a portable managed block to the primary repository's `AGENTS.md`. It contains a stable project ID, not your drive paths.

Future tasks in that local project can read `Project.md` and `Current State.md` automatically, then load only relevant linked notes.

## 5. Work normally

Useful optional markers include:

```text
Decision: Use PostgreSQL for durable application state.
Constraint: Customer data must remain in the UK.
Remember: Production deployments use the release branch.
Session only: This was an inconclusive experiment.
```

When useful, finish with:

```text
Wrap up this work and propose durable updates.
```

Project Memory separates a concise work summary from proposed changes to the durable vault.

For a visual review queue, optionally install Project Memory Companion in Obsidian. The companion is not required for capture, retrieval, or portability. See [Obsidian companion](obsidian-companion.md).

Other useful requests require no terminal commands:

```text
Which decisions affect src/auth/service.ts?
Check whether our durable notes have drifted from this repository.
Refresh the project knowledge coverage map.
Check this project's knowledge health.
Enable team review conventions for this project.
Export an onboarding brief for a new contributor.
```
