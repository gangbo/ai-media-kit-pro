# AI 音视频图片智能处理

**简体中文** · [English](README.en.md)

在 AI 助手中增强图片和视频、擦除图片水印和视频字幕、将语音转成字幕、识别画面文字、给人脸打码、按语义切分视频，或分离视频中的人声与背景音。

## 安装

选择一种安装范围，运行对应命令，再按提示选择你的 AI 助手。

**全局安装**适合希望在这台电脑上的多个项目中使用此 Skill 的用户。在任意目录运行：

```sh
npx skills add gangbo/ai-media-kit-pro -g
```

**安装到当前项目**适合只在一个项目中使用此 Skill 的用户。在该项目的根目录运行：

```sh
npx skills add gangbo/ai-media-kit-pro
```

## 使用

在助手中附上一张图片，说「把这张图片放大两倍，先告诉我费用」。图片按张、视频按时长计费。助手会先展示本次金额，确认付款后开始处理。

付款需要助手能运行支付宝买家组件并加载配套支付技能。具体要求见 [SKILL.md](SKILL.md)。

## 更新

运行 `npx skills check` 检查更新，运行 `npx skills update ai-media-kit-pro` 更新此技能。[查看发行记录](https://github.com/gangbo/ai-media-kit-pro/releases)
