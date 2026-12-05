# coze-ai-models

<!-- techdou-show:begin -->

[简体中文](README.md)

![Coze AI Models project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Help an agent choose and call Coze models. Local scripts use an OpenAI-compatible gateway for chat, images, video, speech, and embeddings. The SDK guides cover calls from a Coze sandbox and advanced parameters.

## Capabilities

| Task | Reference |
|---|---|
| Chat, streaming, and image or video understanding | [Chat and vision guide](references/llm-guide.md) |
| Seedream text-to-image generation, image groups, and editing | [Image generation guide](references/image-generation.md) |
| Seedance text-to-video, first and last frames, and multimodal references | [Video generation guide](references/video-generation.md) |
| Text-to-speech (TTS) and automatic speech recognition (ASR) | [Speech guide](references/audio-tts-asr.md) |
| Embeddings and retrieval | [Embeddings guide](references/embedding-guide.md) |

## Installation

Clone into a directory your agent host discovers. The example uses the shared skills directory. Adjust it to `~/.claude/skills/` or `~/.zcode/skills/` for the corresponding host.

```bash
git clone https://github.com/techdou/coze-ai-models.git ~/.agents/skills/coze-ai-models
cd ~/.agents/skills/coze-ai-models
```

The gateway scripts require Node.js 22 or later. Run the examples below from the skill directory.

## Configuration

To configure the local gateway for the first time, create `.env` from [.env.example](.env.example). If `.env` already exists, edit it in place.

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `COZE_MODELS_BASE_URL` | Model gateway URL. The scripts append `/v1` to a root URL. |
| `COZE_MODELS_API_KEY` | Model gateway API key. |

Each setting takes its nonempty value from the skill’s `.env` first, then the process environment. Set both gateway variables together. Keep keys server-side and include only the template when sharing or packaging the skill.

## Gateway and SDK

- **Local gateway.** Use its OpenAI-compatible interface and check parameter support in the gateway’s `/docs`. The bundled scripts support synchronous chat and common media tasks. They send inputs to the gateway and download generated files as applicable.
- **Coze sandbox.** Use `coze-coding-dev-sdk` with sandbox-provided credentials. The SDK is server-side. Follow the guides above for streaming chat and other advanced features. Configure gateway and SDK credentials independently.

```bash
node scripts/chat.mjs --prompt "Summarize this passage in three points"
node scripts/image_generate.mjs --prompt "A paper boat floating after the rain" --size 2K --out out.png
node scripts/video_generate.mjs --prompt "The camera follows a paper boat across the water" --duration 8 --resolution 720p --out v.mp4
node scripts/tts.mjs --input "Welcome to the show" --out a.mp3
node scripts/asr.mjs --file audio.mp3
node scripts/embed.mjs --input "Text to embed"
```

The scripts retry network failures, rate limits, and server errors. Video generation uses asynchronous polling. See the relevant guide for first and last frames, multimodal references, streaming, and other advanced features. Use inputs you have permission to send and check the vision URL and speech input requirements in [SKILL.md](SKILL.md#调用脚本已实测优先使用).

## Model catalogs

[references/models.json](references/models.json) is the SDK snapshot with the static baseline and synchronization status. The gateway snapshot, `references/gateway-models.json`, is generated locally. Check actual model availability in the target environment.

```bash
node scripts/update_models.mjs
node scripts/update_models.mjs --target sdk
node scripts/update_models.mjs --target gateway
node scripts/update_models.mjs --fallback-only
```

By default, the two catalogs update independently and call their respective APIs when credentials are available. `--fallback-only` refreshes the static SDK baseline offline. Live SDK refresh requires a version of `coze-coding-dev-sdk` that provides `listModels()` in the target project and credentials from an active login or `COZE_API_TOKEN`. Check `sdkSync` or `gatewaySync` and its `lastSuccessAt` to confirm a successful refresh.

## Tests

These tests use local fixtures and require no gateway credentials.

```bash
node --test "tests/*.test.mjs"
```

## License and sources

See [SKILL.md](SKILL.md) for the full workflow, tested limits, and maintenance requirements, and [CHANGELOG.md](CHANGELOG.md) for release history. This project is available under the [MIT License](LICENSE).
