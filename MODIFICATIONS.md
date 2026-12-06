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

## 构建与同步上游

- 本地构建：`make local`，产物复制到 `~/Downloads/VoiceInk.app`，再替换 `/Applications/VoiceInk.app`。
- 分支：`main` 与上游保持一致，不放修改；本修改版在 `ollama-prewarm` 分支，基于上游正式版 tag。
- 同步上游：`git fetch upstream --tags`，把新的正式版 tag 合并进 `ollama-prewarm`，解决冲突后重新构建。
