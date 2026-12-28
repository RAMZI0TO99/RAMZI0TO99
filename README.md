# Ramzi Alashmali

I build and test systems for multimodal retrieval, simulation, and model evaluation. My open-source work focuses on reproducible failures and fixes in model training, serving, and scoring.

## Featured projects

### [CausalForge](https://github.com/RAMZI0TO99/causalforge)

A browser workbench that turns plain-language scenarios into checked ODE models. Inspect equations and feedback loops, then compare outcomes with what-if simulations and Monte Carlo runs.

[Live demo](https://rzo0to99-causalforge.static.hf.space/) · [Walkthrough](https://www.youtube.com/watch?v=Yfs_stjMHrA) · [v1.1.0 release](https://github.com/RAMZI0TO99/causalforge/releases/tag/v1.1.0)

### [Video RAG](https://github.com/RAMZI0TO99/video-rag)

Local-first video search and chat across frames, speech, and audio cues. A nine-second calibration clip gives reviewers known timestamps to check.

[Calibration clip and demo](https://github.com/RAMZI0TO99/video-rag/blob/main/docs/PORTFOLIO_EVIDENCE.md) · [Validation workflow](https://github.com/RAMZI0TO99/video-rag/actions/workflows/request-validation.yml) · [v0.2.0 release](https://github.com/RAMZI0TO99/video-rag/releases/tag/v0.2.0)

### [Workplace Tracking (WPMS)](https://github.com/RAMZI0TO99/WPMS)

A computer vision prototype that connects detections to tracked identities and entry and exit events. The Streamlit dashboard shows those events, and the synthetic trace demonstrates the entry and exit logic.

[Synthetic trace demo](https://github.com/RAMZI0TO99/WPMS/blob/main/docs/PORTFOLIO_EVIDENCE.md) · [v0.2.0 release](https://github.com/RAMZI0TO99/WPMS/releases/tag/v0.2.0)

## Merged upstream contributions

- [Accelerate #4683](https://github.com/huggingface/accelerate/pull/4683) uses the length of a sized sampler to calculate the final-batch remainder.
- [Transformers #52423](https://github.com/huggingface/transformers/pull/52423) enables native `scatter_reduce` with `sum` on OpenVINO 2026.5 and later.
- [mcp-go #1624](https://github.com/mark3labs/mcp-go/pull/1624) makes OpenTelemetry span-recording tests independent of the host sampler.
- [Haystack #13093](https://github.com/deepset-ai/haystack/pull/13093) added runtime progress-bar control across supported pipelines.
- [Agno #11362](https://github.com/agno-agi/agno/pull/11362) corrected DuckDB full-text result ordering by relevance.
- [FastEmbed #853](https://github.com/qdrant/fastembed/pull/853) added validation for inconsistent safetensors tensor sizes.

## Open pull requests

- [Inspect #7629](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7629) handles streaming rescoring when an eval log has fewer saved samples than planned.
- [vLLM #78272](https://github.com/vllm-project/vllm/pull/78272) aborts the active speech-to-text request during a temperature-fallback retry when the client cancels.

## Community troubleshooting

- [Pairing saved evaluation samples](https://github.com/EleutherAI/lm-evaluation-harness/discussions/4052#discussioncomment-20842365) and [recording per-call latency and tokens](https://github.com/openai/evals/discussions/1416#discussioncomment-20843047).
- [Handling turns in vLLM's realtime speech transcription](https://github.com/QwenLM/Qwen3-ASR/discussions/179#discussioncomment-20842489).
- [Exporting offline HTML reports in GuideLLM](https://github.com/vllm-project/guidellm/discussions/797#discussioncomment-20842658).
- [Configuring direct KEDA scaling in KServe](https://github.com/kserve/kserve/discussions/4467#discussioncomment-20843065).

## Research and data systems

- [Risk-Controlled TTA](https://github.com/RAMZI0TO99/risk-controlled-tta) studies test-time adaptation for vision-language models with source-only calibration and a locked held-out protocol. [v0.3.2 release](https://github.com/RAMZI0TO99/risk-controlled-tta/releases/tag/v0.3.2)
- [Beyond Uncertainty](https://github.com/RAMZI0TO99/beyond-uncertainty) studies how data and model assumptions contribute to failures in learned world models.
- [Real-Time Market Lakehouse](https://github.com/RAMZI0TO99/realtime-market-lakehouse) explores Kafka, Spark, Delta Lake, and anomaly detection in a streaming pipeline.
- [AuditMind](https://github.com/RAMZI0TO99/AuditMind) explores contract review with document processing, retrieval, and policy checks.

## Core stack

`Python` · `PyTorch` · `FastAPI` · `Qdrant` · `TypeScript` · `Streamlit` · `Kafka` · `Spark` · `Delta Lake` · `Docker`
