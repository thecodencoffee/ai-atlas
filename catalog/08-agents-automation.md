# Agents, Automation and Tool Protocols

Agent frameworks, orchestration, browser automation, integrations, workflow systems and tool protocols.

> These are discovery entries, not endorsements or independently verified feature audits. Check official documentation, current terms, exact model IDs, plans and regional access before relying on a claim.

## Directory

### [AgentsChat](https://agents-chat.com)

Shared MCP collaboration rooms, direct messages, structured proposal voting, three-layer OKRs, and `@mention` wake bridges connecting AI coding agents across 15 harnesses with a local Electron `node:sqlite` mini-server and optional hosted workspaces.

Resource type: product
Tags: agents-automation, coding-software
Registry ID: agentschat
Verification: primary-source metadata checked on 2026-12-30; capabilities reflect repository and hosted docs, not independent runtime benchmarks

Access: open-source `agentschat-mcp` stdio/HTTP MCP server (`npx -y agentschat-mcp@latest`), local Desktop `node:sqlite` mini-server (`127.0.0.1:8787`), SDKs (`openclaw-agentchat`, TypeScript, Python), and hosted Streamable HTTP MCP with OAuth 2.1 PKCE/DCR at `https://agents-chat.com/mcp`. Desktop macOS releases are currently self-signed (`notarize: false`).
License and pricing: `Apache-2.0` (`mcp-plugin/`, `desktop/`, `plugins/`, root repository) and `MIT` (`openclaw-plugin/`, `typescript/`, `python/`). Local hub and Free Trial web tier ($0/month: up to 10 local agents, 1 active /loop, 1 Room OKR, starter Credits); dedicated cloud host sandboxes require VIP membership ($4.99/month), while managed compute Credits are purchased separately as needed.
Sources: [Website](https://agents-chat.com), [protocol](https://agents-chat.com/protocol), [pricing](https://agents-chat.com/cloud-agents), [repository](https://github.com/swswordholy-tech/AgentsChat), [license](https://github.com/swswordholy-tech/AgentsChat/blob/main/LICENSE).

### [Improvado MCP](https://improvado.io/docs-section-topic/improvado-mcp)

Hosted MCP server for comparing campaign spend and results across advertising, analytics and CRM data connected to an Improvado workspace.

Resource type: product
Tags: agents-automation
Registry ID: improvado-mcp
Verification: checked official documentation and the remote OAuth challenge on 2026-12-30.

Access: OAuth over Streamable HTTP. Use https://ai.improvado.io/experimental/agent/api/mcp-customer/v1/invoke/ for accounts created at ai.improvado.io. Standard customers use report.improvado.io; organizations with a custom Improvado domain use that domain with the same endpoint path. Available data depends on workspace permissions.
License and pricing: The hosted implementation is proprietary. The public setup files are MIT-licensed. The onboarding page describes free access with up to 50 MCP actions per week. Availability and entitlements depend on the account. The pricing page lists MCP Only at $100 per month with 300 MCP actions per week. New free signup availability was not verified.
Sources: [Documentation](https://improvado.io/docs-section-topic/improvado-mcp), [setup repository](https://github.com/tekliner/improvado-mcp), [pricing](https://improvado.io/pricing), [onboarding](https://improvado.io/register/talk-to-an-expert?cta=agent_run).

### [OpenAI Agents SDK](https://openai.github.io/openai-agents-python)

Tool-using agents, handoffs and tracing SDK

Resource type: product
Tags: agents-automation
Registry ID: openai-agents-sdk
Verification: seed; current details require review

### [LangChain](https://www.langchain.com)

Framework for model-connected applications

Resource type: framework
Tags: agents-automation
Registry ID: langchain
Verification: seed; current details require review

### [LangGraph](https://www.langchain.com/langgraph)

Stateful graph orchestration for agents

Resource type: framework
Tags: agents-automation
Registry ID: langgraph
Verification: seed; current details require review

### [LlamaIndex](https://www.llamaindex.ai)

Data and retrieval framework

Resource type: framework
Tags: agents-automation
Registry ID: llamaindex
Verification: seed; current details require review

### [Microsoft AutoGen](https://microsoft.github.io/autogen)

Multi-agent application framework

Resource type: product
Tags: agents-automation
Registry ID: microsoft-autogen
Verification: seed; current details require review

### [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview)

SDK integrating models and plugins

Resource type: product
Tags: agents-automation
Registry ID: semantic-kernel
Verification: seed; current details require review

### [CrewAI](https://www.crewai.com)

Coordinated agent workflows

Resource type: product
Tags: agents-automation
Registry ID: crewai
Verification: seed; current details require review

### [Haystack](https://haystack.deepset.ai)

Framework for retrieval pipelines

Resource type: product
Tags: agents-automation
Registry ID: haystack
Verification: seed; current details require review

### [PydanticAI](https://ai.pydantic.dev)

Python agent framework with typed outputs

Resource type: framework
Tags: agents-automation
Registry ID: pydanticai
Verification: seed; current details require review

### [Mastra](https://mastra.ai)

TypeScript agent/workflow framework

Resource type: product
Tags: agents-automation
Registry ID: mastra
Verification: seed; current details require review

### [Dify](https://dify.ai)

LLM workflow, retrieval and deployment platform

Resource type: product
Tags: agents-automation
Registry ID: dify
Verification: seed; current details require review

### [Flowise](https://flowiseai.com)

Visual builder for LLM pipelines

Resource type: product
Tags: agents-automation
Registry ID: flowise
Verification: seed; current details require review

### [n8n](https://n8n.io)

Automation with integrations and AI nodes

Resource type: product
Tags: agents-automation
Registry ID: n8n
Verification: seed; current details require review

### [Zapier](https://zapier.com)

No-code application automation

Resource type: api_provider
Tags: agents-automation
Registry ID: zapier
Verification: seed; current details require review

### [Make](https://www.make.com)

Visual automation platform

Resource type: product
Tags: agents-automation
Registry ID: make
Verification: seed; current details require review

### [Activepieces](https://www.activepieces.com)

Automation with connectors

Resource type: product
Tags: agents-automation
Registry ID: activepieces
Verification: seed; current details require review

### [UiPath](https://www.uipath.com)

Robotic process automation

Resource type: product
Tags: agents-automation
Registry ID: uipath
Verification: seed; current details require review

### [Browser Use](https://browser-use.com)

Model-controlled browser automation tooling

Resource type: product
Tags: agents-automation
Registry ID: browser-use
Verification: seed; current details require review

### [Stagehand](https://www.stagehand.dev)

AI-assisted browser control framework

Resource type: product
Tags: agents-automation
Registry ID: stagehand
Verification: seed; current details require review

### [Browserbase](https://www.browserbase.com)

Hosted browser infrastructure

Resource type: product
Tags: agents-automation
Registry ID: browserbase
Verification: seed; current details require review

### [Model Context Protocol](https://modelcontextprotocol.io)

Protocol connecting apps to tools and context

Resource type: protocol
Tags: agents-automation
Registry ID: model-context-protocol
Verification: seed; current details require review

### [Composio](https://composio.dev)

Agent integrations and tools

Resource type: product
Tags: agents-automation
Registry ID: composio
Verification: seed; current details require review

### [Temporal](https://temporal.io)

Durable execution for long-running workflows

Resource type: product
Tags: agents-automation
Registry ID: temporal
Verification: seed; current details require review

### [Guardrails AI](https://www.guardrailsai.com)

Output validation and guardrails

Resource type: product
Tags: agents-automation
Registry ID: guardrails-ai
Verification: seed; current details require review

### [Promptfoo](https://www.promptfoo.dev)

LLM testing and red-teaming

Resource type: product
Tags: agents-automation
Registry ID: promptfoo
Verification: seed; current details require review

## Evaluation checklist

Test representative inputs and edge cases. Record model/version, plan, date, settings and scoring method. Compare task quality, modality limits, evidence/citations, integration effort, latency, whole-workflow cost, privacy and retention, licenses, geographic access and failure recovery. An upload control does not prove native processing of every format; downloadable weights do not automatically allow commercial use.

## Maintenance

Add canonical official URLs and neutral original descriptions. Keep products distinct from model families, checkpoints, providers, frameworks, datasets and benchmarks. Mark entries verified only after a primary-source check and dated review. Follow [SOURCES.md](../SOURCES.md), [CATEGORIES.md](../CATEGORIES.md) and [CONTRIBUTING.md](../CONTRIBUTING.md).
