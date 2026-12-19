# Erik Bahena

Software Engineer | Live Video Streaming | Speech Recognition | Applied AI
Seattle, WA | [Contact](https://erikbahena.github.io/contact)
[linkedin.com/in/erikbahena](https://linkedin.com/in/erikbahena) | [github.com/ErikBahena](https://github.com/ErikBahena) | [erikbahena.github.io](https://erikbahena.github.io)

[Download the résumé as a PDF](https://erikbahena.github.io/erik-bahena-resume.pdf)

## Summary

Software engineer (Invintus Media, since 2022) who builds live video and speech AI systems end to end. Owns a production live-video transcoding service (~100 releases over 3+ years; startup cut from ~22 s to ~8 s in production-configuration tests), co-led the rewrite of the embeddable HLS video player, and ships live AI captioning. Rust, TypeScript, Python, React, AWS, Kubernetes; builds by directing AI coding agents.

## Skills

**Languages:** TypeScript, JavaScript, Python, Rust, SQL

**Video & streaming:** Video streaming, HLS, FFmpeg, Transcoding, Adaptive bitrate (ABR), H.264, RTMP, WebRTC (WHEP), GStreamer, Closed captioning (WebVTT, CEA-608/708)

**AI & speech:** AI-assisted development (Claude Code), Speech recognition (ASR), LLMs, Model inference, GPUs (CUDA), Evals, PyTorch, Fine-tuning

**Backend & cloud:** Node.js, PostgreSQL, REST APIs, AWS (EC2, S3, SQS), Kubernetes, Docker, CI/CD (GitHub Actions), Distributed systems

**Frontend & testing:** React, hls.js, XState, Accessibility (WCAG), Vitest, Playwright

## Experience

### Full Stack Software Engineer

Invintus Media, LLC

Mar 2022 - Present | Remote

Video streaming platform for government and public-sector organizations.

- Owned a live-video transcoding service in production (Node.js/TypeScript, FFmpeg, AWS Auto Scaling) for 3+ years, shipping ~100 releases that turn encoder feeds into multi-bitrate HLS.
- Cut live-stream startup from ~22 s to ~8 s in production-configuration tests and roughly doubled low-resolution picture quality (VMAF) at the same bitrate by re-profiling an FFmpeg/x264 HLS pipeline.
- Co-led the ground-up rewrite of an embeddable HLS video player used on public-sector websites (React, XState, hls.js, strict TypeScript, Shadow DOM, Vite), now the production player.
- Led accessibility remediation of a production video player toward WCAG 2.1 AA and built audio-description playback for blind and low-vision viewers.
- Shipped live AI captioning for a government video streaming platform: CPU streaming speech recognition writing HLS WebVTT tracks aligned to the video, with caption-health alerting.
- Started AI captioning in 2023: a Python Whisper service captioning live HLS streams into WebVTT/SRT, then a Redis/BullMQ GPU transcription queue with S3/SQS integration.
- Created and maintain toMp4.js, an open-source, zero-dependency JavaScript library for MPEG-TS/fMP4/HLS-to-MP4 remuxing with frame-accurate clipping (38 releases): github.com/TVWIT/toMp4.js
- Built and operate GitOps for an on-prem Kubernetes (K3s) GPU cluster (8x NVIDIA V100) with Argo CD, Traefik, cert-manager, KEDA scale-to-zero and Kueue, plus automated backups and a DR runbook.
- Lead AI-agent-driven development (Claude Code): parallel agent teams with frozen evaluation gates, blind model judges and independent verifiers across large Rust and TypeScript codebases.
- **Pre-launch:** Led the ground-up rewrite of a broadcast operations console in React 19, TypeScript and TanStack Start (ports and adapters, ~6,300 automated tests).
- **Pre-launch:** Designed and built a horizontally scalable live-video engine in Rust and GStreamer (RTMP/SRT ingest, GPU adaptive-bitrate HLS, WebRTC previews, Kubernetes fleet with failover).
- **Pre-launch:** Built a batched GPU speech-recognition server (ONNX Runtime, CUDA Graphs) that handled 128 concurrent real-time caption streams on a single NVIDIA T4 in load tests.
- **Pre-launch:** Built a self-hosted LLM pipeline that indexes hours-long public meetings and automatically verifies every date, number, quote and vote against the transcript.

### Back End Developer

Underdog Devs

Feb 2022 - Mar 2022 | Remote

Nonprofit mentorship platform (BloomTech Labs project); apprenticeship.

- Contributed backend features to a nonprofit mentorship platform (Node.js/Express, PostgreSQL), including the admin approval flow that provisions Okta accounts (4 merged PRs).

## Projects

### HerdLife

Independent project | [herdlife.vercel.app](https://herdlife.vercel.app)

Feb 2026 - Present | Remote

- Built and operate a bilingual herd-management web app (React, TypeScript, Supabase with row-level security) in daily production use at a working dairy, replacing a failed desktop system.
- Cut a dashboard query from 10.5 ms to 4.5 ms and removed 2.2M sequential scans by rewriting 65 Postgres row-level-security policies to evaluate membership once per statement.

### Apple Silicon ML kernels

Independent project

Dec 2026 - Dec 2026 | Remote

- Wrote a fused INT8 attention kernel in Metal for Apple MLX, 2.5-5.8x faster than MLX's built-in attention on long sequences.
- Ported a 19B-parameter video diffusion model from CUDA to Apple MLX, matching the original CUDA pipeline's output to within numerical noise.

### WAC Search

Independent project | [wac-search.vercel.app](https://wac-search.vercel.app)

Jan 2026 - Mar 2026 | Remote

- Built a search tool for Washington child-care regulations with a fine-tuned BERT-mini intent model that runs in the browser (ONNX, Transformers.js) and asks for clarification instead of guessing.

## Education

### Bloom Institute of Technology (formerly Lambda School)

Full Stack Web Development certificate

Aug 2021 - Mar 2022

## Languages

English (native) | Spanish (full professional)

Canonical URL: https://erikbahena.github.io/resume
Last updated: 2026-12-18
