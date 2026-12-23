<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MicaHub/.github/main/profile/assets/mica-night.jpg">
  <img src="https://raw.githubusercontent.com/MicaHub/.github/main/profile/assets/mica-day.jpg" width="100%" alt="MicaHub · AI that runs on your Mac.">
</picture>

<p align="center">
  <a href="https://github.com/MicaHub/MicaRun/releases/latest"><strong>Download</strong></a> ·
  <a href="https://github.com/MicaHub/MicaRun#developer-kits">Developer kits</a> ·
  <a href="https://github.com/MicaHub/MicaRun/blob/main/docs/benchmarks.md">Benchmarks</a><br>
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.ja.md">日本語</a> ·
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.ko.md">한국어</a>
</p>

## One model, two apps

We build [**MicaRun**](https://github.com/MicaHub/MicaRun), an open-source AI runtime for Apple silicon. A writing app and a voice assistant can share one copy of a model. When you ask a question, MicaRun can pause the draft, answer you and resume writing.

In our [MicaRun v0.16 test with two clients](https://github.com/MicaHub/MicaRun/blob/main/docs/benchmarks.md#sharing-a-worker) on an M3 Pro, sharing Gemma 3 270M cut worker memory from **1,295&nbsp;MiB to 644.6&nbsp;MiB**.

## Get started

- [**Mac app**](https://github.com/MicaHub/MicaRun#try-the-desktop-app) · Chat offline with the bundled model on macOS 14 or later.
- [**Swift SDK**](https://github.com/MicaHub/MicaRun/blob/main/docs/integration.md#embed-in-swift) · Add text, speech or video to your app with MicaRunKit. [Swift example](https://github.com/MicaHub/MicaRun/tree/main/Examples/QuickStart)
- [**Command line**](https://github.com/MicaHub/MicaRun#run-without-the-gui) · Send a prompt or check memory use with `micactl`.
- [**Local HTTP API**](https://github.com/MicaHub/MicaRun/blob/main/docs/integration.md#local-http) · Stream replies from a local model to your script.

[Issues](https://github.com/MicaHub/MicaRun/issues) · [Contribute](https://github.com/MicaHub/MicaRun/blob/main/CONTRIBUTING.md) · [Apache 2.0](https://github.com/MicaHub/MicaRun/blob/main/LICENSE)
