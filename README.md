# Media Studio — 项目汇总

> 工作目录下的 10 个媒体/音视频/AI 相关开源项目汇总。

---

## 1. AI-Media2Doc — AI 视频图文创作助手

| 项目 | 说明 |
|------|------|
| **功能** | 一键将视频/音频转化为多种风格的文档（小红书、公众号、思维导图、笔记等） |
| **技术栈** | 前端: Web / Docker; 后端: Python; AI: 大语言模型; 视频: ffmpeg-wasm |
| **应用场景** | 视频内容转文字笔记、自媒体文章生成、知识整理、字幕导出 |
| **亮点** | 无需登录注册、智能截图插入文章、支持自定义 Prompt、Docker 一键部署 |

---

## 2. bilibili-rag — B站收藏夹知识库

| 项目 | 说明 |
|------|------|
| **功能** | 将 B站收藏的视频转为可检索、可对话的个人知识库 |
| **技术栈** | 后端: FastAPI + LangChain + DashScope + ChromaDB; 前端: Next.js + Tailwind; DB: SQLite |
| **应用场景** | 访谈/演讲/课程整理、公开课复盘、播客归档、RAG 对话问答 |
| **亮点** | B站扫码登录获取收藏夹、ASR 自动转写、向量检索问答、本地存储 |

---

## 3. e2e_voice — 端到端语音对话系统

| 项目 | 说明 |
|------|------|
| **功能** | 全双工智能语音对话系统，集成 ASR + LLM + TTS + VAD + AEC |
| **技术栈** | C++17 模块化架构; STT: SenseVoice ONNX; TTS: Matcha-TTS / Kokoro; VAD: Silero; LLM: Ollama / OpenAI; 回声消除: WebRTC AEC |
| **应用场景** | 本地语音助手、全双工语音对话、离线语音识别与合成、MCP 工具调用 |
| **亮点** | 全双工 Barge-in 打断、模块化设计（6 独立子模块）、Python 绑定（pybind11）、多语言支持 |

---

## 4. flycut-caption — AI 视频字幕编辑工具

| 项目 | 说明 |
|------|------|
| **功能** | 智能字幕生成、可视化编辑、视频裁剪、多格式导出 |
| **技术栈** | 前端: React 19 + TypeScript + Vite + Tailwind; AI: HuggingFace Transformers.js (Whisper); 视频: WebAV; 状态: Zustand |
| **应用场景** | 视频字幕生成与编辑、视频裁剪去重、多语言字幕导出 |
| **亮点** | 浏览器端本地 AI 处理、Web Workers 后台运行不阻塞 UI、支持 SRT/JSON 导出、国际化组件化设计 |

---

## 5. input0 — macOS 语音输入工具

| 项目 | 说明 |
|------|------|
| **功能** | 按住快捷键录音 → 本地 STT 转文字 → LLM 优化 → 自动粘贴到当前输入框 |
| **技术栈** | 桌面: Tauri v2 (Rust); 前端: React 19 + TypeScript + Vite + Tailwind + Zustand; STT: whisper-rs / sherpa-onnx (SenseVoice/Paraformer/Moonshine); LLM: GPT API |
| **应用场景** | macOS 全局语音输入、语音转文字粘贴、多模型切换、词汇库管理 |
| **亮点** | 纯本地处理保护隐私、4 种 STT 后端可切换、Pipeline 状态机驱动、TDD 开发、双窗口设计（设置+浮层） |

---

## 6. OmniVoice-Studio — 本地 AI 配音工作室

| 项目 | 说明 |
|------|------|
| **功能** | 本地全栈语音生成和电影级配音，支持声音克隆、视频配音、人声分离 |
| **技术栈** | 后端: FastAPI + PyTorch + OmniVoice; 前端: React + Vite + Bun; AI: 零样本扩散模型; DB: SQLite; Docker 部署 |
| **应用场景** | 视频多语言配音、声音克隆、语音设计、多轨音频编辑与导出 |
| **亮点** | 无需 API Key、600 语言零样本克隆、Demucs 人声分离、Docker 一键部署、多说话人识别 |

---

## 7. SmartSub (妙幕) — 智能字幕生成与翻译

| 项目 | 说明 |
|------|------|
| **功能** | 音视频字幕生成 + 多语言翻译批量化处理桌面应用 |
| **技术栈** | 桌面: Electron + Next.js + React 18 + TypeScript + Tailwind; ASR: Whisper (CUDA/CoreML); 翻译: 百度/火山/DeepLX/Ollama/OpenAI 等多种 |
| **应用场景** | 视频字幕生成、多语言翻译、字幕编辑、批量处理 |
| **亮点** | 本地纯离线处理、7+ 翻译服务、NVIDIA CUDA / Apple CoreML 硬件加速、Homebrew 安装、自定义参数配置 |

---

## 8. VidBee — 全球视频下载器

| 项目 | 说明 |
|------|------|
| **功能** | 从 1000+ 网站下载视频/音频，支持 RSS 自动订阅下载 |
| **技术栈** | 桌面: Electron + React; 引擎: yt-dlp + FFmpeg; 前端: Vite + Tailwind + shadcn/ui; 后端: Fastify + oRPC; Web: TanStack Start |
| **应用场景** | YouTube/TikTok/Instagram 等视频下载、RSS 订阅自动下载、API 集成 |
| **亮点** | 支持 1000+ 网站、一键暂停/恢复/重试、RSS 后台自动下载、Docker 部署、浏览器扩展 |

---

## 9. VideoCaptioner — 视频字幕处理工具

| 项目 | 说明 |
|------|------|
| **功能** | 语音识别 → 字幕优化 → 翻译 → 视频合成一站式处理 |
| **技术栈** | Python 包; ASR: faster-whisper / whisper-api / 必剪(免费) / 剪映(免费); LLM: OpenAI 兼容接口; GUI: 内置桌面版 |
| **应用场景** | 视频字幕转录、LLM 字幕优化、多语言翻译、字幕烧录、在线视频下载 |
| **亮点** | 免费 ASR 引擎无需 API Key、CLI + GUI 双模式、LLM 语义断句和上下文翻译、pip 一键安装 |

---

## 10. Voicebox — 开源语音合成工作室

| 项目 | 说明 |
|------|------|
| **功能** | 本地语音克隆、多引擎语音合成、音效后处理、多轨故事编辑器 |
| **技术栈** | 桌面: Tauri (Rust); 前端: React + TypeScript + Tailwind + Zustand; 后端: FastAPI (Python); TTS: Qwen3-TTS / LuxTTS / Chatterbox / TADA 等 5 引擎; 效果: Spotify Pedalboard; GPU: MLX/CUDA/ROCm/DirectML |
| **应用场景** | 语音克隆与合成、播客/有声书制作、游戏配音、语音 API 集成 |
| **亮点** | ElevenLabs 开源替代、5 种 TTS 引擎、23 种语言、8 种后处理效果、REST API、全平台 GPU 支持 |

---

## 技术栈总览

| 项目 | 语言/框架 | 桌面 | AI/ML | 数据库 |
|------|-----------|------|-------|--------|
| AI-Media2Doc | Python / Web | Docker | LLM | - |
| bilibili-rag | Python / Next.js | - | LangChain + ChromaDB | SQLite |
| e2e_voice | C++17 / Python | - | ONNX / Ollama | - |
| flycut-caption | React + TypeScript | - | Transformers.js (Whisper) | - |
| input0 | Rust + React | Tauri v2 | whisper-rs / sherpa-onnx | - |
| OmniVoice-Studio | Python / React | Docker | OmniVoice (Diffusion) | SQLite |
| SmartSub | Next.js + Electron | Electron | Whisper (Whisper.cpp) | - |
| VidBee | React + Electron | Electron | yt-dlp | SQLite |
| VideoCaptioner | Python | 内置 GUI | faster-whisper / LLM | - |
| Voicebox | Rust + React | Tauri | 5 TTS 引擎 | SQLite |
