# Work

Systems Erik Bahena designed and built, what changed, and how it was measured. Each case study says whether the work is in production, open source, pre-launch or independent.

## Case studies

- [Live video transcoding service](https://erikbahena.github.io/work/live-hls-transcoder)Production service that turns live encoder feeds into multi-bitrate HLS. Owned for 3+ years, ~100 releases; stream startup cut from a ~22 s production median to ~8 s in production-configuration tests.
- [toMp4.js](https://erikbahena.github.io/work/tomp4)Open-source, zero-dependency JavaScript library (npm `@invintusmedia/tomp4`) that remuxes MPEG-TS, fMP4 and HLS to MP4 with frame-accurate clipping. 38 releases, 8,000+ npm downloads.
- [Embeddable HLS video player](https://erikbahena.github.io/work/accessible-hls-player)Co-led the ground-up rewrite of an embeddable HLS player (React, XState, hls.js, strict TypeScript, Shadow DOM, Vite), now in production; led its accessibility remediation toward WCAG 2.1 AA.
- [Live AI captioning and speech recognition](https://erikbahena.github.io/work/live-ai-captioning)Production live captions from CPU streaming speech recognition, written as HLS WebVTT aligned to the video, with caption-health alerting. Local-name recognition raised from 75% to 90% on a benchmark meeting.
- [On-prem GPU Kubernetes cluster and CI](https://erikbahena.github.io/work/gpu-kubernetes-platform)GitOps for an on-prem K3s cluster with 8× NVIDIA V100 (Argo CD, KEDA scale-to-zero, Kueue), an elastic GPU pool with about 2.5× the estimated capacity, and a CI gate cut from 31 minutes to under 30 seconds.
- [AI audio description](https://erikbahena.github.io/work/ai-audio-description)Pre-launch. AI audio-description engine for government meeting video (vision-language models, cross-model verification, neural text-to-speech) with measurement-gated publishing, plus an authoring app and player playback.
- [Herd-management web app](https://erikbahena.github.io/work/herd-management-app)Independent project. A bilingual herd-management web app in daily production use at a working dairy; a row-level-security rewrite cut a dashboard query from 10.5 ms to 4.5 ms.
- [Rust live-video engine](https://erikbahena.github.io/work/rust-live-video-engine)Pre-launch. A horizontally scalable live-video engine in Rust and GStreamer: RTMP/SRT ingest, GPU adaptive-bitrate HLS, WebRTC previews and a Kubernetes fleet with automatic failover.

## Independent projects

Smaller projects outside Invintus Media.

### WAC Search

A public search tool for Washington child-care regulations, with a fine-tuned BERT-mini intent model that runs entirely in the browser (ONNX, Transformers.js) and asks for clarification instead of guessing. [Live site](https://wac-search.vercel.app), [source on GitHub](https://github.com/ErikBahena/WAC-Search).

### GroceryNLP

A 0.6 MB on-device language model (PyTorch to INT8 ONNX) that turns spoken grocery requests into structured lists in the browser and on mobile, evaluated on held-out adversarial phrasing. [Live demo](https://erikbahena.github.io/GroceryNLP/), [source on GitHub](https://github.com/ErikBahena/GroceryNLP).

### INT8 attention kernel for Apple MLX

A fused INT8 attention kernel written in Metal for Apple MLX, 2.5–5.8× faster than MLX's built-in attention on long sequences.

### Video diffusion model ported to Apple MLX

A 19B-parameter video diffusion model ported from CUDA to Apple MLX, with output matching the original CUDA pipeline's output to within numerical noise.

### MCP servers and tools for AI agents

- [SignalGrid](https://github.com/ErikBahena/signalgrid-mcp): a remote MCP server (Streamable HTTP and a stdio bridge, 9 tools, TypeScript and Python SDKs) for DNS-based tech-stack detection and job data from seven public ATS APIs, listed in three MCP directories.
- trestle: a zero-dependency Rust MCP server for coding agents (509 KB, ~3 ms startup) that flags optimization plateaus and rejects mock-only test gates.
- [reconstructions](https://github.com/ErikBahena/reconstructions): an open-source memory library for AI agents (salience, decay, consolidation) with an MCP server, a Claude Code hook and 461 tests.
- A Playwright browser layer for LLM agents: semantic snapshots, stable element references, change tracking and an MCP server, with 135 tests.
- [transcript-ai](https://github.com/ErikBahena/transcript-ai): local-LLM topic segmentation for video transcripts (embedding DeepTiling and Ollama), with a [published write-up](https://medium.com/@erikjbahena/turn-video-transcripts-into-insightful-data-using-ai-ba058b51d0a7).

### TrimBox

A browser-only print-preflight tool and Figma plugin (PNG pHYs/CRC32 rewriting, PDF TrimBox/BleedBox stamping), built and launched in two days with Polar.sh checkout and license keys. [Product page](https://trimbox-print.vercel.app).

Canonical URL: https://erikbahena.github.io/work
Last updated: 2026-12-18
