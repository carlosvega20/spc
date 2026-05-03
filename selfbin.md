Project: selfbin (Rust CLI)
Core: Cognition-as-a-Container | Based on carlosvega20/spc

1. The Fractal Architecture (Recursive Peers)
selfbin is a recursive primitive where every node is both a Client and a Server.

Hierarchical Scaling: Instances form a "graph of cognition." A parent node can spawn sub-peers, which can themselves spawn sub-sub-peers, creating infinite sub-trees of specialized work.

Node-to-Node Orchestration: Every instance exposes an MCP server and acts as an MCP host.

Swarm Graphs: Supports docker-compose style swarms with built-in Mermaid rendering to visualize the cognitive tree/DAG.

2. Technical Pillars
Docker Superset: Native Docker verbs (ps, run, exec, logs, etc.) are wrapped to auto-filter by label=little-b.cognition (override with --all).

MCP Server (JSON-RPC 2.0): Standardized tool-set in four families:

Self-*: spawn, introspect, modify, status, compose.

Docker: Direct pass-through of container verbs.

Orchestration: peer_ask, peer_list, peer_broadcast.

Agentic (Claw): read_file, write_file, edit_file, bash, grep, glob.

LLM Provider Engine: Unified Provider trait for Anthropic, OpenAI, Gemini, Ollama, and native Huggenface model for in-process GGUF execution.

Self-Replication: selfbin create yourself clones its binary into a new container and validates its own lifecycle via internal introspect.

3. Usage & Logic
Installation:

curl -fsSL [https://selfbin.ai/install.sh](https://selfbin.ai/install.sh) | bash

powershell -c "irm [https://selfbin.ai/install.ps1](https://selfbin.ai/install.ps1) | iex"

Agentic Harness: Integrates the claw-code harness. A parent peer_ask triggers an autonomous loop inside the peer (e.g., "Refactor this module and don't stop until cargo test passes").

Parallelism: Use peer_broadcast to dispatch a cognitive task across the entire sub-tree simultaneously.

4. Cognitive Orchestration (React Metaphor):

Lifecycle: Containers follow spawn (mount), modify (update), and rm (unmount) hooks.

Context: Parent nodes provide a "Cognitive Context" (shared goals/keys) that recursively flows down the sub-tree.

Reconciliation: The claw harness acts as a reconciler, looping until the container's internal state (code/files) matches the parent's requested state.
