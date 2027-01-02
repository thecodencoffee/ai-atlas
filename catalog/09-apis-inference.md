# AI APIs, Providers and Inference Platforms

Model APIs, multi-provider routing, hosted inference and enterprise serving platforms.

> These are discovery entries, not endorsements or independently verified feature audits. Check official documentation, current terms, exact model IDs, plans and regional access before relying on a claim.

## Directory

### [MartLLM](https://martllm.com)

One API key and prepaid balance for video, picture, music, speech and text models, with REST endpoints and MCP servers so AI agents can price and make media requests.

Resource type: api_provider
Tags: apis-inference, video-3d, image-design, audio-speech-music, agents-automation
Registry ID: martllm
Verification: primary-source check on 2026-12-31 (live model list, MCP endpoints and docs); submitted by the MartLLM team, not an independent quality audit

Access: REST API at `https://api.martllm.com/v1` (OpenAI- and Anthropic-compatible chat, plus video, image, music and speech endpoints) with an API key. MCP over Streamable HTTP: sign-in connector `https://api.martllm.com/mcp/connect` (OAuth), API-key server `https://api.martllm.com/mcp`, and keyless read-only `https://api.martllm.com/mcp/public` (`list_models`, `get_model`, `quote`). On 2026-12-31 `GET /v1/models` listed 577 video, 287 image, 82 music and 42 speech models; the list is live and changes.
License and pricing: proprietary hosted service. Prepaid, usage-based: each model's price is listed on its model page and in `GET /v1/models`; credit is added from $5. A request can be priced first with a free dry run (`"validate": true`) or the keyless `quote` tool, and failed requests are not billed. Requests are served by third-party providers of each model.
Sources: [Website](https://martllm.com), [MCP docs](https://martllm.com/docs/mcp), [quickstart](https://martllm.com/docs/quickstart), [llms.txt](https://martllm.com/llms.txt), [model list](https://api.martllm.com/v1/models), [terms](https://martllm.com/terms).

### [OpenAI API](https://platform.openai.com/docs)

API for supported language, reasoning, image and audio tasks

Resource type: api_provider
Tags: apis-inference
Registry ID: openai-api
Verification: seed; current details require review

### [Anthropic API](https://docs.anthropic.com)

API for Claude models and tools

Resource type: api_provider
Tags: apis-inference
Registry ID: anthropic-api
Verification: seed; current details require review

### [Google Gemini API](https://ai.google.dev/gemini-api/docs)

API for Gemini and supported multimodal tasks

Resource type: api_provider
Tags: apis-inference
Registry ID: google-gemini-api
Verification: seed; current details require review

### [Google Vertex AI](https://cloud.google.com/vertex-ai)

Cloud model access, tuning and deployment

Resource type: product
Tags: apis-inference
Registry ID: google-vertex-ai
Verification: seed; current details require review

### [Azure AI Foundry](https://ai.azure.com)

Model discovery and deployment platform

Resource type: product
Tags: apis-inference
Registry ID: azure-ai-foundry
Verification: seed; current details require review

### [Amazon Bedrock](https://aws.amazon.com/bedrock)

Managed foundation-model platform

Resource type: product
Tags: apis-inference
Registry ID: amazon-bedrock
Verification: seed; current details require review

### [Mistral API](https://docs.mistral.ai)

API for Mistral models

Resource type: api_provider
Tags: apis-inference
Registry ID: mistral-api
Verification: seed; current details require review

### [Cohere API](https://docs.cohere.com)

Language, embedding and reranking APIs

Resource type: api_provider
Tags: apis-inference
Registry ID: cohere-api
Verification: seed; current details require review

### [xAI API](https://docs.x.ai)

API for xAI models

Resource type: api_provider
Tags: apis-inference
Registry ID: xai-api
Verification: seed; current details require review

### [DeepSeek API](https://api-docs.deepseek.com)

API for DeepSeek models

Resource type: api_provider
Tags: apis-inference
Registry ID: deepseek-api
Verification: seed; current details require review

### [Together AI](https://www.together.ai)

Model inference infrastructure

Resource type: product
Tags: apis-inference
Registry ID: together-ai
Verification: seed; current details require review

### [Fireworks AI](https://fireworks.ai)

Hosted model inference

Resource type: product
Tags: apis-inference
Registry ID: fireworks-ai
Verification: seed; current details require review

### [GroqCloud](https://console.groq.com/docs)

Inference API and serving platform

Resource type: product
Tags: apis-inference
Registry ID: groqcloud
Verification: seed; current details require review

### [Cerebras](https://www.cerebras.ai)

AI compute and inference platform

Resource type: product
Tags: apis-inference
Registry ID: cerebras
Verification: seed; current details require review

### [DeepInfra](https://deepinfra.com)

Hosted inference API

Resource type: product
Tags: apis-inference
Registry ID: deepinfra
Verification: seed; current details require review

### [Replicate](https://replicate.com)

Run supported models through API

Resource type: product
Tags: apis-inference
Registry ID: replicate
Verification: seed; current details require review

### [fal](https://fal.ai)

Inference for generative media

Resource type: product
Tags: apis-inference
Registry ID: fal
Verification: seed; current details require review

### [Modal](https://modal.com)

Cloud GPU execution platform

Resource type: product
Tags: apis-inference
Registry ID: modal
Verification: seed; current details require review

### [RunPod](https://www.runpod.io)

GPU cloud infrastructure

Resource type: product
Tags: apis-inference
Registry ID: runpod
Verification: seed; current details require review

### [Baseten](https://www.baseten.co)

Model serving infrastructure

Resource type: product
Tags: apis-inference
Registry ID: baseten
Verification: seed; current details require review

### [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/index)

Unified access to supported models/providers

Resource type: api_provider
Tags: apis-inference
Registry ID: hugging-face-inference-providers
Verification: seed; current details require review

### [Infron](https://infron.ai/)

Routes OpenAI-compatible chat requests in a preferred provider order and can restrict each request to the listed providers.

Resource type: api_provider
Tags: apis-inference
Registry ID: infron
Verification: primary sources checked by the Infron team on 2027-01-02 (documentation and public model list). No paid inference was tested.

Access: List models at `https://llm.onerouter.pro/v1/models` without a key. Chat Completions requires an Infron API key and a model ID.
License and pricing: proprietary hosted service. Usage-based. Rates depend on the model and provider. Top-up fees vary by payment method.
Sources: [Website](https://infron.ai/), [SDK guide](https://infron.ai/docs/frameworks-and-integrations/openai-sdk), [provider routing](https://infron.ai/docs/routing-and-gateway/inference-provider-routing), [pricing](https://infron.ai/docs/models-and-pricing/pricing-and-fee-structure), [model list](https://llm.onerouter.pro/v1/models), [terms](https://infron.ai/terms-of-use).

### [OpenRouter](https://openrouter.ai)

Unified multi-model API router

Resource type: api_provider
Tags: apis-inference
Registry ID: openrouter
Verification: seed; current details require review

### [LiteLLM](https://www.litellm.ai)

Proxy/SDK for model provider routing

Resource type: product
Tags: apis-inference
Registry ID: litellm
Verification: seed; current details require review

### [Portkey](https://portkey.ai)

AI gateway and observability

Resource type: product
Tags: apis-inference
Registry ID: portkey
Verification: seed; current details require review

### [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai)

Managed edge inference

Resource type: product
Tags: apis-inference
Registry ID: cloudflare-workers-ai
Verification: seed; current details require review

## Evaluation checklist

Test representative inputs and edge cases. Record model/version, plan, date, settings and scoring method. Compare task quality, modality limits, evidence/citations, integration effort, latency, whole-workflow cost, privacy and retention, licenses, geographic access and failure recovery. An upload control does not prove native processing of every format; downloadable weights do not automatically allow commercial use.

## Maintenance

Add canonical official URLs and neutral original descriptions. Keep products distinct from model families, checkpoints, providers, frameworks, datasets and benchmarks. Mark entries verified only after a primary-source check and dated review. Follow [SOURCES.md](../SOURCES.md), [CATEGORIES.md](../CATEGORIES.md) and [CONTRIBUTING.md](../CONTRIBUTING.md).
