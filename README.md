# AI 音视频图片智能处理

在支持 Agent Skills 的助手里处理图片和视频。安装后可以增强图片和视频、擦除图片水印和视频字幕、识别语音和画面文字、为人脸打码、切分视频，以及分离视频中的人声和背景音。

## 安装

```sh
npx skills add gangbo/ai-media-kit-pro -g
```

按提示选择你的助手。安装后，附上一张图片，说「把这张图片放大两倍，先告诉我费用」。

支付需要助手能运行支付宝买家组件并加载配套支付技能。图片按张、视频按时长计费，付款前会展示本次金额。完整使用说明见 [SKILL.md](SKILL.md)。

## 更新

通过 skills CLI 安装后，可运行 `npx skills check` 检查更新，再运行 `npx skills update ai-media-kit-pro` 更新此技能。发行记录见 [GitHub Releases](https://github.com/gangbo/ai-media-kit-pro/releases)。
