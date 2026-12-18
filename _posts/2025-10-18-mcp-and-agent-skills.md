---
layout:     post
title:      "MCP and agent skills: the two halves of an agent's toolbox"
author:     Francisco José Rodríguez Rubio
summary:    Model Context Protocol gives agents live capabilities; skills give them reusable procedures. How the two compose, and the lessons I learned running both locally.
categories: ai
tags:
- mcp
- skills
- agents
- opencode
---

## TL;DR

- **MCP** = what the agent can *reach* (live capabilities). **Skills** = how the agent should *do* a job (reusable procedure).
- They compose: a skill calls MCP tools, and permissions must agree across both halves.
- The lesson that bites everyone: **lazy-load MCP servers** — never block the handshake.

## The problem

An agent with only a chat loop can talk but can't *do*. Real work needs capabilities (a database, an API, a memory store) and procedures (how to review a PR, how to ship a release). There are two standard ways to add them, and they solve different halves:

- **MCP** = what the agent can **reach** (live capabilities).
- **Skills** = how the agent should **do** a job (reusable procedure).

![MCP + skills architecture](/images/mcp-skills.svg)

## MCP vs skills: which half you are missing

| | MCP | Skills |
|---|---|---|
| Gives you | Live capabilities (tools, resources) | Reusable procedures |
| Format | JSON-RPC server, stdio/HTTP | Folder + `SKILL.md` |
| Loaded when | At handshake (or lazily) | On task match |
| Versioned in git | Config file | Yes, canonical folder |
| Fails when | Handshake blocks / permissions disagree | Description too long to match |

## MCP: standardized capabilities

The Model Context Protocol is a JSON-RPC 2.0 contract between an agent **host** and **servers**. A server exposes three primitives:

- **Tools** — actions the agent can call (query a DB, run a search, write a file).
- **Resources** — data the agent can read (documents, schemas, snapshots).
- **Prompts** — reusable templates the host can offer.

Transports are stdio or HTTP/SSE. Minimal config shape:

```json
{
  "mcp": {
    "memory": {
      "type": "local",
      "command": ["python3", "memory_server.py"],
      "enabled": true
    }
  }
}
```

The key operational lesson (learned the hard way): **lazy-load servers**. Auto-starting everything at launch is a trap — in my stack, ChromaDB + torch take ~40s to load, and if they run before the MCP handshake the client cuts off. Lazy-init on first call fixes it.

What I actually run:

| MCP server | Gives the agent |
|---|---|
| Memory (ChromaDB + sentence-transformers) | Long-term RAG across sessions |
| Healthcare (PubMed, OpenFDA, ClinicalTrials, ICD-10) | Medical research tools |
| Agent-factory bridge | Read-only access to saved subagents |

Each agent gets **different permissions** — a researcher can webfetch but not bash; a coder can edit. Governance is per-agent, not global.

## Skills: procedures you version

Anthropic launched Agent Skills on **16 October 2025**: folders of instructions, scripts and resources that a model loads only when relevant. A skill is a folder with a `SKILL.md`: frontmatter (name, description, permissions) plus the procedure. The important design is **progressive disclosure**:

1. **Metadata** (name + one-line description) is always loaded — cheap, so the agent can decide whether a skill matches.
2. **Body** (the full instructions) loads only when a task matches.
3. **References / scripts** load on demand — the heavy parts stay out of context until needed.

Why this beats pasted prompts: a skill is **versioned in git**, testable, and shareable. A prompt pasted into a config file is none of those. My skills live in one canonical folder (`agents/skills/<name>/SKILL.md`) tracked by a lock file, with a symlink the runtime loads from.

Examples I use: `f-newsai` (weekly local-model digest), `pr-reviewer` (GitHub PR review via `gh`), `docker-expert`, `skill-creator` (meta: builds and evaluates skills).

## How they compose

- A **skill** is a procedure that can **call MCP tools**. `pr-reviewer` uses the `gh` CLI; `f-newsai` uses web search and the Hugging Face API.
- **Memory MCP stores** knowledge; a **skill retrieves and applies** it. The memory layer decides routing (high-risk keywords → planner agent), the skill executes the job.
- Permissions bind both: an agent's MCP allow-list and its skill permissions must agree, or the procedure fails mid-way.

## Practical checklist

1. Lazy-load MCP servers; never block the handshake.
2. One skill per job; keep descriptions short so matching is cheap.
3. Permissions per agent, and make skill + MCP permissions consistent.
4. Version everything in git — skills and config, not ad-hoc prompts.
5. Verify with a deterministic check (test/lint) before calling a skill's job "done".

If you build agent systems, the MCP-vs-skill split is the cleanest way I've found to keep capabilities and procedures from tangling. My server configs and skills are public on [GitHub](https://github.com/franitel).
