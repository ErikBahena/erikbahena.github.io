# About Erik Bahena

I'm Erik Bahena, a software engineer in the Seattle area who builds live video streaming, real-time speech recognition and AI systems. At Invintus Media, where I've worked since 2022, I own the live-transcoding service that turns encoder feeds into adaptive HLS, co-led the rewrite of our embeddable video player, and build the speech recognition and captioning that make public meetings accessible. I work in Rust, TypeScript and Python, and I build by directing AI coding agents: I design, specify, review and ship.

## Where does Erik Bahena work?

At [Invintus Media](https://www.invintus.com/), a video streaming platform for government and public-sector organizations. He has been a Full Stack Software Engineer there since March 2022. He is based in Seattle, WA.

## How has Erik's work at Invintus Media grown?

- 2022: Joined in March and, working on the frontend, became the main contributor to the production operator console within months: Material UI v4 → v5 migration, keyword management rebuild, customer usage analytics and staff scheduling. On the embeddable HLS player, built viewer analytics, live/break state handling and adaptive quality selection.
- 2023: Started the company's AI captioning with a Whisper service captioning live HLS streams into WebVTT and SRT. Took ownership of the production [live-video transcoding service](https://erikbahena.github.io/work/live-hls-transcoder), and has shipped ~100 releases of it since.
- 2024: Built a Redis/BullMQ GPU transcription queue with Amazon S3 and SQS integration.
- 2025: Began the ground-up rewrite of the [embeddable HLS player](https://erikbahena.github.io/work/accessible-hls-player), co-led with a colleague. Created [toMp4.js](https://erikbahena.github.io/work/tomp4). Built a macOS live-captioning app for NDI broadcast workflows.
- 2026: The rewritten player went into production, and he led its accessibility remediation toward WCAG 2.1 AA. Shipped [live AI captioning](https://erikbahena.github.io/work/live-ai-captioning), a major transcoder upgrade and translated closed captions. Built GitOps for the company's [on-prem GPU cluster](https://erikbahena.github.io/work/gpu-kubernetes-platform), an [AI audio-description engine](https://erikbahena.github.io/work/ai-audio-description) (pre-launch) and a [Rust live-video engine](https://erikbahena.github.io/work/rust-live-video-engine) (pre-launch). Started building by directing AI coding agents.

## How does Erik Bahena work?

He builds by directing AI coding agents (Claude Code, T3 Code): he designs, specifies, reviews and ships, and the proof is merged pull requests, releases and outcomes.

- He leads AI-agent-driven development (Claude Code): parallel agent teams with frozen evaluation gates, blind model judges and independent verifiers across large Rust and TypeScript codebases.
- He designed a multi-agent software delivery process (builders, blind cross-model verifiers, design reviewers) with a deterministic merge gate and mutation testing.
- He authored an engineering playbook for AI-assisted software delivery (planning gates, cumulative validation, coding standards, API design, ADRs and release checklists).
- He built a full-stack Rust team switchboard (axum, Dioxus/WebAssembly, PostgreSQL) that tracks live what engineers and their AI coding agents are working on and routes blockers to owners through GitHub and Slack.

## What technologies does Erik Bahena use?

- Languages: Rust, TypeScript, Python, JavaScript, SQL, WebAssembly
- Video and streaming: HLS, FFmpeg, GStreamer, H.264, HEVC, AV1, adaptive bitrate (ABR), CMAF, MPEG-TS, RTMP, SRT, WebRTC, NVIDIA NVENC, VMAF, hls.js, closed captioning
- AI and speech: Speech recognition (ASR), Whisper, LLMs, AI agents, Model Context Protocol (MCP), model inference, ONNX Runtime, PyTorch, CUDA, Core ML, Metal, quantization, fine-tuning, text-to-speech (TTS), machine translation, llama.cpp, computer vision, evals
- Backend and data: Node.js, PostgreSQL, Redis, NATS, WebSockets, OAuth 2.0, API design, Supabase, distributed systems
- Cloud and infrastructure: AWS (EC2, S3, SQS, Auto Scaling), Kubernetes, Argo CD, Docker, CI/CD, Linux
- Frontend: React, Next.js, TanStack, XState, Vite, Tailwind CSS, accessibility (WCAG)
- Testing: Vitest, Playwright

## What has Erik Bahena released as open source?

[toMp4.js](https://erikbahena.github.io/work/tomp4), published on npm as [`@invintusmedia/tomp4`](https://www.npmjs.com/package/@invintusmedia/tomp4): a zero-dependency JavaScript library that remuxes MPEG-TS, fMP4 and HLS to MP4 with frame-accurate clipping. Independent open-source projects are listed on the [Work](https://erikbahena.github.io/work) page.

## Where did Erik Bahena study?

At Bloom Institute of Technology (formerly Lambda School), in its full-time Full Stack Web Development program, from August 2021 to March 2022. He finished with a certificate. In early 2022 he also contributed backend features to Underdog Devs, a nonprofit mentorship platform (Node/Express, PostgreSQL, Okta), including the admin approval flow that provisions Okta accounts.

## What languages does Erik Bahena speak?

English (native) and Spanish (full professional proficiency).

Canonical URL: https://erikbahena.github.io/about
Last updated: 2026-12-18
