# Awesome Agent Memory

A curated list of open source memory layers, memory servers, benchmarks and papers for giving AI agents long-term memory that you can run yourself.

A language model forgets everything once a conversation ends, and even within one conversation it can only see what fits in its context window. "Agent memory" is the software that fills this gap: it stores facts, past conversations, notes and documents outside the model, and fetches the relevant pieces back into the prompt when the agent needs them. Some memory systems are simple stores searched by meaning or keyword; others extract facts with a model, build a knowledge graph, or let the agent decide what to remember and forget. This list collects the open projects you can install and run on your own machines, together with the benchmarks and papers used to compare them. Every entry links to code or a paper, has an open licence, and has been updated recently or is a reference others build on.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are related to the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Memory layers and frameworks](#memory-layers-and-frameworks)
- [Knowledge-graph memory](#knowledge-graph-memory)
- [Memory for coding agents](#memory-for-coding-agents)
- [MCP memory servers](#mcp-memory-servers)
- [Search engines used as memory](#search-engines-used-as-memory)
- [Benchmarks](#benchmarks)
- [Research](#research)
- [Related lists](#related-lists)

## Memory layers and frameworks

- [A-MEM](https://github.com/WujiangXu/A-mem) - Code for the A-MEM paper, in which an agent organises its memories into linked notes in the style of a Zettelkasten.
- [Cognee](https://github.com/topoteretes/cognee) - Python library that turns documents and conversations into a combined knowledge graph and vector index that agents query as long-term memory.
- [EverOS](https://github.com/EverMind-AI/EverOS) - Local-first memory layer for agents that keeps memories as Markdown files owned by the user.
- [Honcho](https://github.com/plastic-labs/honcho) - Memory library and server for stateful agents that builds a model of each user and agent from their messages over time.
- [LangMem](https://github.com/langchain-ai/langmem) - LangChain library of tools and background jobs for extracting, storing and updating agent memories, designed to work with LangGraph.
- [Letta](https://github.com/letta-ai/letta) - Platform for stateful agents, formerly MemGPT, in which agents edit their own memory blocks and search an archival memory.
- [Mem0](https://github.com/mem0ai/mem0) - Memory layer that extracts facts from conversations, stores them and retrieves them for agents and applications, with a self-hosted option.
- [MemMachine](https://github.com/MemMachine/MemMachine) - Memory layer for AI agents that stores long-term memory and exposes it through SDKs, a REST API and MCP.
- [Memobase](https://github.com/memodb-io/memobase) - User profile and memory layer for AI chatbots that turns conversations into structured profiles and events, with Python and TypeScript SDKs and a self-hosted backend.
- [memorg](https://github.com/neul-labs/memorg) - Python memory layer that stores, organises and retrieves conversation context using SQLite and a USearch vector index (maintained by the list authors' affiliates).
- [Memori](https://github.com/MemoriLabs/Memori) - Model-agnostic memory layer that turns agent conversations and execution traces into queryable memory.
- [MemOS](https://github.com/MemTensor/MemOS) - Memory operating system for language models and agents that manages persistent memory with hybrid retrieval.
- [memU](https://github.com/NevaMind-AI/memU) - Memory framework for keeping a person's memory in one place and sharing it across agents.
- [Memvid](https://github.com/memvid/memvid) - Memory layer that packs an agent's memory into a single portable file instead of a database server.
- [memwell](https://github.com/Skelf-Research/memwell) - Self-hosted memory store for agents with vector, keyword and hybrid search over text behind a small HTTP API (maintained by the list authors).
- [MIRIX](https://github.com/Mirix-AI/MIRIX) - Multi-agent personal assistant with several typed memory stores that records on-screen activity and answers questions about it.
- [Redis Agent Memory Server](https://github.com/redis/agent-memory-server) - Memory server backed by Redis that provides working and long-term memory for agents over a REST API and MCP.
- [Supermemory](https://github.com/supermemoryai/supermemory) - Memory and context engine with a companion app that can be run fully locally.

## Knowledge-graph memory

- [Graphiti](https://github.com/getzep/graphiti) - Framework from the Zep team for building temporal knowledge graphs that agents update and query as memory.
- [MCP Knowledge Graph](https://github.com/shaneholloman/mcp-knowledge-graph) - MCP server that gives an assistant persistent memory in a local knowledge graph file.

## Memory for coding agents

- [Basic Memory](https://github.com/basicmachines-co/basic-memory) - Knowledge base of local Markdown files that assistants read and write through MCP, so context carries across conversations.
- [Beads](https://github.com/gastownhall/beads) - Issue tracker stored in the repository and designed as long-term memory for coding agents.
- [claude-mem](https://github.com/thedotmack/claude-mem) - Plugin that records what a coding agent does during a session and feeds relevant context back into later sessions.

## MCP memory servers

- [MCP Memory Service](https://github.com/doobidoo/mcp-memory-service) - Persistent memory server with a REST API and MCP for Claude and agent frameworks such as LangGraph and CrewAI.
- [MCP reference memory server](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) - Reference MCP server that stores entities, relations and observations in a local knowledge graph file.

## Search engines used as memory

- [Khoj](https://github.com/khoj-ai/khoj) - Self-hostable personal assistant that indexes your notes and documents and answers questions from them and the web.
- [txtai](https://github.com/neuml/txtai) - Python embeddings database and framework for semantic search and language model workflows, often used as an agent's long-term store.

## Benchmarks

- [LoCoMo](https://github.com/snap-research/locomo) - Dataset of very long multi-session conversations for evaluating long-term conversational memory (CC BY-NC 4.0, last updated 2024).
- [LongMemEval](https://github.com/xiaowu0162/LongMemEval) - Benchmark of questions about long chat histories for testing the long-term memory of chat assistants (ICLR 2025).
- [MemoryAgentBench](https://github.com/HUST-AI-HYZ/MemoryAgentBench) - Benchmark that evaluates memory in agents through incremental multi-turn interactions (ICLR 2026).

## Research

- [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110) - Paper proposing memory that an agent organises into interlinked notes.
- [Evaluating Very Long-Term Conversational Memory of LLM Agents](https://arxiv.org/abs/2402.17753) - Paper introducing the LoCoMo dataset and its evaluation tasks.
- [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) - Paper describing agents that record, reflect on and retrieve memories to plan believable behaviour.
- [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813) - Paper introducing the LongMemEval benchmark.
- [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) - Paper describing the Mem0 memory architecture and its evaluation on LoCoMo.
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) - Paper that treats the context window like main memory and pages information in and out, the basis of Letta.
- [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) - Paper describing the temporal knowledge graph behind Graphiti.

## Related lists

- [Awesome-Agent-Memory](https://github.com/TeleAI-UAGI/Awesome-Agent-Memory) - Systems, benchmarks and papers on memory for language and multimodal models.
- [Awesome-AI-Memory](https://github.com/IAAR-Shanghai/Awesome-AI-Memory) - Knowledge base on memory for language models and agents.
- [Awesome-Memory-for-Agents](https://github.com/TsinghuaC3I/Awesome-Memory-for-Agents) - Papers about memory for language agents.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Skelf-Research, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations run by the same people. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
