---
name: cortical synapse
description: The "Synapse" project — the central nervous system connecting the sysadmin tools (limbic) to the reasoning engine (cortex) via IRC.
type: project
---

# Cortical Synapse

The central orchestration project that turns individual sysadmin scripts and databases into a reasoning entity.

## Vision
To create a "Digital Twin" of the sysadmin universe. Users interact with the fleet via IRC, using the Cortex (LLM + FANN) to reason about the state of the fleet and trigger the Limbic/Metabolic functions (Perl scripts, zone files, etc.).

## Architecture

| Biological Layer | Project Component | Technical Implementation |
| :--- | :--- | :--- |
| **Metabolic / Limbic** | **The "Muscles & Reflexes"** | `~/source`, `~/dailos`, `~/archive`. The Perl scripts and config files. |
| **Memory** | **The "Hippocampus"** | **PostgreSQL** (fleet state) + **Vector Embeddings** (code/docs) via `pgvector`. |
| **Cortex** | **The "Prefrontal Cortex"** | **The Reasoning Engine** (LLM + FANN) that parses intent and selects tools. |
| **Senses / Voice** | **The "Interface"** | **IRC**. The communication medium for user input and bot output. |

## Core Components

- **MCP (Model Context Protocol)**: Uses `Charleigh::MCP` to turn `~/dailos/bin/` into an LLM-readable toolset.
- **Vector Search**: Querying the `pgvector` embeddings in the `fleet` database to find relevant code/knowledge.
- **IRC Interface**: The bridge between the user and the reasoning loop.

## Status
- [x] Project initialized
- [ ] Tool registry (MCP) mapping
- [ ] Vector search integration
- [ ] IRC bot loop implementation
