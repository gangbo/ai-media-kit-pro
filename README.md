# AI Media Processing Toolkit

**English** · [简体中文](README.zh-CN.md)

Use your AI agent to enhance images and videos, remove image watermarks or video subtitles, transcribe speech into subtitles, read on-screen text, blur faces, split videos by topic, or separate voices from background audio in a video.

## Installation

Choose one of the following commands. When prompted, select the AI agent you want to use.

**Install globally** to use the skill across projects on this computer. Run from any directory:

```sh
npx skills add gangbo/ai-media-kit-pro -g
```

**Install in the current project** to use the skill in a single project. Run from the project's root directory:

```sh
npx skills add gangbo/ai-media-kit-pro
```

## Usage

Attach an image and ask your agent, “Upscale this image by 2× and show me the price first.” Images are priced per image and videos by duration. The agent shows the price before you pay. Processing starts after payment confirmation.

Payment requires an agent that can run the Alipay buyer CLI and load the accompanying payment skills. See [SKILL.md](SKILL.md) for the requirements.

## Updates

Run `npx skills check` to check for updates and `npx skills update ai-media-kit-pro` to update this skill. [View releases](https://github.com/gangbo/ai-media-kit-pro/releases)
