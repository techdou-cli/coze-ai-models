# coze-ai-models

<!-- techdou-show:begin -->

[English](README.en.md)

![Coze AI Models 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

为 Agent 提供 Coze 模型选型和调用指南。本地可用 OpenAI 兼容网关脚本调用对话、图像、视频、语音和向量化能力。Coze 沙箱内的调用和高级参数见 SDK 参考。

## 能力分域

| 需求 | 参考 |
|---|---|
| 对话、流式输出、图像和视频理解 | [对话与视觉指南](references/llm-guide.md) |
| Seedream 文生图、组图和编辑 | [图像生成指南](references/image-generation.md) |
| Seedance 文生视频、首尾帧和多模态参考 | [视频生成指南](references/video-generation.md) |
| 文本转语音（TTS）与自动语音识别（ASR） | [语音指南](references/audio-tts-asr.md) |
| 向量化与检索 | [向量化指南](references/embedding-guide.md) |

## 安装

从宿主可识别的目录加载技能。以下是共享技能目录的示例，也可按宿主改为 `~/.claude/skills/` 或 `~/.zcode/skills/`。

```bash
git clone https://github.com/techdou/coze-ai-models.git ~/.agents/skills/coze-ai-models
cd ~/.agents/skills/coze-ai-models
```

网关脚本需要 Node.js 22+。下文脚本命令从技能目录运行。

## 配置

首次配置本地网关时，从 [.env.example](.env.example) 创建 `.env`。已有 `.env` 时编辑现有文件。

```bash
cp .env.example .env
```

| 变量 | 用途 |
|---|---|
| `COZE_MODELS_BASE_URL` | 模型网关地址。脚本会为根地址补上 `/v1`。 |
| `COZE_MODELS_API_KEY` | 模型网关密钥。 |

脚本逐项优先读取技能目录 `.env` 的非空配置，再读取进程环境变量。网关地址和密钥需同时配置。密钥仅供服务端使用，分享或打包技能时只带配置模板。

## 两条调用路径（二选一）

- **本地网关**使用 OpenAI 兼容接口，按网关的 `/docs` 核对参数。内置脚本支持同步问答及常见媒体任务，会向网关发送输入，按任务下载生成结果。
- **Coze 沙箱**通过 `coze-coding-dev-sdk` 使用沙箱注入的凭证。SDK 仅用于服务端，流式对话等高级功能参照上表。网关密钥与 SDK 凭证分别配置。

```bash
node scripts/chat.mjs --prompt "把这段话改成三条要点"
node scripts/image_generate.mjs --prompt "一只纸船漂在雨后的水面上" --size 2K --out out.png
node scripts/video_generate.mjs --prompt "镜头跟随水面上的纸船" --duration 8 --resolution 720p --out v.mp4
node scripts/tts.mjs --input "欢迎收听" --out a.mp3
node scripts/asr.mjs --file audio.mp3
node scripts/embed.mjs --input "需要向量化的文本"
```

脚本支持针对网络错误、限流和服务端错误重试。视频生成使用异步轮询。首尾帧、多模态参考、流式输出等高级用法见对应参考文档。上传或传给网关的输入请使用已获授权的素材，视觉输入的地址与语音输入的格式要求见 [SKILL.md](SKILL.md#调用脚本已实测优先使用)。

## 模型清单

[references/models.json](references/models.json) 是 SDK 快照，包含静态基线和同步状态。`references/gateway-models.json` 是在本地生成的网关快照。清单里出现的模型仍需在目标环境核对可用性。

```bash
node scripts/update_models.mjs
node scripts/update_models.mjs --target sdk
node scripts/update_models.mjs --target gateway
node scripts/update_models.mjs --fallback-only
```

默认分别刷新两侧，凭证可用时会请求对应 API。`--fallback-only` 仅在离线状态刷新 SDK 静态基线。SDK 在线同步还要求目标项目安装提供 `listModels()` 的 `coze-coding-dev-sdk`，凭证来自登录态或 `COZE_API_TOKEN`。判断同步是否成功时，查看各自的 `sdkSync` 或 `gatewaySync`，以及 `lastSuccessAt`。

## 测试

以下测试使用本地测试数据，无需网关凭证。

```bash
node --test "tests/*.test.mjs"
```

## 许可与来源

完整入口、实测限制与维护要求见 [SKILL.md](SKILL.md)，版本记录见 [CHANGELOG.md](CHANGELOG.md)。本项目采用 [MIT 许可证](LICENSE)。
