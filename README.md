# Microsoft Foundry — Reasoning Model PTU Sizing Calculator

**Live Calculator:** [https://maxbush6299.github.io/foundry-ptu-calculator/](https://maxbush6299.github.io/foundry-ptu-calculator/)

> **Important Disclaimer — Planning Approximation Only (Not a Guarantee)**
>
> This calculator is an independent planning aid that provides **approximate Provisioned Throughput Unit (PTU) sizing estimates only**. It is **not** an official Microsoft quote, service-level commitment, or guarantee of realized throughput, token/request latency, regional capacity availability, or Azure pricing/cost. Actual PTU consumption varies with prompt length distribution, cache hit behavior, reasoning effort, concurrency bursts, and model version updates. Always benchmark representative production traffic against a live deployment and verify real-time regional quota and capacity in the Microsoft Foundry portal before purchasing PTU Reservations.

## Overview & Capabilities

- **42 Azure OpenAI & Foundry Partner Reasoning Models:** Built-in sizing profiles spanning OpenAI reasoning families (`o`-series, GPT-5, GPT-6+) and Microsoft Foundry partner reasoning models (Anthropic Claude, DeepSeek, Fireworks, and more), including minimum PTU floors and increment steps.
- **Output-to-Input Ratio & GPT-6+ Normalized Token Pricing:** Models asymmetric output token weighting alongside GPT-6+ normalized token conversion rules and prompt cache hit discounts.
- **Hidden `reasoning_tokens` Sensitivity:** Explicitly accounts for internal chain-of-thought `reasoning_tokens` billed and metered as output load—preventing under-sizing on reasoning-heavy workloads.
- **Azure Portal `PT1M` Metrics Lookup Guide:** Step-by-step guidance for pulling 1-minute (`PT1M`) peak request and token telemetry from Azure Monitor to ground sizing inputs in real traffic rather than averages.
- **Multi-Workload Portfolio & Export:** Combine multiple workloads into a consolidated PTU sizing portfolio and export clean summaries to **Markdown**, **CSV**, or print-ready **PDF**.
- **100% Client-Side Offline HTML:** Single self-contained `index.html` with zero external runtime dependencies, zero network calls, and zero telemetry—open directly in any modern browser online or offline.

## Official Microsoft Learn Documentation

- [Provisioned Throughput (PTU) Sizing Guidance](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/provisioned-throughput-sizing)
- [Reasoning Models in Azure OpenAI](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/reasoning)
- [Prompt Caching in Azure OpenAI](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching)
- [Azure OpenAI Monitoring Data Reference](https://learn.microsoft.com/en-us/azure/foundry/openai/monitor-openai-reference)
- [Fireworks Model Catalog — Provisioned Throughput Units (PTU)](https://learn.microsoft.com/en-us/azure/foundry/how-to/fireworks/fireworks-model-catalog#provisioned-throughput-units-ptu)