# AgentOS · Google AI Hackathon on Devpost

[![M8ven Verified](https://m8ven.ai/badge/mcp/ash1971-sys/devpost_agentos?variant=verified)](https://m8ven.ai/mcp/ash1971-sys/devpost_agentos?s=readme)

AgentOS turns a plain-language request into a sequence of tasks. It connects agents to tools through the Model Context Protocol (MCP) and pauses for human approval before sensitive actions.

[Architecture](docs/architecture.md) · [Environment setup](docs/environment-setup.md) · [Repository map](docs/STRUCTURE.md)

## How a request runs

1. **Plan** — Google ADK turns the request into a graph of tasks, recording which steps depend on others.
2. **Connect tools** — AgentOS reads OpenAPI specifications and exposes the available operations through MCP.
3. **Check permissions** — Role and tool rules determine which operations need approval.
4. **Recover** — A recovery agent inspects failed calls and can correct malformed inputs before retrying.

## Infrastructure

Cloud Run hosts the services. Pub/Sub carries events, and Firestore stores vector memory built with Google GenAI embeddings. Terraform defines the cloud infrastructure.

## Getting started

Review the [environment guide](docs/environment-setup.md) for configuration and the [architecture guide](docs/architecture.md) for the API boundaries, storage and service accounts.
