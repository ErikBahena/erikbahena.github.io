# Live video transcoding service

Erik Bahena has owned a production live-video transcoding service at Invintus Media since 2023, shipping ~100 releases that turn encoder feeds into multi-bitrate HLS for public-sector broadcasts.

- Role: Owner of the service
- Dates: June 2023 to present
- Stack: Node.js, TypeScript, FFmpeg, x264, AWS Auto Scaling
- Scale: ~100 releases over 3+ years
- Status: Production
- Proof: Private employer code

## The problem

Public meetings and broadcasts reach the platform as live feeds from encoders. Viewers watch on phones, laptops and slow connections, so every feed has to be transcoded in real time into an HLS ladder: the same picture at several resolutions and bitrates, which the player switches between as the connection changes. Two things decide how that feels to a viewer: how long a stream takes to go live, and how good the low-resolution renditions look, because they are what people on weak connections see.

## What Erik built

Erik has owned the service for 3+ years and shipped ~100 releases of it. It is built with Node.js and TypeScript, FFmpeg and AWS Auto Scaling, and it turns encoder feeds into multi-bitrate HLS for public-sector broadcasts.

[Diagram: Diagram of the live HLS transcoding pipeline]

Live path through the service. Captions are written next to the video renditions.

In 2026 he shipped a major upgrade of the transcoder: a Node 24 runtime, streaming AI live captions, automated caption-health alerting and crash-safe recording post-processing. The live captions come from CPU streaming speech recognition that writes HLS WebVTT tracks aligned to the video; that work is described on the [live AI captioning](https://erikbahena.github.io/work/live-ai-captioning) page.

## Results

- **Stream startup:** from a ~22 s production median to ~8 s in production-configuration tests, after re-profiling the FFmpeg/x264 HLS pipeline.
- **Picture quality:** roughly doubled the picture quality of the low-resolution renditions, measured with VMAF, at the same bitrate.
- **Releases:** ~100 releases over 3+ years of ownership.

## How the numbers were measured

The 22 s figure is the production median before the change. The ~8 s figure comes from test runs on instances configured like production, not yet from a production median, and this page says so wherever the number appears. VMAF is a perceptual video-quality metric developed by Netflix that scores an encoded rendition against its source; "at the same bitrate" means the quality gain did not come from spending more bits.

## Links

- [Invintus Media](https://www.invintus.com/)

## Related work

- [Live AI captioning and speech recognition](https://erikbahena.github.io/work/live-ai-captioning)
- [Embeddable HLS video player](https://erikbahena.github.io/work/accessible-hls-player)

Canonical URL: https://erikbahena.github.io/work/live-hls-transcoder
Last updated: 2026-12-18
