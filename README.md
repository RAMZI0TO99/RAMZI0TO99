<h1 align="center">Ramzi Alashmali</h1>

<p align="center"><strong>Applied ML systems · Model evaluation · Inference</strong></p>

<p align="center">I build video retrieval and simulation tools and contribute fixes to the software used to train, serve, and evaluate models.</p>

<p align="center">
  <a href="#selected-projects">Projects</a> ·
  <a href="#upstream-work">Upstream work</a> ·
  <a href="#engineering-notes">Engineering notes</a>
</p>

## Selected projects

### [CausalForge](https://github.com/RAMZI0TO99/causalforge)

Build system-dynamics models from plain-language scenarios, inspect the equations and feedback loops, and compare outcomes with browser-based simulation.

[Try the live demo](https://rzo0to99-causalforge.static.hf.space/) · [Walkthrough](https://www.youtube.com/watch?v=Yfs_stjMHrA) · [v1.1.0 release](https://github.com/RAMZI0TO99/causalforge/releases/tag/v1.1.0)

<p align="center">
  <a href="https://rzo0to99-causalforge.static.hf.space/">
    <img src="https://raw.githubusercontent.com/RAMZI0TO99/causalforge/v1.1.0/assets/screenshots/03-phase-portrait.png" width="560" alt="CausalForge showing a phase portrait and adjustable inputs for comparing two simulation outcomes.">
  </a>
</p>

- **[Video RAG](https://github.com/RAMZI0TO99/video-rag)** provides timestamped video search and chat across frames, speech, and audio cues. [Calibration clip](https://github.com/RAMZI0TO99/video-rag/blob/main/docs/PORTFOLIO_EVIDENCE.md) · [Validation workflow](https://github.com/RAMZI0TO99/video-rag/actions/workflows/request-validation.yml) · [v0.2.0 release](https://github.com/RAMZI0TO99/video-rag/releases/tag/v0.2.0)
- **[Workplace Tracking (WPMS)](https://github.com/RAMZI0TO99/WPMS)** is a computer vision prototype that tracks people across frames and records entry and exit events for review in Streamlit. [Synthetic trace demo](https://github.com/RAMZI0TO99/WPMS/blob/main/docs/PORTFOLIO_EVIDENCE.md) · [v0.2.0 release](https://github.com/RAMZI0TO99/WPMS/releases/tag/v0.2.0)

## Upstream work

### Merged contributions

- **[Accelerate #4683](https://github.com/huggingface/accelerate/pull/4683)** uses the length of a sized sampler to calculate the final-batch remainder.
- **[Transformers #52423](https://github.com/huggingface/transformers/pull/52423)** enables native `scatter_reduce` with `sum` on OpenVINO 2026.5 and later.
- **[mcp-go #1624](https://github.com/mark3labs/mcp-go/pull/1624)** makes OpenTelemetry span-recording tests independent of the host sampler.

<details>
<summary>More merged contributions</summary>

- [Haystack #13093](https://github.com/deepset-ai/haystack/pull/13093) added runtime progress-bar control across supported pipelines.
- [Agno #11362](https://github.com/agno-agi/agno/pull/11362) corrected DuckDB full-text result ordering by relevance.
- [FastEmbed #853](https://github.com/qdrant/fastembed/pull/853) added validation for inconsistent safetensors tensor sizes.

</details>

### Open pull requests

- **[Inspect #7629](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7629)** handles streaming rescoring when an eval log has fewer saved samples than planned.
- **[vLLM #78272](https://github.com/vllm-project/vllm/pull/78272)** aborts the active speech-to-text request during temperature fallback when the client cancels.

## Engineering notes

- **Evaluation logs** · [Pairing saved samples](https://github.com/EleutherAI/lm-evaluation-harness/discussions/4052#discussioncomment-20842365) and [recording per-call latency and tokens](https://github.com/openai/evals/discussions/1416#discussioncomment-20843047).
- **Inference** · [Handling turns in vLLM realtime transcription](https://github.com/QwenLM/Qwen3-ASR/discussions/179#discussioncomment-20842489) and [configuring direct KEDA scaling in KServe](https://github.com/kserve/kserve/discussions/4467#discussioncomment-20843065).
- **Benchmarking** · [Exporting offline HTML reports in GuideLLM](https://github.com/vllm-project/guidellm/discussions/797#discussioncomment-20842658).

## Research and data systems

- **[Risk-Controlled TTA](https://github.com/RAMZI0TO99/risk-controlled-tta)** studies test-time adaptation for vision-language models with source-only calibration and a locked held-out protocol. [v0.3.2 release](https://github.com/RAMZI0TO99/risk-controlled-tta/releases/tag/v0.3.2)
- **[Beyond Uncertainty](https://github.com/RAMZI0TO99/beyond-uncertainty)** studies failures in learned world models arising from data and model assumptions.

<details>
<summary>More systems projects and tools</summary>

- [Real-Time Market Lakehouse](https://github.com/RAMZI0TO99/realtime-market-lakehouse) explores anomaly detection with Kafka, Spark, and Delta Lake.
- [AuditMind](https://github.com/RAMZI0TO99/AuditMind) explores contract review with document processing, retrieval, and policy checks.

`Python` · `PyTorch` · `FastAPI` · `Qdrant` · `TypeScript` · `Streamlit` · `Kafka` · `Spark` · `Delta Lake` · `Docker`

</details>
