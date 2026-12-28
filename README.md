![Ramzi Alashmali. An orange light path connects an optical prism, film frames, and a tracking grid.](assets/portfolio-cover.jpg)

**I build ML tools with results you can inspect.** See the equations behind a simulation, jump to the moment behind a video search result, or reproduce an evaluation failure.

### Projects

- **[CausalForge](https://github.com/RAMZI0TO99/causalforge)** turns written scenarios into simulations with inspectable equations. **[Try it live](https://rzo0to99-causalforge.static.hf.space/)** · [Walkthrough](https://www.youtube.com/watch?v=Yfs_stjMHrA) · [Release](https://github.com/RAMZI0TO99/causalforge/releases/latest)
- **[Video RAG](https://github.com/RAMZI0TO99/video-rag)** finds moments by what is shown, spoken, or heard in a video. **[See the calibration clip](https://github.com/RAMZI0TO99/video-rag/blob/main/docs/PORTFOLIO_EVIDENCE.md#calibration-clip)** · [Validation](https://github.com/RAMZI0TO99/video-rag/actions/workflows/request-validation.yml) · [Release](https://github.com/RAMZI0TO99/video-rag/releases/latest)
- **[Workplace Tracking (WPMS)](https://github.com/RAMZI0TO99/WPMS)** turns camera observations into presence sessions you can review. **[Run the camera-free trace](https://github.com/RAMZI0TO99/WPMS#synthetic-trace-demo)** · [Release](https://github.com/RAMZI0TO99/WPMS/releases/latest)

### Selected open-source fixes

- **[Accelerate #4683](https://github.com/huggingface/accelerate/pull/4683)** corrected the last-batch remainder calculation for sized samplers.
- **[Transformers #52423](https://github.com/huggingface/transformers/pull/52423)** enabled native `scatter_reduce` with `sum` on OpenVINO 2026.5 and later.
- **[mcp-go #1624](https://github.com/mark3labs/mcp-go/pull/1624)** isolated OpenTelemetry tests from the host sampler.

<details>
<summary>More contributions and engineering notes</summary>

**Merged**

- [Haystack #13093](https://github.com/deepset-ai/haystack/pull/13093) added runtime progress-bar control across supported pipelines.
- [Agno #11362](https://github.com/agno-agi/agno/pull/11362) corrected DuckDB full-text result ordering by relevance.
- [FastEmbed #853](https://github.com/qdrant/fastembed/pull/853) added validation for inconsistent safetensors tensor sizes.

**Open**

- [Inspect #7629](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7629) handles streaming rescoring when an eval log has fewer saved samples than planned.
- [vLLM #78272](https://github.com/vllm-project/vllm/pull/78272) aborts the active speech-to-text request during temperature fallback when the client cancels.

**Engineering notes**

- Evaluation logs · [Pairing saved samples](https://github.com/EleutherAI/lm-evaluation-harness/discussions/4052#discussioncomment-20842365) and [recording per-call latency and tokens](https://github.com/openai/evals/discussions/1416#discussioncomment-20843047).
- Inference · [Handling turns in vLLM realtime transcription](https://github.com/QwenLM/Qwen3-ASR/discussions/179#discussioncomment-20842489) and [configuring direct KEDA scaling in KServe](https://github.com/kserve/kserve/discussions/4467#discussioncomment-20843065).
- Benchmarking · [Exporting offline HTML reports in GuideLLM](https://github.com/vllm-project/guidellm/discussions/797#discussioncomment-20842658).

</details>

<details>
<summary>Research and other projects</summary>

- [Risk-Controlled TTA](https://github.com/RAMZI0TO99/risk-controlled-tta) studies test-time adaptation for vision-language models with source-only calibration and a locked held-out protocol. [v0.3.2 release](https://github.com/RAMZI0TO99/risk-controlled-tta/releases/tag/v0.3.2)
- [Beyond Uncertainty](https://github.com/RAMZI0TO99/beyond-uncertainty) studies how assumptions about data and models affect learned world models.
- [Real-Time Market Lakehouse](https://github.com/RAMZI0TO99/realtime-market-lakehouse) explores anomaly detection with Kafka, Spark, and Delta Lake.
- [AuditMind](https://github.com/RAMZI0TO99/AuditMind) explores contract review with document processing, retrieval, and policy checks.

</details>
