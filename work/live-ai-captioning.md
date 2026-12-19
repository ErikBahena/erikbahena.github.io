# Live AI captioning and speech recognition

Erik Bahena started AI captioning at Invintus Media in 2023 and shipped live AI captions for its government video platform: streaming speech recognition that writes HLS WebVTT caption tracks aligned to the video.

- Role: Started the company's AI captioning in 2023; built and shipped the production work below
- Dates: March 2023 to present
- Stack: Python, Whisper, streaming speech recognition (ASR), HLS WebVTT, Redis, BullMQ, Amazon S3 and SQS; research: PyTorch, ONNX Runtime, CUDA, Core ML, Rust
- Status: Production (live captions, name correction, translated captions). Research items are labeled pre-release.
- Proof: Private employer code

## The problem

Public meetings need captions so deaf and hard-of-hearing viewers can follow them, live and afterwards. Speech recognition (ASR) on government meetings has its own failure modes: people talking over each other, long agendas, and local place names, people's names and legal terms that general-purpose models get wrong. Live captions also have to stay in step with the video they belong to.

## What Erik built

### In production

- **2023 to 2024:** he started AI captioning at the company with a Whisper service captioning live HLS streams into WebVTT and SRT, then a Redis/BullMQ GPU transcription queue with Amazon S3 and SQS integration.
- **Live AI captions:** he shipped live AI captioning for the platform: CPU streaming speech recognition writing HLS WebVTT tracks aligned to the video, with caption-health alerting. The [live transcoding service](https://erikbahena.github.io/work/live-hls-transcoder) carries these captions.
- **Names and agenda terms:** he raised recognition of local names and agenda terms from 75% to 90% on a benchmark meeting with engine-specific biasing and phonetic respelling, and shipped production name correction with zero false changes across 1.6M words of test transcripts.
- **Translated captions:** he led the production launch of translated closed captions in the company's broadcast operations console, Control Center, including per-player caption-language settings and a redesigned media-asset manager.
- **NDI broadcast workflows:** he built a macOS live-captioning app for NDI broadcast workflows with on-device speech recognition, later rebuilt natively in Rust (the Rust version is not yet released).

[Diagram: Diagram of the live AI captioning path]

The live captioning path. The captions travel in the HLS stream next to the video.

### Measurement

- He built an in-domain speech-recognition benchmark with a verified reference transcript and used it to compare 20+ engine configurations. It became the release gate for caption changes.
- He built an end-to-end live-caption benchmark harness on cloud instances (CPU, word error rate per minute, caption lag) and a review site comparing three captioning approaches word by word.
- He designed a reproducible speech-recognition benchmark on 23.8 hours of meeting audio, with bootstrap confidence intervals and live-latency measurement, which caught two engine bugs.

### Research (pre-release)

- **Fine-tuning, not yet released:** he fine-tuned a streaming speech-recognition model on 260+ hours of domain audio, cutting held-out word error rate 35% while keeping it real-time on Apple's Neural Engine.
- **On-device model, not yet released:** he ported a 0.6B-parameter streaming speech model to Apple's Neural Engine (Core ML and Rust) for real-time on-device captions, word-for-word identical to the reference model.
- **GPU serving, load test:** he built a batched GPU speech-recognition server (ONNX Runtime, CUDA Graphs) that handled 128 concurrent real-time caption streams on a single NVIDIA T4 in a synthetic load test.

## Results

- Live AI captions in production, aligned to the video, with health alerting.
- Local names and agenda terms: 75% to 90% recognition on a benchmark meeting; production name correction with zero false changes across 1.6M words of test transcripts.
- Translated closed captions launched in production, with per-player caption-language settings.
- Pre-release: held-out word error rate cut 35% by fine-tuning; 128 concurrent real-time streams on one T4 in a load test.

## Hard parts and decisions

### A benchmark gates every caption change

Caption quality is easy to argue about and hard to see. The in-domain benchmark, built on a verified reference transcript, turns each proposed change into a number before it ships; it is the release gate for caption changes.

### Names, without false corrections

A wrong "correction" is worse than a missed one, because it puts a confident error on screen. The production name correction is measured on false changes: zero across 1.6M words of test transcripts.

### Labels on every number

Load tests, single-meeting benchmarks and unreleased models are labeled as such here. The 128-stream figure is a synthetic load test, the 75% to 90% figure comes from one benchmark meeting, and the fine-tuned and on-device models are not yet released.

## Related work

- [Live video transcoding service](https://erikbahena.github.io/work/live-hls-transcoder)
- [AI audio description](https://erikbahena.github.io/work/ai-audio-description)

Canonical URL: https://erikbahena.github.io/work/live-ai-captioning
Last updated: 2026-12-18
