<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MicaHub/.github/main/profile/assets/mica-night.jpg">
  <img src="https://raw.githubusercontent.com/MicaHub/.github/main/profile/assets/mica-day.jpg" width="100%" alt="MicaHub · Mac 上で動く AI。">
</picture>

<p align="center">
  <a href="https://github.com/MicaHub/MicaRun/releases/latest"><strong>Mac 版を入手</strong></a> ·
  <a href="https://github.com/MicaHub/MicaRun#developer-kits">開発キット</a> ·
  <a href="https://github.com/MicaHub/MicaRun/blob/main/docs/benchmarks.md">ベンチマーク</a><br>
  <a href="https://github.com/MicaHub">English</a> ·
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.ko.md">한국어</a>
</p>

## ひとつのモデルを、ふたつのアプリで

私たちは Apple シリコン向けのオープンソース AI ランタイム [**MicaRun**](https://github.com/MicaHub/MicaRun/blob/main/README.ja.md) を開発しています。文章作成アプリと音声アシスタントは、メモリに読み込んだモデルを共有できます。下書きの途中で質問すると、MicaRun は文章の生成を一時停止し、質問に答えてから続きを書くことができます。

M3 Pro での [MicaRun v0.16 の比較テスト](https://github.com/MicaHub/MicaRun/blob/main/docs/benchmarks.md#sharing-a-worker)では、2 つのクライアントで Gemma 3 270M を共有すると、推論プロセスの合計メモリ使用量が **1,295&nbsp;MiB から 644.6&nbsp;MiB** に減りました。

## はじめに

- [**Mac アプリ**](https://github.com/MicaHub/MicaRun/blob/main/README.ja.md) · macOS 14 以降で、内蔵モデルとオフラインで会話できます。
- [**Swift SDK**](https://github.com/MicaHub/MicaRun/blob/main/docs/integration.md#embed-in-swift) · MicaRunKit でテキスト、音声、動画の処理をアプリに組み込めます。[サンプルコード](https://github.com/MicaHub/MicaRun/tree/main/Examples/QuickStart)
- [**コマンドライン**](https://github.com/MicaHub/MicaRun#run-without-the-gui) · `micactl` で質問を送り、メモリ使用量を確認できます。
- [**ローカル HTTP API**](https://github.com/MicaHub/MicaRun/blob/main/docs/integration.md#local-http) · スクリプトからローカルモデルを呼び出し、応答を順次受け取れます。

[問題を報告](https://github.com/MicaHub/MicaRun/issues) · [開発に参加](https://github.com/MicaHub/MicaRun/blob/main/CONTRIBUTING.md) · [Apache 2.0](https://github.com/MicaHub/MicaRun/blob/main/LICENSE)
