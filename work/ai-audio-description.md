# AI audio description

Erik Bahena built an AI audio-description engine for government meeting video, an authoring app for describers and playback in the production player. The engine is pre-launch, and its publishing is gated on measured quality.

- Role: Built the engine, the authoring app, the console integration and the player playback, directing AI coding agents
- Dates: September 2025 to present
- Stack: Vision-language models, neural text-to-speech (TTS), React, TypeScript, Vite, WebSocket, HLS, auto-scaling GPUs
- Status: Pre-launch
- Proof: Private employer code

## The problem

Audio description is a narration track that tells blind and low-vision viewers what is on screen: who is speaking, what a slide or a vote tally shows. Writing it by hand for hours of public meetings is slow, so meeting video rarely has it. AI can write fluent descriptions, but in a government meeting a wrong name or a misread vote is worse than no description, so accuracy has to be measured, not assumed.

## What Erik built

- **The engine:** an AI audio-description engine for government meeting video (vision-language models, cross-model verification, neural text-to-speech) on auto-scaling GPUs, with measurement-gated publishing.
- **The research behind it:** precision-first automatic audio description for legislative video, which more than doubled essential-event coverage on a 9.8-hour gold set while keeping name accuracy around 90%.
- **AD Studio:** a React/TypeScript timeline editor for authoring audio descriptions, with HLS playback, automatic scene detection and streaming AI description generation.
- **Integration:** he integrated the audio-description product into the broadcast operations console and the legacy publishing pipeline, so descriptions are triggered automatically and their status streams live to operators.
- **Playback:** audio-description playback for blind and low-vision viewers in the [production video player](https://erikbahena.github.io/work/accessible-hls-player).
- **Accessibility in the tools themselves:** a WCAG 2.2 / Section 508-audited web app and a caption renderer with the FCC caption-display settings.

[Diagram: Diagram of the AI audio-description engine]

The description engine's stages, in order.

## Results

- Research: essential-event coverage more than doubled on a 9.8-hour gold set, with name accuracy around 90%.
- Status: pre-launch. The engine, authoring app, console integration and player playback are built.

## Hard parts and decisions

### Precision first

The research optimized for descriptions that are right over descriptions that are many: coverage of essential events went up while name accuracy stayed around 90%.

### Publishing waits for measurement

Each description is checked by a second model, and publishing is gated on measured quality rather than switched on by default.

## Related work

- [Embeddable HLS video player](https://erikbahena.github.io/work/accessible-hls-player)
- [On-prem GPU Kubernetes cluster and CI](https://erikbahena.github.io/work/gpu-kubernetes-platform)

Canonical URL: https://erikbahena.github.io/work/ai-audio-description
Last updated: 2026-12-18
