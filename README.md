# Awesome-AI-Platform

# Awesome AI Platform [![Awesome](https://awesome.re)](https://awesome.re)

Top AI Platform (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source AI platforms, end-to-end MLOps & LLMOps suites, high-throughput inference serving engines, distributed compute & model fine-tuning frameworks, visual LLM app builders & RAG platforms, data labeling & synthetic data tools, and commercial SaaS enterprise AI platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [End-to-End MLOps, LLMOps & AI Lifecycle Platforms](#end-to-end-mlops-llmops--ai-lifecycle-platforms)
  - [LLM Inference Engines, Model Serving & Local Runtimes](#llm-inference-engines-model-serving--local-runtimes)
  - [Visual GenAI App Builders, Workflow & RAG Platforms](#visual-genai-app-builders-workflow--rag-platforms)
  - [Distributed AI Compute, Training & Fine-Tuning Frameworks](#distributed-ai-compute-training--fine-tuning-frameworks)
  - [Data Labeling, Curation & Synthetic Data Platforms (Scale AI Alternatives)](#data-labeling-curation--synthetic-data-platforms-scale-ai-alternatives)
  - [AI Model Gateways, Registries & Observability](#ai-model-gateways-registries--observability)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### End-to-End MLOps, LLMOps & AI Lifecycle Platforms

* [MLflow](https://mlflow.org) - Industry-standard open-source platform for managing the end-to-end machine learning and GenAI lifecycle, including experiment tracking, model registry, tracing, and evaluation. ([Source Code](https://github.com))
* [Kubeflow](https://kubeflow.org) - Cloud-native open-source AI platform built on Kubernetes for orchestrating ML pipelines, distributed training, Katib hyperparameter tuning, and KServe inference. ([Source Code](https://github.com))
* [ZenML](https://zenml.io) - Extensible open-source MLOps and LLMOps framework for creating portable, production-ready ML and RAG pipelines across cloud infrastructures. ([Source Code](https://github.com))
* [ClearML](https://clear.ml) - Unified open-source AI platform combining experiment management, data versioning, pipeline orchestration, and remote GPU cluster scheduling. ([Source Code](https://github.com))
* [Metaflow](https://metaflow.org) - Human-centric open-source framework originally developed at Netflix to build, scale, and deploy real-life data science and AI applications. ([Source Code](https://github.com))
* [Flyte](https://flyte.org) - Infinitely scalable, type-safe open-source workflow orchestration platform engineered for mission-critical data, ML, and GenAI pipelines. ([Source Code](https://github.com))
* [Kedro](https://kedro.org) - Open-source Python framework for creating reproducible, maintainable, and modular data science and ML code. ([Source Code](https://github.com))

### LLM Inference Engines, Model Serving & Local Runtimes

* [vLLM](https://vllm.ai) - High-throughput, memory-efficient open-source inference and serving engine for LLMs powered by PagedAttention and continuous batching. ([Source Code](https://github.com))
* [SGLang](https://github.com) - Fast serving framework for large language models and vision-language models featuring RadixAttention for automatic KV-cache reuse.
* [Ollama](https://ollama.com) - Leading open-source runtime for downloading, packaging, and serving open-weights LLMs and embedding models locally or on private servers. ([Source Code](https://github.com))
* [NVIDIA Triton Inference Server](https://nvidia.com) - Open-source inference serving software enabling teams to deploy AI models from any framework (PyTorch, TensorRT, ONNX, vLLM) on GPUs or CPUs. ([Source Code](https://github.com))
* [KServe](https://github.io) - Standard open-source Kubernetes Model Inference Platform supporting serverless autoscaling, canary rollouts, and explainability. ([Source Code](https://github.com))
* [BentoML](https://bentoml.com) - Unified open-source model serving framework for packaging, optimizing, and deploying compound AI systems and open-weights models into production APIs. ([Source Code](https://github.com))
* [LocalAI](https://localai.io) - Free, open-source drop-in OpenAI API replacement for running LLMs, image generation, audio, and embeddings on consumer hardware. ([Source Code](https://github.com))

### Visual GenAI App Builders, Workflow & RAG Platforms

* [Dify](https://dify.ai) - Comprehensive open-source LLM app development platform combining visual workflow orchestration, RAG pipelines, agent capabilities, model management, and observability. ([Source Code](https://github.com))
* [Flowise](https://flowiseai.com) - Drag-and-drop visual UI builder for constructing customized LLM orchestration flows, chatbots, and multi-agent systems. ([Source Code](https://github.com))
* [Langflow](https://langflow.org) - Visual framework for building multi-agent and RAG applications with an interactive canvas and Python/API export. ([Source Code](https://github.com))
* [Open WebUI](https://openwebui.com) - Feature-rich self-hosted AI platform supporting Ollama, OpenAI-compatible APIs, RAG knowledge bases, RBAC, and custom tools. ([Source Code](https://github.com))
* [Onyx (formerly Danswer)](https://onyx.app) - Open-source enterprise AI assistant and workplace search platform connecting to 40+ apps with document-level permissions. ([Source Code](https://github.com))

### Distributed AI Compute, Training & Fine-Tuning Frameworks

* [Ray (Anyscale)](https://ray.io) - Open-source unified compute framework for scaling AI and Python workloads, distributed training (Ray Train), hyperparameter tuning (Ray Tune), and serving (Ray Serve). ([Source Code](https://github.com))
* [Unsloth](https://unsloth.ai) - Open-source framework enabling 2x faster LLM fine-tuning (Llama, Qwen, DeepSeek, Gemma) with up to 70% less VRAM usage. ([Source Code](https://github.com))
* [Axolotl](https://github.com) - Streamlined open-source tool designed to post-train and fine-tune various AI models using LoRA, QLoRA, DPO, and GRPO.
* [LLaMA-Factory](https://github.com) - Unified, zero-code web UI and CLI framework for efficient fine-tuning and alignment of 100+ open-weights LLMs and VLMs.
* [DeepSpeed (Microsoft)](https://deepspeed.ai) - Deep learning optimization library making distributed training and inference easy, efficient, and memory-optimized at massive scale. ([Source Code](https://github.com))

### Data Labeling, Curation & Synthetic Data Platforms (Scale AI Alternatives)

* [Label Studio](https://labelstud.io) - Leading open-source multi-type data labeling and annotation platform for RLHF, LLM evaluation, computer vision, audio, and text datasets. ([Source Code](https://github.com))
* [Argilla](https://argilla.io) - Open-source data curation and human-feedback platform engineered for building high-quality datasets for LLM fine-tuning and alignment. ([Source Code](https://github.com))
* [Distilabel](https://argilla.io) - Open-source framework for generating synthetic data and AI feedback pipelines using LLMs for instruction tuning and preference optimization. ([Source Code](https://github.com))
* [CVAT (Computer Vision Annotation Tool)](https://cvat.ai) - Interactive open-source video and image annotation tool for training computer vision and multimodal foundation models. ([Source Code](https://github.com))

### AI Model Gateways, Registries & Observability

* [LiteLLM Proxy](https://litellm.ai) - Open-source AI gateway standardizing access to 100+ LLM providers with virtual keys, spend tracking, load balancing, and guardrails. ([Source Code](https://github.com))
* [Langfuse](https://langfuse.com) - Open-source LLM engineering platform providing nested trace visualization, prompt versioning, cost tracking, and evaluation workflows. ([Source Code](https://github.com))
* [KitOps](https://kitops.ml) - Open-source packaging and registry standard (ModelKits) for versioning models, datasets, and code as OCI-compliant artifacts. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [OpenAI Platform](https://openai.com) - Flagship cloud AI developer platform offering frontier reasoning and multimodal models, fine-tuning, Assistants API, Realtime voice API, and batch processing.
* [Anthropic API (Claude)](https://anthropic.com) - Enterprise AI platform providing access to Claude models with extended thinking, prompt caching, tool use, computer use, and Model Context Protocol (MCP) support.
* [Google Cloud Vertex AI](https://google.com) - Unified enterprise AI platform offering Gemini models, Model Garden (open & proprietary models), Agent Builder, AutoML, and end-to-end MLOps.
* [Amazon Bedrock](https://amazon.com) - Fully managed AWS service providing serverless access to foundation models (Claude, Llama, Titan, Mistral) alongside Knowledge Bases, Agents, and Guardrails.
* [Databricks Mosaic AI](https://databricks.com) - Unified data and AI platform combining Unity Catalog governance, model training/fine-tuning, AI Gateway, vector search, and agent evaluation.
