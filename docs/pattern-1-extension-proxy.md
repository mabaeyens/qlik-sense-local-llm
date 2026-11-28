# Pattern 1: AI Assistant on Dashboards

## Business problem

Users want to ask questions about the data in their Qlik Sense dashboards without leaving the application. The question should be answered in the context of the actual data visible on screen, not a generic LLM response.

**Example:** A sales manager opens a revenue-by-region chart and asks: *"Which regions are underperforming compared to last quarter, and what could be causing it?"*

The extension extracts the actual chart data from the Qlik engine and sends it to the LLM as context. The answer is grounded in the numbers on screen.

---

## Architecture

```mermaid
sequenceDiagram
    participant User
    participant Ext as Visualization Extension<br/>(browser)
    participant Proxy as Local HTTPS Proxy<br/>(configurable port)
    participant LLM as LLM API<br/>(local or remote)

    User->>Ext: Selects chart + types question
    Ext->>Ext: Extracts chart data from Qlik Engine API
    Ext->>Proxy: POST /api/anthropic<br/>(chart data + question)
    Proxy->>LLM: Forwards request, adding the<br/>API key it holds server-side
    LLM-->>Proxy: Response
    Proxy-->>Ext: Response
    Ext-->>User: Displays analysis in panel
```

---

## Why the proxy?

Qlik Sense on Windows runs in a browser. Browsers enforce **[CORS (Cross-Origin Resource Sharing)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)** restrictions: a page served from `https://qlik-server` cannot call `https://api.anthropic.com` or any other external API directly unless an administrator allowlists it, and a key held in the browser would be exposed. The extension therefore requires the proxy.

A local HTTPS proxy running on the Qlik server (or on the client machine) solves this: the browser calls the proxy's HTTPS URL, which is allowed, and the proxy forwards the request to the LLM API.

This is the key architectural constraint that makes the proxy mandatory for browser-based Qlik extensions, and it applies to any LLM API, not just Anthropic.

---

## Components

| Component | Role | Technology |
|-----------|------|-----------|
| Visualization Extension | Captures chart data, renders the AI panel, sends requests | JavaScript (Qlik RequireJS) |
| Local HTTPS Proxy | Bridges the CORS gap, forwards requests to the LLM | Node.js / Express |
| LLM API | Generates natural language analysis from chart data | Anthropic Messages API (hosted) or an OpenAI-format local server such as Ollama |

---

## Data flow

1. The user selects a visualization and types a question in the extension panel.
2. The extension calls the Qlik Engine API to extract the current chart data (rows, dimensions, measures).
3. The data is formatted into a prompt and sent to the local proxy via HTTPS POST. The request carries no API key.
4. The proxy validates the caller's Qlik session, then forwards the request to the LLM API, adding the API key it holds itself.
5. The LLM response is returned through the proxy and rendered in the extension panel.

---

## Key considerations

**API key handling:** Since extension v0.5.0 the key is no longer in the browser. The proxy holds the Anthropic API key server-side, loaded from its own environment file at start-up. It builds the outbound headers itself, so any `x-api-key` or `authorization` header a client sends is dropped rather than forwarded. The key never appears in the Qlik app or in the extension settings. Anyone with access to the proxy machine's environment can still read it.

**Data volume:** Qlik charts can return thousands of rows. The extension caps the data it fetches from a chart (50,000 cells by default, set in its config file) and truncates larger tables with a notice, before sending data to avoid exceeding model token limits.

**SSL certificates:** The proxy must run on HTTPS. Qlik Sense is served over HTTPS, and browsers block mixed content-calls from a secure page to an HTTP endpoint are rejected before leaving the browser. This makes HTTPS a functional requirement, not just a security choice.

In this project, self-signed certificates are used to minimise cost and setup overhead. In a corporate deployment, the proxy can use certificates issued by the organisation's own CA, already trusted in the Windows root certificate store, which removes the manual browser trust step. Either way, HTTPS also ensures that the API key and chart data, which may be confidential, are not transmitted in plaintext over the local network.

**Port:** The proxy port is configurable via environment variable (default: 3000). The allowed origin (your Qlik Sense server URL) is also configured at the proxy level to restrict CORS access.

**Model selection:** The hosted route uses the Anthropic Messages API, and the proxy only accepts model names on an allowlist of named Claude models (configurable). The local route speaks the OpenAI format to Ollama. Other providers would need changes to the proxy. Faster, lower-cost models are well suited for interactive use given the conversational latency expectations.

---

## Prerequisites

- Qlik Sense Enterprise on Windows (Qlik Sense Desktop is not covered here: I did not test it with the current proxy)
- Node.js runtime on the machine running the proxy
- Access to an LLM: the Anthropic API, or a local Ollama server
- Browser trust configured for the self-signed SSL certificate

---

## Limitations and scaling considerations

**On-premises scaling:** This pattern was designed for individual or small-team use. Scaling it to many concurrent users introduces practical constraints: each LLM request can take several seconds, and LLM API rate limits impose an upper bound on throughput. Since proxy v2 the proxy validates the caller's Qlik session, limits concurrent requests, and applies a per-IP rate limit (default 120 per minute). It targets individual or small-team use and I have not load-tested it at organisation scale. For organization-wide deployment, review it against your own requirements.

**Context scope:** The extension sends the selected chart's hypercube, up to a cap of 50,000 cells set in the extension's config file, plus the app's table and field names. That is a narrow slice of the full application context: it does not include business logic defined elsewhere in the app. [Qlik Answers](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikAnswers/Qlik-Answers.htm) is a different, Qlik Cloud product, and I make no claim here about how it uses app context. For analytical questions that need broader application context, this architecture has inherent limitations.

**Next steps:** A natural extension of this pattern is to combine chart-level context with document-level knowledge through RAG (Retrieval-Augmented Generation). Ideas for this approach are developed in [Pattern 3](pattern-3-rag-documents.md).
