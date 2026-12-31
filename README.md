# FrameAspect v0.1.0

A standalone functional CLI for explicit deterministic crop, fit/letterbox or fill reframe, with verified native decoded frame timing/count and audio integrity. No automatic facial detection, auto-reframe, content analysis, inferred framing, camera motion, generated pixels beyond declared black bars/scaling, or arbitrary color grading. The tool is not an NLE, video generator, source transfer utility or HDR mastering pipeline.

## Run

Python 3.10+; FFmpeg/FFprobe on PATH (FFmpeg 5.1+ with `libx264`, PCM, rawvideo, crop/pad/scale filters; local verification on 7.1.6). No Python dependencies. Extract the source and open a terminal there. Output must be a new `.mov` filename in an existing local directory supporting same-filesystem hard links (NTFS/ext4/APFS, for example). Unsupported filesystem publication is refused rather than exposing a partial file or overwrite.

```sh
python -m frameaspect --version
python -m frameaspect inspect "D:/Footage/Shot.mov"
python -m frameaspect plan --source-width 1920 --source-height 1080 --width 1080 --height 1920 --mode fit --anchor center
python -m frameaspect reframe "D:/Footage/Shot.mov" "C:/Exports/Shot_vertical.mov" --aspect 9:16 --height 1920 --mode fit --anchor center
python -m frameaspect reframe "D:/Footage/Shot.mov" "C:/Exports/Shot_fill.mov" --width 1080 --height 1920 --mode fill --anchor top
python -m frameaspect reframe "D:/Footage/Shot.mov" "C:/Exports/Shot_crop.mov" --width 1280 --height 720 --mode crop --x 320 --y 180
```

`inspect` reads native decoded CFR/PCM structure. `plan` computes exact geometry without opening media. `reframe` uses the actual source geometry and prints a JSON verification receipt. Both dimensions must be specified as positive even integers, or supply exact `--aspect W:H` plus one dimension. The omitted dimension must be an exact positive even integer; never rounded. If both dimensions and aspect are specified, all must agree. Max per-axis size 16,384, max 100 million pixels, including intermediate scaled raster.

### Explicit mode and anchor

Choose exactly one mode and explicit placement: `--anchor top-left|top|top-right|left|center|right|bottom-left|bottom|bottom-right`, or both `--x` and `--y` integer even-pixel offsets. No automatic anchor. Coordinates are from the top-left of the relevant rectangle.

- `crop`: no resize; target must fit inside source. X/Y is crop top-left in original pixels. The selected region is transformed without scaling.
- `fit`: preserve the precise source raster aspect ratio by scaling with Lanczos to the largest positive **even-integer** exact-aspect raster within target, then pad with black using the anchor or explicit position of image top-left in output canvas. No source crop. A 1920×1080 source in a 1080×1920 portrait output fits as 1056×594, not 1080×607.5 or a stretched 1080×608. There may be extra padding because both axes must remain exact, integer and chroma-aligned. If no positive exact even raster fits, refuse rather than distort.
- `fill`: preserve precise aspect ratio by scaling to the smallest even exact-aspect raster covering the target; crop using anchor or explicit crop top-left in that scaled raster. No padding. This may deliberately crop away source content; the user chooses the mode/anchor, not the tool. For extreme dimensions an oversized intermediate is refused.
- Explicit X/Y must be even integers within the actual available horizontal/vertical margin. Center rounds a half-margin toward the top/left to nearest even coordinate for 4:2:0 chroma alignment, at most one luma-pixel bias. The receipt reveals the actual scaled raster, X/Y and filter string. All modes preserve square pixels without stretch.

### Supported media: strict verified scope

- Source MOV/MP4/M4V, Matroska (MKV), AVI with actual matching demuxed container. Exactly one progressive, explicitly 1:1 square-pixel, fixed-raster 8-bit `yuv420p` video stream (even width/height). No other video, subtitle, timecode/data/extra streams, attached art, unsupported closed captions, display rotations/transforms, anamorphic or unknown sample-aspect ratio, mixed raster/pixel format, interlace, HDR transfer metadata, or >8-bit conversion. Source must contain at least two decoded frames.
- Exact constant frame rate and zero-origin presentation are required: explicit and best-effort decoded presentation timestamps agree and advance by one exact rational frame period, every frame exposes that duration, nominal/average frame rates agree, declared stream start/duration agree when present. Variable rate, missing/estimated/discontinuous timing, corruption and nonzero origin are refused. Output keeps source fps, decoded frame count, each exact presentation instant, duration and zero start. Does not drop, duplicate, interpolate, trim, or rebase source frames.
- No audio or one native uncompressed `pcm_s16le` track with declared mono/stereo channel layout, explicit exact continuous sample PTS and zero start aligned with video. Compressed/primed AAC/MP3, nonzero start, extra tracks, unknown channels or discontinuous sample timing are refused. The original PCM stream is packet-copied without changing length, sample rate, channel layout or decoded sample values. No resampling, padding, compression, time stretching or automatic sync. Audio duration need not equal video; full audio sample count is preserved, not truncated to shorter video.
- Output is lossless H.264 (`libx264 -crf 0`) of the explicitly transformed decoded frames with original PCM. A source MOV with completely unchanged geometry (no scale/crop/padding) can be copied byte-for-byte without re-encode. Source bytes are always retained. Lossless here means the accepted output decodes to exactly the FFmpeg geometry-filter reference; scaling intentionally changes pixel values and crop intentionally removes pixels. No encoded packet or visual fidelity claim beyond the pixel/hash equality. Known source color tags are checked. General source metadata and chapters are not copied on transformed exports; not an archival metadata tool or display-color mastering system. Black bars are generated by FFmpeg in the source-compatible pixel domain. Playback/editor support depends on codec implementation.

### Verification and safety

The source is fully inspected, hashed and decoded through the explicit geometry filter to generate the expected ordered raw-frame SHA-256 list. The candidate MOV is independently decoded and verified for output geometry/square pixels, exact native PTS/frame interval/count, known color tags, and transformed pixel size/hash equality. Canonical decoded interleaved signed 16-bit PCM SHA-256, sample count per channel, sample rate, layout and zero-origin timing must all match. The original SHA-256 before/after and ordinary stat identity/size/timestamps must match. No inferred missing timing or automatic correction.

A candidate is staged in a temporary folder and only after all checks is published as a new path with an atomic no-overwrite hard link; existing path or original are refused. Own temporary files are cleaned up. An interruption right after final linking may leave an already verified output before the receipt is printed. Never overwrite it. Normal OS reads may update access time. The software is not a defense against malicious concurrent path replacement, and FFmpeg decoders are not sandboxed (network protocols disabled and format allowlist used). Use trusted local media and maintained binaries. Multiple full decode and hash passes take time and memory. Scope is strict; if a file is refused, preserve it rather than force conversion with guessed settings.

Exit 0 means accepted verified output (or successful `plan`/`inspect`), 2 refusal/error, 130 interruption. JSON includes actual filter plan, source/output hashes and stream facts, native timing/count proof, geometry-filter pixel hash sequence and decoded PCM integrity. Its source paths/hashes are private local data. Test fixture sources only are shipped as code, not actual media.

## Test

```sh
python -m unittest discover -s tests -v
```

Unit and actual generated-video/non-musical PCM tests exercise explicit anchors/offsets, exact aspect fit/fill, independent raw YUV crop slice and PCM byte equality, black letterbox bars, fractional source fps, audio/hash/source-change refusal, no-op MOV copy, unsupported VFR/AAC/anamorphic, no-overwrite and explicit output verification. Media integration tests skip if FFmpeg/FFprobe/libx264 are unavailable. Windows/Ubuntu Python 3.10/3.12 CI configuration included; hosted CI and real Windows/macOS/hardware validation not claimed from local tests. Strict CFR/PCM inspection helpers adapted from the same owner's FrameTrim v0.1.0 source; FrameAspect is independent and has no runtime dependency on FrameTrim.

Copyright © 2027 Kruthik Rathod. No open-source licence has been granted in this source package. Public visibility alone does not grant redistribution rights.
