<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MicaHub/.github/main/profile/assets/mica-night.jpg">
  <img src="https://raw.githubusercontent.com/MicaHub/.github/main/profile/assets/mica-day.jpg" width="100%" alt="MicaHub · 在你的 Mac 上运行 AI。">
</picture>

<p align="center">
  <a href="https://github.com/MicaHub/MicaRun/releases/latest"><strong>下载 Mac 版</strong></a> ·
  <a href="https://github.com/MicaHub/MicaRun#developer-kits">开发包</a> ·
  <a href="https://github.com/MicaHub/MicaRun/blob/main/docs/benchmarks.md">性能实测</a><br>
  <a href="https://github.com/MicaHub">English</a> ·
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.ko.md">한국어</a>
</p>

## 两个应用，共用一份模型

我们在做 [**MicaRun**](https://github.com/MicaHub/MicaRun/blob/main/README.zh-CN.md)，一个面向 Apple 芯片的开源本地 AI 运行时。假设写作应用正在起草文章，这时你问了语音助手一个问题。MicaRun 可以先暂停写作，让同一份模型回答你，再接着往下写。

我们在 M3 Pro 上用两个客户端[测试了 MicaRun v0.16](https://github.com/MicaHub/MicaRun/blob/main/docs/benchmarks.md#sharing-a-worker)。共用 Gemma 3 270M 后，推理进程合计占用的内存从 **1,295&nbsp;MiB 降到 644.6&nbsp;MiB**。

## 从这里开始

- [**Mac 桌面版**](https://github.com/MicaHub/MicaRun/blob/main/README.zh-CN.md#安装桌面版) · 在 macOS 14 或更高版本上，用内置模型离线对话。
- [**Swift SDK**](https://github.com/MicaHub/MicaRun/blob/main/docs/runtime-kit.md#接入自己的应用) · 用 MicaRunKit 在自己的应用里处理文字、语音或视频。[查看 Swift 示例](https://github.com/MicaHub/MicaRun/tree/main/Examples/QuickStart)
- [**命令行**](https://github.com/MicaHub/MicaRun/blob/main/docs/runtime-kit.md#先跑通一轮) · 用 `micactl` 提问，查看模型的内存占用。
- [**本地 HTTP API**](https://github.com/MicaHub/MicaRun/blob/main/docs/api.md) · 从脚本调用 Mac 上的模型，实时接收它生成的内容。

[反馈问题](https://github.com/MicaHub/MicaRun/issues) · [参与开发](https://github.com/MicaHub/MicaRun/blob/main/CONTRIBUTING.md) · [Apache 2.0](https://github.com/MicaHub/MicaRun/blob/main/LICENSE)
