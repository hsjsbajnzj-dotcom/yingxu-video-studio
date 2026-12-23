# Yingxu · Local Video Studio

**A Chinese-language interface and shot workflow for local AI video generation.**

[Source preview](https://github.com/hsjsbajnzj-dotcom/yingxu-video-studio/releases) · [Quickstart (Chinese)](docs/QUICKSTART.md) · [Try it](docs/TRY_IT.md) · [Report an issue](https://github.com/hsjsbajnzj-dotcom/yingxu-video-studio/issues/new/choose)

> 0.1.0-rc.1 experimental source preview. Not a stable release, and not a one-click installer with bundled models. Own code is GPL-3.0-only. No video engines, models, private media, or personal configuration are included.

Yingxu organizes local video generation into Chinese quick forms, shot projects, asset browsing, and selected post-processing adapters. It is not a video model itself, and it does not promise commercial cloud-model quality. You bring your own independently installed local engines (e.g. ComfyUI / WanGP) and weights.

## Who should try it first

- Creators who already run a local video engine and want Chinese input, reference assets, and shot management in one place.
- ComfyUI / WanGP users willing to test installation and UX and report issues.
- Without models installed you can still browse the UI and organize shots, but you cannot generate video.

## What it does

| Page | What you do there | What you provide |
| --- | --- | --- |
| Quick Create | Chinese prompts, mode/duration/aspect/quality presets | A configured engine, nodes, and weights |
| Image + Text | First/last frame, multi-image, and preview reference requests | Model and node support; motion reference is experimental |
| Shot Workflow | Shot cards, project save/import/export, ordered submission | Generation still depends on your engine; not an editing timeline |
| Models & Tools | Config checks, missing-dependency and unavailable-entry detection | FFmpeg and external engines installed by you |

## Current scope

- Chinese text/image requests, quality parameters, background jobs, local queue.
- First frame, last frame, up to 6 reference images with roles; shot save/export.
- Launch entries for ComfyUI and WanGP; external engines are configured by the user.
- FFmpeg media tools; optional ambience and upscaling adapters.
- Cloud APIs are separate paid services, not consumer-app free quotas.

## Honest limits

- Verified only in an isolated environment on one Windows machine; 54 local automated tests pass. This is not a clean-machine or GPU quality acceptance.
- First/last frame, multi-reference, and audio results depend on the underlying model, hardware, and assets.
- Local single-user use on loopback only. Not for public, multi-user, or paid-service deployment.

## Contributing

We are looking for **5 real testers** first: installation, Chinese forms, and shot saving. Please use the [try-it checklist](docs/TRY_IT.md) when reporting, and never upload keys, private media, or full logs. Code contributors: see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

GPL-3.0-only for own code. See [LICENSE](LICENSE), [COPYRIGHT.md](COPYRIGHT.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
