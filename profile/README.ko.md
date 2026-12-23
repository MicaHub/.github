<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MicaHub/.github/main/profile/assets/mica-night.jpg">
  <img src="https://raw.githubusercontent.com/MicaHub/.github/main/profile/assets/mica-day.jpg" width="100%" alt="MicaHub · 내 Mac에서 실행하는 AI.">
</picture>

<p align="center">
  <a href="https://github.com/MicaHub/MicaRun/releases/latest"><strong>Mac용 다운로드</strong></a> ·
  <a href="https://github.com/MicaHub/MicaRun#developer-kits">개발 키트</a> ·
  <a href="https://github.com/MicaHub/MicaRun/blob/main/docs/benchmarks.md">벤치마크</a><br>
  <a href="https://github.com/MicaHub">English</a> ·
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/MicaHub/.github/blob/main/profile/README.ja.md">日本語</a>
</p>

## 두 앱이 하나의 모델을 공유합니다

우리는 Apple Silicon용 오픈 소스 AI 런타임 [**MicaRun**](https://github.com/MicaHub/MicaRun/blob/main/README.ko.md)을 개발합니다. 글쓰기 앱과 음성 비서가 메모리에 올린 모델 하나를 함께 쓸 수 있습니다. 초안을 작성하는 중에 질문하면 MicaRun은 글쓰기를 잠시 멈추고 질문에 답한 뒤 이어서 작성할 수 있습니다.

M3 Pro로 진행한 [MicaRun v0.16 실험](https://github.com/MicaHub/MicaRun/blob/main/docs/benchmarks.md#sharing-a-worker)에서 두 클라이언트가 Gemma 3 270M을 공유했을 때 추론 프로세스의 전체 메모리 사용량이 **1,295&nbsp;MiB에서 644.6&nbsp;MiB**로 줄었습니다.

## 시작하기

- [**Mac 앱**](https://github.com/MicaHub/MicaRun/blob/main/README.ko.md) · macOS 14 이상에서 내장 모델과 오프라인으로 대화하세요.
- [**Swift SDK**](https://github.com/MicaHub/MicaRun/blob/main/docs/integration.md#embed-in-swift) · MicaRunKit으로 앱에 텍스트, 음성 또는 동영상 처리 기능을 추가하세요. [Swift 예제](https://github.com/MicaHub/MicaRun/tree/main/Examples/QuickStart)
- [**명령줄**](https://github.com/MicaHub/MicaRun#run-without-the-gui) · `micactl`로 질문하고 모델의 메모리 사용량을 확인하세요.
- [**로컬 HTTP API**](https://github.com/MicaHub/MicaRun/blob/main/docs/integration.md#local-http) · Mac에서 실행 중인 모델의 응답을 스크립트로 실시간 수신하세요.

[문제 신고](https://github.com/MicaHub/MicaRun/issues) · [개발 참여](https://github.com/MicaHub/MicaRun/blob/main/CONTRIBUTING.md) · [Apache 2.0](https://github.com/MicaHub/MicaRun/blob/main/LICENSE)
