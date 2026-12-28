# Ramzi Alashmali

I build simulation and video search tools. I like being able to show the exact input, frame, or event behind a result.

![Three project outputs. CausalForge plots a coffee shop's cash at two cup prices. Video RAG's calibration frame reads TARGET PRESSURE 42 PSI. The WPMS trace shows entry at 2 seconds and exit at 10 seconds.](assets/work-samples.png)

- **[CausalForge](https://github.com/RAMZI0TO99/causalforge)** — In the coffee-shop preset, raising the price from \$5.75 to \$6.50 puts cash ahead early. By week 26, the higher-price run ends with about \$9,000 in reserve versus \$25,300 at the original price. [Open the comparison](https://rzo0to99-causalforge.static.hf.space/#s=eyJpZCI6ImNvZmZlZS1zaG9wLXByaWNpbmciLCJsZXZlcnMiOnsiY3VwX3ByaWNlIjo2LjV9LCJwYXRjaGVzIjpbXX0)
- **[Video RAG](https://github.com/RAMZI0TO99/video-rag)** — Look for `TARGET PRESSURE 42 PSI` in the calibration clip. The card appears at `00:06`. [Try the timestamp check](https://github.com/RAMZI0TO99/video-rag/blob/main/docs/PORTFOLIO_EVIDENCE.md#calibration-clip)
- **[Workplace Tracking (WPMS)](https://github.com/RAMZI0TO99/WPMS)** — The camera-free example logs `ENTRY` at +2 s and `EXIT` at +10 s for track 7. [Run the trace](https://github.com/RAMZI0TO99/WPMS#synthetic-trace-demo)

### Merged upstream

- [Accelerate #4683](https://github.com/huggingface/accelerate/pull/4683) corrected the last-batch calculation for sized samplers.
- [Transformers #52423](https://github.com/huggingface/transformers/pull/52423) enabled native `scatter_reduce` with `sum` on OpenVINO 2026.5 and later.
- [mcp-go #1624](https://github.com/mark3labs/mcp-go/pull/1624) isolated OpenTelemetry tests from the host sampler.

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
