# LLM Integration Patterns for Qlik

Qlik Cloud delivers AI-assisted analytics natively: Insight Advisor, natural language queries and AI-generated summaries are available out of the box.

Organizations running **[Qlik Sense Enterprise on Windows](https://help.qlik.com/en-US/sense/Content/Sense_Helpsites/Home-Sense.htm)** (client-managed) follow a different release cycle. Insight Advisor is available there too (check your release for which parts), but generative-AI features that Qlik Cloud ships natively are not something you can assume on a client-managed deployment. Check the help site for your release.

If you want to connect your own LLM, that takes architecture. This repository shows four ways to do it.

This repository documents three direct integration patterns for Qlik Sense on Windows, plus a standalone RAG pipeline that explores the architecture behind document AI systems like Qlik Answers. Each pattern addresses a different business problem. I built them against [LM Studio](https://lmstudio.ai) and [Ollama](https://ollama.ai) (OpenAI-compatible local servers) and the Anthropic API. Other OpenAI-compatible endpoints should work with changes, but I did not try them.

> **These are reference architectures, not a code library.** The goal is to show that these integrations are possible. They are not production-tested: I built and tried them in demo and lab conditions. How you implement them is up to you.

---

## Why on-premises?

Many organizations in regulated industries, financial services, healthcare, energy, cannot or choose not to send business data to a public cloud API. Running the LLM on-premises (or in a private cloud) keeps data within the organization's boundary.

These patterns were designed with that constraint in mind, but that only holds for the local route. With a local model, data stays on your infrastructure. With a hosted model, it does not: for example, Pattern 1's default configuration sends chart data to Anthropic. Check which route you have configured before you use real data.

---

## Four patterns

| # | Pattern | What it enables | Type |
|---|---------|----------------|------|
| 1 | [AI Assistant on Dashboards](docs/pattern-1-extension-proxy.md) | Ask questions about chart data in natural language | Qlik integration |
| 2 | [LLM in Qlik Expressions](docs/pattern-2-sse-expressions.md) | Use LLM output in chart expressions (and load scripts, with a different call) | Qlik integration |
| 3 | [Ask Your Documents](docs/pattern-3-rag-documents.md) | Query internal PDF documents using natural language | Standalone RAG pipeline |
| 4 | [AI Client via MCP](docs/pattern-4-mcp-server.md) | Let an AI assistant work with a Qlik Sense deployment through its APIs | Qlik integration |

---

## High-level architecture

```mermaid
graph LR
    QS["Qlik Sense\nEnterprise on Windows"]

    QS -->|"① Extension + Proxy"| P1["LLM API\n(local or remote)"]
    QS -->|"② SSE gRPC"| P2["LLM Server\n(OpenAI-compatible)"]
    QS -->|"④ MCP server"| P4["AI client\n(MCP-capable)"]

    P3["③ RAG Pipeline\nPDFs → Vector DB → LLM\n(standalone)"]
```

Patterns 1, 2 and 4 integrate directly with the Qlik Engine. Pattern 3 is a standalone pipeline with no dependency on Qlik Sense, included here as a practical exploration of the RAG architecture behind document AI systems.

---

## Screenshots

Screenshots of each pattern running in Qlik Sense are planned for a future update. Stay tuned to the [`screenshots/`](screenshots/) folder.

---

## What I tried it with

Informal, manual testing only. There are no automated tests, no version matrix and no load tests.

- Patterns 1 to 3 were first built in 2024 and run on client-managed Qlik Sense releases from 2024 to early 2025, kept current with each release.
- Pattern 4 was tested on 2026 releases of Qlik Sense Enterprise on Windows, with Claude Code and Claude Desktop as the MCP clients. Only Claude Code showed the out-of-band confirmation dialog; Claude Desktop did not.
- Local models through [LM Studio](https://lmstudio.ai) and [Ollama](https://ollama.ai): Mistral 7B Instruct for the 2024 server-side extension work, and Ministral 3 (3B and 8B) for the Pattern 1 local route.
- The Anthropic Claude API.

I did not record exact Qlik Sense version numbers.

---

## About this repository

This project was first built in 2024 on my own laptop and shown internally to colleagues. I gathered and published it here in 2026. It did not exist on GitHub earlier.

I am an architect who builds. I build with AI coding assistants (Claude Code), designing, reviewing and testing the result. The text and diagrams here were also written with AI assistance and reviewed by me.

- This is not a supported Qlik product and not Qlik advice.
- No warranty of any kind. Use it at your own risk.
- If you send data to a remote model, it leaves your environment.
- All rights reserved on this documentation. The code behind Patterns 1 and 3 is public on GitHub under the MIT licence. The Pattern 2 plugin is archived and not published. The Pattern 4 code is private and proprietary.

---

## A note on model choice

I tried local, quantized models, including Mistral 7B Instruct from Hugging Face (2024) and Ministral 3. They keep all data on-premises, but local models are slow and verbose on modest hardware, and I did not measure performance.

I preferred [Claude](https://claude.ai) (Anthropic) for reasoning quality and instruction following. That is a personal, informal impression, not a controlled comparison, and not a sponsored recommendation.

If your constraints allow an external API call, Claude is what I would reach for first.

---

## Author

Miguel A. Baeyens · [linkedin.com/in/mabaeyens](https://linkedin.com/in/mabaeyens)
