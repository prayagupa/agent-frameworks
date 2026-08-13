# Agent Frameworks

A curated list of popular **AI agent frameworks and SDKs**, grouped by ecosystem.
Every entry links to its GitHub repository and shows a **live star badge**.

## Governance capability legend

Four columns flag **built-in** Responsible-AI / security capabilities. This is a
best-effort snapshot — features move fast, so verify against each project's current docs.

- **Guardrails** — native input/output validation, content/safety filters, policy checks, structured-output validation, or human-in-the-loop gates.
- **Identity** — a first-class agent identity or principal (stable agent ID, credentials, auth, RBAC) beyond a display name/role.
- **Audit** — built-in tracing/observability of agent steps (events, callbacks, OpenTelemetry).
- **Sandbox** — isolated execution of agent-generated code or tools (containers, microVMs, or a remote sandbox).

Cell values: ✅ built-in / first-class · 🟡 partial, basic, or via an official plugin/integration · — not built-in (still achievable with external components). Click a ✅ or 🟡 rating to open the supporting GitHub code or documentation.

## Contents

- [General-purpose & multi-agent orchestration](#general-purpose--multi-agent-orchestration)
- [Autonomous "AutoGPT-style" agents](#autonomous-autogpt-style-agents)
- [Low-code & visual builders](#low-code--visual-builders)
- [JavaScript / TypeScript](#javascript--typescript)
- [JVM (Java / Kotlin)](#jvm-java--kotlin)
- [Go](#go)
- [Rust](#rust)
- [Coding agents](#coding-agents)
- [Browser & computer use](#browser--computer-use)
- [Voice & real-time](#voice--real-time)
- [Agent infrastructure (tools · memory · sandboxes)](#agent-infrastructure-tools--memory--sandboxes)

---

## General-purpose & multi-agent orchestration

| Framework | Stars | Lang | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | --- | :---: | :---: | :---: | :---: | --- |
| [LangChain](https://github.com/langchain-ai/langchain) | ![](https://img.shields.io/github/stars/langchain-ai/langchain?style=flat-square) | Python | [🟡](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/langchain_classic/output_parsers/__init__.py) | — | [✅](https://github.com/langchain-ai/langchain/tree/master/libs/core/langchain_core/tracers) | [🟡](https://github.com/langchain-ai/langchain/blob/master/libs/standard-tests/langchain_tests/integration_tests/sandboxes.py) | Composable framework for LLM apps with a huge tool/integration ecosystem |
| [LangGraph](https://github.com/langchain-ai/langgraph) | ![](https://img.shields.io/github/stars/langchain-ai/langgraph?style=flat-square) | Python | [🟡](https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/types.py) | — | [✅](https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/callbacks.py) | — | Stateful, graph-based multi-agent orchestration with human-in-the-loop |
| [LlamaIndex](https://github.com/run-llama/llama_index) | ![](https://img.shields.io/github/stars/run-llama/llama_index?style=flat-square) | Python | [🟡](https://github.com/run-llama/llama_index/blob/main/llama-index-integrations/output_parsers/llama-index-output-parsers-guardrails/llama_index/output_parsers/guardrails/base.py) | — | [✅](https://github.com/run-llama/llama_index/blob/main/docs/src/content/docs/framework/module_guides/observability/instrumentation.md) | [🟡](https://github.com/run-llama/llama_index/blob/main/llama-index-integrations/tools/llama-index-tools-azure-code-interpreter/llama_index/tools/azure_code_interpreter/base.py) | Data framework for RAG and agentic workflows |
| [Microsoft AutoGen](https://github.com/microsoft/autogen) | ![](https://img.shields.io/github/stars/microsoft/autogen?style=flat-square) | Python/.NET | [🟡](https://github.com/microsoft/autogen/blob/main/python/docs/src/user-guide/agentchat-user-guide/tutorial/human-in-the-loop.ipynb) | — | [✅](https://github.com/microsoft/autogen/blob/main/python/docs/src/user-guide/core-user-guide/framework/telemetry.md) | [✅](https://github.com/microsoft/autogen/blob/main/python/packages/autogen-ext/src/autogen_ext/code_executors/docker/_docker_code_executor.py) | Multi-agent conversation framework |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | ![](https://img.shields.io/github/stars/microsoft/semantic-kernel?style=flat-square) | C#/Py/Java | [✅](https://github.com/microsoft/semantic-kernel/blob/main/python/samples/concepts/filtering/auto_function_invoke_filters.py) | [🟡](https://github.com/microsoft/semantic-kernel/blob/main/python/semantic_kernel/agents/runtime/core/agent_id.py) | [✅](https://github.com/microsoft/semantic-kernel/blob/main/python/semantic_kernel/utils/telemetry/agent_diagnostics/decorators.py) | — | Enterprise agent SDK with plugins and invocation filters |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | ![](https://img.shields.io/github/stars/microsoft/agent-framework?style=flat-square) | .NET/Python | [✅](https://github.com/microsoft/agent-framework/blob/main/dotnet/src/Microsoft.Agents.AI/Harness/ToolApproval/ToolApprovalAgent.cs) | [✅](https://github.com/microsoft/agent-framework/blob/main/dotnet/samples/05-end-to-end/AspNetAgentAuthorization/README.md) | [✅](https://github.com/microsoft/agent-framework/blob/main/dotnet/src/Microsoft.Agents.AI/OpenTelemetryAgent.cs) | [🟡](https://github.com/microsoft/agent-framework/blob/main/dotnet/src/Microsoft.Agents.AI.Hyperlight/README.md) | Unified successor to Semantic Kernel + AutoGen (Entra Agent ID) |
| [CrewAI](https://github.com/crewAIInc/crewAI) | ![](https://img.shields.io/github/stars/crewAIInc/crewAI?style=flat-square) | Python | [✅](https://github.com/crewAIInc/crewAI/blob/main/lib/crewai/src/crewai/task.py) | — | [✅](https://github.com/crewAIInc/crewAI/blob/main/docs/edge/en/observability/tracing.mdx) | [🟡](https://github.com/crewAIInc/crewAI/blob/main/docs/edge/en/tools/ai-ml/e2bsandboxtools.mdx) | Role-playing multi-agent "crews" and flows |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | ![](https://img.shields.io/github/stars/openai/openai-agents-python?style=flat-square) | Python | [✅](https://github.com/openai/openai-agents-python/blob/main/src/agents/guardrail.py) | — | [✅](https://github.com/openai/openai-agents-python/tree/main/src/agents/tracing) | [🟡](https://github.com/openai/openai-agents-python/blob/main/src/agents/tool.py) | Lightweight agents with handoffs and guardrails |
| [OpenAI Swarm](https://github.com/openai/swarm) | ![](https://img.shields.io/github/stars/openai/swarm?style=flat-square) | Python | — | — | — | — | Experimental/educational lightweight multi-agent orchestration |
| [Google ADK](https://github.com/google/adk-python) | ![](https://img.shields.io/github/stars/google/adk-python?style=flat-square) | Python | [✅](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/base_plugin.py) | [🟡](https://github.com/google/adk-python/blob/main/src/google/adk/auth/auth_credential.py) | [✅](https://github.com/google/adk-python/blob/main/src/google/adk/telemetry/tracing.py) | [✅](https://github.com/google/adk-python/blob/main/src/google/adk/code_executors/container_code_executor.py) | Google's model-agnostic Agent Development Kit |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | ![](https://img.shields.io/github/stars/pydantic/pydantic-ai?style=flat-square) | Python | [🟡](https://github.com/pydantic/pydantic-ai/blob/main/docs/output.md) | — | [✅](https://github.com/pydantic/pydantic-ai/blob/main/pydantic_ai_slim/pydantic_ai/models/instrumented.py) | — | Type-safe agent framework from the Pydantic team |
| [Haystack](https://github.com/deepset-ai/haystack) | ![](https://img.shields.io/github/stars/deepset-ai/haystack?style=flat-square) | Python | [🟡](https://github.com/deepset-ai/haystack/blob/main/haystack/components/validators/json_schema.py) | — | [✅](https://github.com/deepset-ai/haystack/blob/main/haystack/tracing/logging_tracer.py) | — | Production LLM/RAG and agent pipelines (deepset) |
| [Agno](https://github.com/agno-agi/agno) | ![](https://img.shields.io/github/stars/agno-agi/agno?style=flat-square) | Python | [🟡](https://github.com/agno-agi/agno/blob/main/libs/agno/agno/guardrails/prompt_injection.py) | — | [✅](https://github.com/agno-agi/agno/blob/main/libs/agno/agno/tracing/exporter.py) | — | High-performance multi-modal agents (formerly Phidata) |
| [CAMEL](https://github.com/camel-ai/camel) | ![](https://img.shields.io/github/stars/camel-ai/camel?style=flat-square) | Python | — | — | [🟡](https://github.com/camel-ai/camel/blob/master/examples/observability/agentops_track_roleplaying_with_function.py) | [🟡](https://github.com/camel-ai/camel/blob/master/camel/interpreters/docker_interpreter.py) | Research framework for multi-agent societies |
| [DSPy](https://github.com/stanfordnlp/dspy) | ![](https://img.shields.io/github/stars/stanfordnlp/dspy?style=flat-square) | Python | [🟡](https://github.com/stanfordnlp/dspy/blob/main/dspy/adapters/json_adapter.py) | — | [🟡](https://github.com/stanfordnlp/dspy/blob/main/dspy/utils/callback.py) | — | Program (don't prompt) LMs — optimizers and compilers |
| [smolagents](https://github.com/huggingface/smolagents) | ![](https://img.shields.io/github/stars/huggingface/smolagents?style=flat-square) | Python | [🟡](https://github.com/huggingface/smolagents/blob/main/src/smolagents/agents.py) | — | [✅](https://github.com/huggingface/smolagents/blob/main/src/smolagents/monitoring.py) | [✅](https://github.com/huggingface/smolagents/blob/main/src/smolagents/remote_executors.py) | Minimal, code-first agents (Hugging Face) |
| [Letta](https://github.com/letta-ai/letta) | ![](https://img.shields.io/github/stars/letta-ai/letta?style=flat-square) | Python | — | [🟡](https://github.com/letta-ai/letta/blob/main/letta/schemas/identity.py) | [✅](https://github.com/letta-ai/letta/blob/main/letta/otel/tracing.py) | — | Stateful agents with long-term memory (formerly MemGPT) |
| [Langroid](https://github.com/langroid/langroid) | ![](https://img.shields.io/github/stars/langroid/langroid?style=flat-square) | Python | [🟡](https://github.com/langroid/langroid/blob/main/langroid/agent/chat_agent.py) | — | [🟡](https://github.com/langroid/langroid/blob/main/langroid/agent/base.py) | — | Multi-agent programming framework |
| [Griptape](https://github.com/griptape-ai/griptape) | ![](https://img.shields.io/github/stars/griptape-ai/griptape?style=flat-square) | Python | [🟡](https://github.com/griptape-ai/griptape/blob/main/griptape/tasks/output_schema_validation_subtask.py) | — | [✅](https://github.com/griptape-ai/griptape/blob/main/griptape/drivers/observability/open_telemetry_observability_driver.py) | [🟡](https://github.com/griptape-ai/griptape/blob/main/griptape/tools/computer/tool.py) | Modular agents, pipelines, and workflows |
| [Marvin](https://github.com/PrefectHQ/marvin) | ![](https://img.shields.io/github/stars/PrefectHQ/marvin?style=flat-square) | Python | [🟡](https://github.com/PrefectHQ/marvin/blob/main/src/marvin/tasks/task.py) | — | [🟡](https://github.com/PrefectHQ/marvin/blob/main/src/marvin/engine/events.py) | — | Lightweight AI engineering toolkit (Prefect) |
| [Strands Agents](https://github.com/strands-agents/sdk-python) | ![](https://img.shields.io/github/stars/strands-agents/sdk-python?style=flat-square) | Python | [🟡](https://github.com/strands-agents/sdk-python/blob/main/strands-py/src/strands/models/bedrock.py) | [🟡](https://github.com/strands-agents/sdk-python/blob/main/strands-py/src/strands/vended_interventions/cedar/cedar_authorization.py) | [✅](https://github.com/strands-agents/sdk-python/blob/main/strands-py/src/strands/telemetry/tracer.py) | — | Model-driven agent SDK (AWS) |
| [Atomic Agents](https://github.com/BrainBlend-AI/atomic-agents) | ![](https://img.shields.io/github/stars/BrainBlend-AI/atomic-agents?style=flat-square) | Python | [🟡](https://github.com/BrainBlend-AI/atomic-agents/blob/main/atomic-agents/atomic_agents/agents/atomic_agent.py) | — | [🟡](https://github.com/BrainBlend-AI/atomic-agents/blob/main/atomic-agents/atomic_agents/agents/atomic_agent.py) | — | Lightweight, composable "atomic" building blocks |
| [AWS Agent Squad](https://github.com/awslabs/agent-squad) | ![](https://img.shields.io/github/stars/awslabs/agent-squad?style=flat-square) | Python/TS | — | — | [🟡](https://github.com/awslabs/agent-squad/blob/main/python/src/agent_squad/agents/agent.py) | — | Multi-agent orchestrator (formerly Multi-Agent Orchestrator) |
| [BeeAI Framework](https://github.com/i-am-bee/beeai-framework) | ![](https://img.shields.io/github/stars/i-am-bee/beeai-framework?style=flat-square) | Python/TS | [🟡](https://github.com/i-am-bee/beeai-framework/blob/main/python/beeai_framework/tools/tool.py) | — | [✅](https://github.com/i-am-bee/beeai-framework/blob/main/docs/src/content/docs/modules/observability.mdx) | [🟡](https://github.com/i-am-bee/beeai-framework/blob/main/python/beeai_framework/tools/code/python.py) | Production agents (IBM · Linux Foundation) |
| [Julep](https://github.com/julep-ai/julep) | ![](https://img.shields.io/github/stars/julep-ai/julep?style=flat-square) | Python | — | [🟡](https://github.com/julep-ai/julep/blob/main/julep/execution/effects.py) | [✅](https://github.com/julep-ai/julep/blob/main/julep/execution/otel.py) | [✅](https://github.com/julep-ai/julep/blob/main/julep/execution/wasm_executor.py) | Serverless platform + SDK for stateful agents |

## Autonomous "AutoGPT-style" agents

| Framework | Stars | Lang | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | --- | :---: | :---: | :---: | :---: | --- |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | ![](https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=flat-square) | Python | [🟡](https://github.com/Significant-Gravitas/AutoGPT/blob/master/autogpt_platform/backend/backend/executor/manager.py) | — | [🟡](https://github.com/Significant-Gravitas/AutoGPT/blob/master/autogpt_platform/backend/backend/data/execution.py) | [✅](https://github.com/Significant-Gravitas/AutoGPT/blob/master/autogpt_platform/backend/backend/copilot/tools/sandbox.py) | Pioneering autonomous GPT agent platform |
| [MetaGPT](https://github.com/geekan/MetaGPT) | ![](https://img.shields.io/github/stars/geekan/MetaGPT?style=flat-square) | Python | [🟡](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/tools/moderation.py) | — | [🟡](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/logs.py) | — | Multi-agent "software company" framework |
| [BabyAGI](https://github.com/yoheinakajima/babyagi) | ![](https://img.shields.io/github/stars/yoheinakajima/babyagi?style=flat-square) | Python | — | — | — | — | Minimal task-driven autonomous agent |
| [SuperAGI](https://github.com/TransformerOptimus/SuperAGI) | ![](https://img.shields.io/github/stars/TransformerOptimus/SuperAGI?style=flat-square) | Python | — | — | [🟡](https://github.com/TransformerOptimus/SuperAGI/blob/main/superagi/models/agent_execution_feed.py) | — | Dev-first autonomous agent framework |
| [AgentGPT](https://github.com/reworkd/AgentGPT) | ![](https://img.shields.io/github/stars/reworkd/AgentGPT?style=flat-square) | TypeScript | — | — | [🟡](https://github.com/reworkd/AgentGPT/blob/main/next/prisma/schema.prisma) | — | Browser-based autonomous agents |

## Low-code & visual builders

| Framework | Stars | Lang | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | --- | :---: | :---: | :---: | :---: | --- |
| [Dify](https://github.com/langgenius/dify) | ![](https://img.shields.io/github/stars/langgenius/dify?style=flat-square) | Python/TS | [🟡](https://github.com/langgenius/dify/blob/main/api/core/moderation/input_moderation.py) | [🟡](https://github.com/langgenius/dify/blob/main/api/controllers/openapi/auth/pipeline.py) | [✅](https://github.com/langgenius/dify/blob/main/api/models/workflow.py) | [✅](https://github.com/langgenius/dify/blob/main/docker/docker-compose.yaml) | Open-source LLM app & agent platform |
| [Flowise](https://github.com/FlowiseAI/Flowise) | ![](https://img.shields.io/github/stars/FlowiseAI/Flowise?style=flat-square) | TypeScript | [🟡](https://github.com/FlowiseAI/Flowise/blob/main/packages/components/nodes/chatmodels/ChatNemoGuardrails/ChatNemoGuardrails.ts) | [🟡](https://github.com/FlowiseAI/Flowise/blob/main/packages/server/src/enterprise/rbac/PermissionCheck.ts) | [🟡](https://github.com/FlowiseAI/Flowise/blob/main/packages/server/src/database/entities/Execution.ts) | [🟡](https://github.com/FlowiseAI/Flowise/blob/main/packages/components/src/utils.ts) | Drag-and-drop LLM/agent builder |
| [Langflow](https://github.com/langflow-ai/langflow) | ![](https://img.shields.io/github/stars/langflow-ai/langflow?style=flat-square) | Python | — | [🟡](https://github.com/langflow-ai/langflow/blob/main/src/backend/base/langflow/services/auth/service.py) | [🟡](https://github.com/langflow-ai/langflow/blob/main/src/backend/base/langflow/services/database/models/vertex_builds/model.py) | [🟡](https://github.com/langflow-ai/langflow/blob/main/src/lfx/src/lfx/base/mcp/security.py) | Visual builder for agent flows |
| [n8n](https://github.com/n8n-io/n8n) | ![](https://img.shields.io/github/stars/n8n-io/n8n?style=flat-square) | TypeScript | — | [🟡](https://github.com/n8n-io/n8n/blob/master/packages/cli/src/permissions.ee/check-access.ts) | [✅](https://github.com/n8n-io/n8n/blob/master/packages/%40n8n/db/src/entities/execution-entity.ts) | [🟡](https://github.com/n8n-io/n8n/blob/master/docker/images/runners/README.md) | Workflow automation with native AI agent nodes |
| [Rivet](https://github.com/Ironclad/rivet) | ![](https://img.shields.io/github/stars/Ironclad/rivet?style=flat-square) | TypeScript | — | — | [🟡](https://github.com/Ironclad/rivet/blob/main/packages/core/src/recording/ExecutionRecorder.ts) | — | Visual programming environment for AI agents |
| [Rasa](https://github.com/RasaHQ/rasa) | ![](https://img.shields.io/github/stars/RasaHQ/rasa?style=flat-square) | Python | [🟡](https://github.com/RasaHQ/rasa/blob/3.6.x/rasa/nlu/classifiers/fallback_classifier.py) | [🟡](https://github.com/RasaHQ/rasa/blob/3.6.x/rasa/server.py) | [✅](https://github.com/RasaHQ/rasa/blob/3.6.x/rasa/core/tracker_store.py) | — | Open-source conversational AI / assistants |

## JavaScript / TypeScript

| Framework | Stars | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [LangChain.js](https://github.com/langchain-ai/langchainjs) | ![](https://img.shields.io/github/stars/langchain-ai/langchainjs?style=flat-square) | [🟡](https://github.com/langchain-ai/langchainjs/blob/main/libs/langchain-core/src/output_parsers/structured.ts) | — | [✅](https://github.com/langchain-ai/langchainjs/blob/main/libs/langchain-core/src/tracers/tracer_langchain.ts) | [🟡](https://github.com/langchain-ai/langchainjs/blob/main/libs/providers/langchain-anthropic/src/tools/codeExecution.ts) | JS/TS port of LangChain |
| [Vercel AI SDK](https://github.com/vercel/ai) | ![](https://img.shields.io/github/stars/vercel/ai?style=flat-square) | [🟡](https://github.com/vercel/ai/blob/main/content/docs/07-reference/01-ai-sdk-core/28-output.mdx) | — | [✅](https://github.com/vercel/ai/blob/main/packages/otel/src/open-telemetry.ts) | — | TS toolkit for AI apps/agents with UI streaming |
| [Mastra](https://github.com/mastra-ai/mastra) | ![](https://img.shields.io/github/stars/mastra-ai/mastra?style=flat-square) | [✅](https://github.com/mastra-ai/mastra/blob/main/docs/src/content/en/docs/agents/guardrails.mdx) | — | [✅](https://github.com/mastra-ai/mastra/blob/main/docs/src/content/en/docs/observability/tracing/overview.mdx) | — | TS agent framework — workflows, memory, RAG |
| [VoltAgent](https://github.com/voltagent/voltagent) | ![](https://img.shields.io/github/stars/voltagent/voltagent?style=flat-square) | [✅](https://github.com/VoltAgent/voltagent/blob/main/packages/core/src/agent/guardrails/defaults.ts) | — | [✅](https://github.com/VoltAgent/voltagent/tree/main/packages/core/src/observability) | — | TS agent framework with built-in observability |
| [OpenAI Agents JS](https://github.com/openai/openai-agents-js) | ![](https://img.shields.io/github/stars/openai/openai-agents-js?style=flat-square) | [✅](https://github.com/openai/openai-agents-js/blob/main/packages/agents-core/src/guardrail.ts) | — | [✅](https://github.com/openai/openai-agents-js/tree/main/packages/agents-core/src/tracing) | [🟡](https://github.com/openai/openai-agents-js/tree/main/packages/agents-extensions/src/sandbox) | Official JS/TS Agents SDK |
| [Inngest AgentKit](https://github.com/inngest/agent-kit) | ![](https://img.shields.io/github/stars/inngest/agent-kit?style=flat-square) | — | — | [🟡](https://github.com/inngest/agent-kit/blob/main/docs/src/content/docs/concepts/deployment.mdx) | — | Multi-agent networks on durable workflows |

## JVM (Java / Kotlin)

| Framework | Stars | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [LangChain4j](https://github.com/langchain4j/langchain4j) | ![](https://img.shields.io/github/stars/langchain4j/langchain4j?style=flat-square) | [✅](https://github.com/langchain4j/langchain4j/tree/main/langchain4j-core/src/main/java/dev/langchain4j/guardrail) | — | [🟡](https://github.com/langchain4j/langchain4j/blob/main/docs/docs/tutorials/observability.md) | — | LangChain for Java |
| [Spring AI](https://github.com/spring-projects/spring-ai) | ![](https://img.shields.io/github/stars/spring-projects/spring-ai?style=flat-square) | [🟡](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/advisor/SafeGuardAdvisor.java) | — | [✅](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-docs/src/main/antora/modules/ROOT/pages/observability/index.adoc) | — | Spring-native AI/agent framework |
| [Google ADK (Java)](https://github.com/google/adk-java) | ![](https://img.shields.io/github/stars/google/adk-java?style=flat-square) | [🟡](https://github.com/google/adk-java/blob/main/core/src/main/java/com/google/adk/agents/Callbacks.java) | — | [✅](https://github.com/google/adk-java/blob/main/core/src/main/java/com/google/adk/telemetry/Tracing.java) | [✅](https://github.com/google/adk-java/blob/main/core/src/main/java/com/google/adk/codeexecutors/ContainerCodeExecutor.java) | Agent Development Kit for the JVM |

## Go

| Framework | Stars | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [Eino](https://github.com/cloudwego/eino) | ![](https://img.shields.io/github/stars/cloudwego/eino?style=flat-square) | [🟡](https://github.com/cloudwego/eino/blob/main/README.md) | — | [✅](https://github.com/cloudwego/eino/blob/main/callbacks/doc.go) | — | Go LLM/agent framework (CloudWeGo · ByteDance) |
| [Genkit](https://github.com/firebase/genkit) | ![](https://img.shields.io/github/stars/firebase/genkit?style=flat-square) | [🟡](https://github.com/genkit-ai/genkit/blob/main/js/plugins/google-cloud/src/model-armor.ts) | — | [✅](https://github.com/genkit-ai/genkit/tree/main/js/core/src/tracing) | — | Cross-language agent framework (Go/JS/Python, Google) |
| [LangChainGo](https://github.com/tmc/langchaingo) | ![](https://img.shields.io/github/stars/tmc/langchaingo?style=flat-square) | [🟡](https://github.com/tmc/langchaingo/blob/main/chains/constitutional.go) | — | [🟡](https://github.com/tmc/langchaingo/blob/main/callbacks/callbacks.go) | — | LangChain for Go |

## Rust

| Framework | Stars | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [Rig](https://github.com/0xPlaygrounds/rig) | ![](https://img.shields.io/github/stars/0xPlaygrounds/rig?style=flat-square) | — | — | [✅](https://github.com/0xPlaygrounds/rig/blob/main/crates/rig-core/src/telemetry/mod.rs) | — | Rust framework for LLM-powered agents |

## Coding agents

| Framework | Stars | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | ![](https://img.shields.io/github/stars/All-Hands-AI/OpenHands?style=flat-square) | [🟡](https://github.com/OpenHands/OpenHands/blob/main/src/hooks/mutation/use-respond-to-confirmation.ts) | — | [✅](https://github.com/OpenHands/OpenHands/blob/main/src/api/event-service/event-service.api.ts) | [✅](https://github.com/OpenHands/OpenHands/blob/main/README.md#option-2-with-a-docker-sandbox) | Autonomous software-engineering agents (formerly OpenDevin) |
| [Aider](https://github.com/Aider-AI/aider) | ![](https://img.shields.io/github/stars/Aider-AI/aider?style=flat-square) | — | — | [🟡](https://github.com/Aider-AI/aider/blob/main/aider/io.py) | [🟡](https://github.com/Aider-AI/aider/blob/main/aider/website/docs/install/docker.md) | AI pair programming in your terminal |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | ![](https://img.shields.io/github/stars/SWE-agent/SWE-agent?style=flat-square) | [🟡](https://github.com/SWE-agent/SWE-agent/blob/main/sweagent/tools/tools.py) | — | [✅](https://github.com/SWE-agent/SWE-agent/blob/main/sweagent/agent/agents.py) | [✅](https://github.com/SWE-agent/SWE-agent/blob/main/sweagent/run/run_single.py) | Agents that resolve real GitHub issues (Princeton) |
| [gpt-engineer](https://github.com/gpt-engineer-org/gpt-engineer) | ![](https://img.shields.io/github/stars/gpt-engineer-org/gpt-engineer?style=flat-square) | — | — | [🟡](https://github.com/AntonOsika/gpt-engineer/blob/main/gpt_engineer/core/default/steps.py) | [🟡](https://github.com/AntonOsika/gpt-engineer/blob/main/docker/README.md) | Build codebases from a natural-language prompt |
| [Potpie](https://github.com/potpie-ai/potpie) | ![](https://img.shields.io/github/stars/potpie-ai/potpie?style=flat-square) | — | [🟡](https://github.com/potpie-ai/potpie/blob/main/potpie/cli/auth/_login_impl.py) | [✅](https://github.com/potpie-ai/potpie/blob/main/potpie/context-engine/src/potpie_context_engine/adapters/outbound/postgres/agent_execution_log.py) | — | Custom engineering agents for your codebase |

## Browser & computer use

| Framework | Stars | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [Browser Use](https://github.com/browser-use/browser-use) | ![](https://img.shields.io/github/stars/browser-use/browser-use?style=flat-square) | — | — | [🟡](https://github.com/browser-use/browser-use/blob/main/browser_use/agent/views.py) | [🟡](https://github.com/browser-use/browser-use/blob/main/browser_use/browser/cloud/cloud.py) | Let agents drive a real browser |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) | ![](https://img.shields.io/github/stars/Skyvern-AI/skyvern?style=flat-square) | — | — | [✅](https://github.com/Skyvern-AI/skyvern/blob/main/skyvern/forge/sdk/artifact/manager.py) | [🟡](https://github.com/Skyvern-AI/skyvern/blob/main/skyvern/forge/sdk/workflow/models/block.py) | Automate browser workflows with LLMs + vision |
| [Stagehand](https://github.com/browserbase/stagehand) | ![](https://img.shields.io/github/stars/browserbase/stagehand?style=flat-square) | [🟡](https://github.com/browserbase/stagehand/blob/main/packages/core/lib/v3/handlers/extractHandler.ts) | — | [🟡](https://github.com/browserbase/stagehand/blob/main/packages/core/lib/v3/v3.ts) | [🟡](https://github.com/browserbase/stagehand/blob/main/packages/core/lib/v3/launch/browserbase.ts) | AI browser automation (Browserbase) |

## Voice & real-time

| Framework | Stars | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | ![](https://img.shields.io/github/stars/pipecat-ai/pipecat?style=flat-square) | [🟡](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/processors/filters/function_filter.py) | — | [✅](https://github.com/pipecat-ai/pipecat/blob/main/src/pipecat/observers/base_observer.py) | — | Real-time voice & multimodal agents |
| [LiveKit Agents](https://github.com/livekit/agents) | ![](https://img.shields.io/github/stars/livekit/agents?style=flat-square) | [🟡](https://github.com/livekit/agents/blob/main/livekit-agents/livekit/agents/llm/tool_context.py) | [🟡](https://github.com/livekit/agents/blob/main/livekit-agents/livekit/agents/job.py) | [✅](https://github.com/livekit/agents/blob/main/livekit-agents/livekit/agents/telemetry/traces.py) | — | Realtime voice/video agents over WebRTC |
| [Parlant](https://github.com/emcie-co/parlant) | ![](https://img.shields.io/github/stars/emcie-co/parlant?style=flat-square) | [✅](https://github.com/emcie-co/parlant/blob/develop/src/parlant/core/engines/alpha/engine.py) | — | [✅](https://github.com/emcie-co/parlant/blob/develop/src/parlant/core/sessions.py) | — | Controllable, guideline-driven conversational agents |

## Agent infrastructure (tools · memory · sandboxes)

| Project | Stars | Guardrails | Identity | Audit | Sandbox | What it is |
| --- | --- | :---: | :---: | :---: | :---: | --- |
| [Composio](https://github.com/ComposioHQ/composio) | ![](https://img.shields.io/github/stars/ComposioHQ/composio?style=flat-square) | [🟡](https://github.com/ComposioHQ/composio/tree/next/docs/content/docs/tools-direct/modify-tool-behavior) | [🟡](https://github.com/ComposioHQ/composio/blob/next/docs/content/docs/authentication.mdx) | [🟡](https://github.com/ComposioHQ/composio/blob/next/ts/packages/core/src/telemetry/README.md) | — | Tooling/integration layer — hundreds of tools for agents |
| [E2B](https://github.com/e2b-dev/E2B) | ![](https://img.shields.io/github/stars/e2b-dev/E2B?style=flat-square) | — | — | [🟡](https://github.com/e2b-dev/E2B/tree/main/packages/js-sdk/src/sandbox/commands) | [✅](https://github.com/e2b-dev/E2B/blob/main/README.md#what-is-e2b) | Secure cloud sandboxes for AI code execution |
| [Mem0](https://github.com/mem0ai/mem0) | ![](https://img.shields.io/github/stars/mem0ai/mem0?style=flat-square) | — | — | — | — | Memory layer for agents |
| [Semantic Router](https://github.com/aurelio-labs/semantic-router) | ![](https://img.shields.io/github/stars/aurelio-labs/semantic-router?style=flat-square) | [🟡](https://github.com/aurelio-labs/semantic-router/blob/main/README.md#quickstart) | — | — | — | Fast routing/decision layer for agents |

---

### Adding an entry

1. Drop the framework in the most fitting section (keep rows roughly ordered by relevance).
2. Link the name to the GitHub repo: `[Name](https://github.com/<owner>/<repo>)`.
3. Add the live star badge: `![](https://img.shields.io/github/stars/<owner>/<repo>?style=flat-square)`.
4. Rate the four governance columns ✅ / 🟡 / — per the [legend](#governance-capability-legend); prefer ✅ only for documented, built-in support. Link every ✅ or 🟡 directly to the supporting GitHub code or documentation and leave — unlinked.
> **Stars are dynamic.** Each badge is a [shields.io](https://shields.io) query
> against the GitHub API (`img.shields.io/github/stars/<owner>/<repo>`), so counts
> refresh on every page view — no manual updates needed. Moved repos resolve through
> GitHub's redirect.
Categories overlap — a framework is listed once, in its primary home.
