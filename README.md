# Mario Kart 8 Deluxe — macOS Build
[![Engineering Validation](https://github.com/SantiaG090/Mario-Kart-8-Deluxe-macOS-Build/actions/workflows/validate.yml/badge.svg)](https://github.com/SantiaG090/Mario-Kart-8-Deluxe-macOS-Build/actions/workflows/validate.yml)
Apple Silicon gaming engineering project focused on ARM64 integration,
Metal graphics performance, runtime configuration and macOS
application packaging.

Part of the [Apple Silicon Gaming Lab](https://github.com/SantiaG090/Apple-Silicon-Gaming-Lab).

## Technical Environment

| Component | Configuration |
|---|---|
| Hardware | MacBook Pro — Apple M4 |
| CPU | 10 cores |
| GPU | 10 cores |
| Memory | 16 GB |
| Architecture | ARM64 |
| Graphics API | Metal 4 |
| Runtime | NXNative |
| Game version | 3.0.5 |
| Shaders processed | 29,824 |
| Packaging | macOS application bundle |

## Performance Results

Measurements collected during a local runtime testing session.

| Metric | Result |
|---|---|
| Observed frame rate | 60 FPS |
| Median frame time | 16.66 ms |
| Median GPU time | 4.10 ms |
| GPU time (95th percentile) | 8.71 ms |
| Maximum GPU time in sample | 10.64 ms |
| Resident memory | 3,198 MiB |
| GPU allocated memory | 480 MB |
| Dropped frames in final 300-frame sample | 0 |

These results represent a limited testing session on Apple M4.
Performance may vary across hardware, tracks and runtime conditions.
Occasional frame-time spikes were observed outside the final sample.

## Engineering Contributions

- ARM64 host integration.
- Metal device initialization troubleshooting.
- Shader compilation monitoring.
- Runtime performance analysis.
- macOS application packaging.
- Application signing and resource management.
- Technical documentation and automation.

## Validation Status

- [x] ARM64 host compilation
- [x] Shader processing
- [x] Metal runtime initialization
- [x] Complete race gameplay testing
- [x] Audio playback testing
- [x] macOS application packaging
- [x] Automated repository validation
- [ ] Extended compatibility testing

## Credits

- NXNative: seedds and upstream contributors.
- macOS integration and testing: SantiaG090.
- AI-assisted engineering: ChatGPT.

## Disclaimer

This is an independent, unofficial engineering project.

No game files, copyrighted assets, encryption keys, firmware,
DLC content or compiled game binaries are distributed.

Users must provide their own legally obtained game files.

All game trademarks and intellectual property belong to
their respective owners.

This repository is not affiliated with or endorsed by Nintendo.
