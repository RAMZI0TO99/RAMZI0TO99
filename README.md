<p><img src="assets/ramzi-wordmark.png" width="600" alt="Ramzi Alashmali. An illustrated open window with a path that branches."></p>

I’m Ramzi, an applied ML engineer. I like starting with a question I’m curious about and building a tool around it. I share demos so you can see the choices I made and try the result yourself.

### Selected work

<p>
  <a href="https://github.com/RAMZI0TO99/causalforge"><img src="assets/causalforge-card.png" width="264" alt="CausalForge · What-if simulation"></a>
  <a href="https://github.com/RAMZI0TO99/video-rag"><img src="assets/video-rag-card.png" width="264" alt="Video RAG · Search inside video"></a>
  <a href="https://github.com/RAMZI0TO99/WPMS"><img src="assets/workplace-tracking-card.png" width="264" alt="Workplace Tracking · Presence from video"></a>
</p>

- **CausalForge** keeps the equations and feedback loops visible while you try different inputs. I built the simulator so you can follow an outcome back to the model that produced it. [Try the coffee-shop scenario](https://rzo0to99-causalforge.static.hf.space/#s=eyJpZCI6ImNvZmZlZS1zaG9wLXByaWNpbmciLCJsZXZlcnMiOnsiY3VwX3ByaWNlIjo2LjV9LCJwYXRjaGVzIjpbXX0)
- **Video RAG** combines search across frames, speech, and sound. [Seham Al-Damari](https://github.com/sihamaness22-design) and I built it so a search result can take you back to the moment in the video. [Try the timestamp example](https://github.com/RAMZI0TO99/video-rag/blob/main/docs/PORTFOLIO_EVIDENCE.md#calibration-clip)
- **Workplace Tracking** puts a small state machine between the camera tracker and a review dashboard. I built it to show when repeated sightings become a presence session. [Run the camera-free demo](https://github.com/RAMZI0TO99/WPMS#synthetic-trace-demo)

### Open source

My merged work includes [a last-batch fix in Accelerate](https://github.com/huggingface/accelerate/pull/4683), [native OpenVINO reduction support in Transformers](https://github.com/huggingface/transformers/pull/52423), and [an OpenTelemetry test fix in mcp-go](https://github.com/mark3labs/mcp-go/pull/1624).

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
