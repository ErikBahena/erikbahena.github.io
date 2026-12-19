# toMp4.js

Erik Bahena created and maintains toMp4.js, an open-source, zero-dependency JavaScript library that remuxes MPEG-TS, fMP4 and HLS to MP4 with frame-accurate clipping, in the browser and in Node.js.

- Role: Creator and maintainer
- Dates: December 2025 to present
- Stack: JavaScript; MPEG-TS, fragmented MP4, HLS; H.264, H.265, AAC
- Scale: 38 releases, 8,000+ npm downloads (December 2026)
- Status: Open source, MIT license
- Proof: [github.com/TVWIT/toMp4.js](https://github.com/TVWIT/toMp4.js), [npm](https://www.npmjs.com/package/@invintusmedia/tomp4)

## The problem

Video on the web is usually delivered as HLS: a playlist of short MPEG-TS or fragmented MP4 segments. Someone who wants a clip of a public meeting wants one ordinary `.mp4` file. The usual ways to get one are a server that runs FFmpeg, or FFmpeg compiled to WebAssembly and shipped to the browser, which costs megabytes of download and re-encodes video that is already encoded.

## What Erik built

toMp4.js remuxes instead of transcoding. It reads the H.264 or H.265 video and the AAC audio out of MPEG-TS segments, fMP4 chunks or an HLS playlist and writes them into an MP4 container without re-encoding, so the file keeps the source's quality and the work is mostly moving bytes. It runs in the browser and in Node.js, is about 50 KB minified, and has no dependencies.

[Diagram: Diagram of how toMp4.js turns an HLS stream into an MP4 file]

From an HLS playlist to a clipped MP4 file, without re-encoding.

Given a time range, it fetches only the HLS segments that cover it and cuts frame-accurately with MP4 edit lists: the clip starts on the frame that contains the start time, the audio is cut at the same instant, and the source's own edit lists (B-frame delay, AAC priming) are honored. It can also stitch fMP4 or MPEG-TS segments into one file, analyze a stream without converting it (duration, keyframes, codecs), take thumbnails, and build an audio-described download in the browser with no server render and no video re-encode.

It is used for clip downloads in the production video player Erik co-built at Invintus Media: browser-side clipping and MP4 download, frame-accurate, with no server transcode.

## Results

- 38 releases and 8,000+ npm downloads as of December 2026. Raw npm counts include automated installs, so the download figure is a rough signal, not a user count.
- About 50 KB minified, with no runtime dependencies.
- Published under the MIT license, with source on GitHub.

## Hard parts and decisions

### Remux only, never transcode

The library does one job. Because it never decodes or re-encodes video, it stays small and can't lose quality. The price is scope: it handles only what an MP4 can carry as-is (H.264 and H.265 video, AAC audio), and it does not handle DRM-encrypted streams, MP3 or AC-3 audio.

### Frame-accurate cuts without re-encoding

A clip cut from compressed video normally has to start on a keyframe. toMp4.js starts the clip on the frame that contains the requested time and uses edit lists so players begin playback exactly there, with audio cut at the same instant, instead of re-encoding the first group of pictures.

## Links

- [Source code on GitHub](https://github.com/TVWIT/toMp4.js)
- [Package on npm: `@invintusmedia/tomp4`](https://www.npmjs.com/package/@invintusmedia/tomp4)
- [Project page](https://tvwit.github.io/toMp4.js/)

## Related work

- [Embeddable HLS video player](https://erikbahena.github.io/work/accessible-hls-player)
- [Live video transcoding service](https://erikbahena.github.io/work/live-hls-transcoder)

Canonical URL: https://erikbahena.github.io/work/tomp4
Last updated: 2026-12-18
