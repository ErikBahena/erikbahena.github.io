# Rust live-video engine

Erik Bahena designed and built a horizontally scalable live-video engine in Rust and GStreamer at Invintus Media. It is pre-launch: every figure on this page comes from testing.

- Role: Designed and built it, directing AI coding agents
- Dates: 2026
- Stack: Rust, GStreamer, NVIDIA NVENC, HLS, WebRTC (WHEP), RTMP, SRT, Kubernetes
- Status: Pre-launch, in testing
- Proof: Private employer code

## The problem

A live-video platform has to take feeds in from encoders, produce adaptive-bitrate HLS for viewers and low-latency previews, and keep every stream running when a server fails.

## What Erik built

He designed and built a horizontally scalable live-video engine in Rust and GStreamer: RTMP/SRT ingest, GPU adaptive-bitrate HLS, WebRTC previews, and a Kubernetes fleet with automatic failover. It is now in pre-launch testing.

## Results from testing

- **Failover:** live-stream failover between servers lets HLS viewers continue without a reload; in testing, a failed node's streams are rebuilt elsewhere in about 10 seconds.
- **Previews:** low-latency WebRTC (WHEP) preview fan-out at under 0.5% of a CPU core per viewer and ~150 ms from connect to first frame.
- **GPU capacity:** he root-caused a GPU transcoding ceiling, misattributed to NVENC session limits, to file-descriptor exhaustion, lifting a test node from ~10 to 15+ concurrent encodes.

## Related work

- [Live video transcoding service](https://erikbahena.github.io/work/live-hls-transcoder)
- [On-prem GPU Kubernetes cluster and CI](https://erikbahena.github.io/work/gpu-kubernetes-platform)

Canonical URL: https://erikbahena.github.io/work/rust-live-video-engine
Last updated: 2026-12-18
