# 本仓库的修改说明

本仓库是 [Beingpax/VoiceInk](https://github.com/Beingpax/VoiceInk) 的修改版，基于上游 `v2.27`（提交 `b5d1be9`）。
上游以 GNU General Public License v3.0 发布（见 [LICENSE](LICENSE)），本修改版沿用同一协议，源码公开在本 fork 中；原作者的版权与提交历史完整保留。

按 GPL-3.0 第 5 条，以下列出所做的修改及日期。

## 2026-12-06 录音开始时预热 Ollama 润色模型

- 修改文件：
  - `VoiceInk/Infrastructure/Providers/Enhancement/Ollama/OllamaService.swift`：新增 `prewarm(model:)`，向 Ollama 发送不带 prompt 的 `/api/generate` 请求，只加载模型、不生成。
  - `VoiceInk/Features/Enhancement/State/AIService.swift`：新增 `prewarmOllama(model:)`，转发到 `OllamaService`。
  - `VoiceInk/Features/Recording/Workflows/VoiceInkEngine.swift`：录音进入 `.recording` 状态后，如果当前模式启用了 AI 增强且服务商是 Ollama，就预热对应模型。
- 原因：Ollama 默认闲置 5 分钟后卸载模型，下次润色要额外等待冷加载。预热让加载与说话同时进行，不需要让模型常驻内存。

## 2026-12-06 新增本地识别模型 Qwen3-ASR 1.7B

- 修改文件：
  - `VoiceInk/Infrastructure/Providers/Transcription/TranscribeCpp/TranscribeCppModelCatalog.swift`：新增 `qwen3ASR17B` 模型文件定义；`TranscribeCppModelArtifact` 增加可选字段 `downloadURLOverride`，用于从 Hugging Face 以外的地址下载。
  - `VoiceInk/Features/ModelLibrary/Models/TranscriptionModelRegistry.swift`：在模型列表中加入 “Qwen3-ASR 1.7B”。
  - `VoiceInk/Features/ModelLibrary/Models/LanguageDictionary.swift`：新增 `qwen3ASR` 语言列表（自动检测、中文、英文、粤语、日语、韩语）。
- 模型文件：handy-computer 转换的 `Qwen3-ASR-1.7B-Q5_K_M.gguf`，从 ModelScope 镜像 `voconly/Qwen3-ASR-1.7B-gguf` 下载；镜像文件与 Hugging Face 原文件逐字节一致，下载后按原文件的 SHA-256 校验。
- 原因：上游内置的识别引擎 transcribe.cpp 已经支持 Qwen3-ASR，只是没有放进模型列表。中文里夹英文技术词时，SenseVoice Small 会丢掉大部分英文词；用同一段 58 秒的录音测试，Qwen3-ASR 1.7B 的英文词正确率约 21/27，SenseVoice Small 约 5/27。

## 构建与同步上游

- 本地构建：`make local`，产物复制到 `~/Downloads/VoiceInk.app`，再替换 `/Applications/VoiceInk.app`。
- 分支：`main` 与上游保持一致，不放修改；本修改版在 `ollama-prewarm` 分支，基于上游正式版 tag。
- 同步上游：`git fetch upstream --tags`，把新的正式版 tag 合并进 `ollama-prewarm`，解决冲突后重新构建。
