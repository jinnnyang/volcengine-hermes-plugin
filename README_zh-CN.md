# 火山引擎豆包插件与 Hermes Agent 集成 (`volcengine`)

本仓库为 Hermes Agent 提供火山引擎 / 豆包 backend provider：

- LLM model provider：支持 Agent Plan、Coding Plan 和普通 Ark API 端点模式。
- 图像生成：豆包 Seedream。
- 视频生成：豆包 Seedance。
- Web Search：Hermes `web_search` 的火山 / 豆包搜索 backend。
- 文本转语音：Hermes `text_to_speech` 的豆包 Seed TTS backend。
- 语音转文字：Hermes transcription / voice input 的豆包 Seed ASR backend。

Hermes 运行时配置里使用的 provider name 是 `volcengine`。

## 目录结构

```text
plugins/
├── _volcengine_common/
│   └── config.py
├── model-providers/
│   └── volcengine/
│       ├── __init__.py
│       └── plugin.yaml
├── image_gen/
│   └── volcengine/
│       ├── __init__.py
│       └── plugin.yaml
├── video_gen/
│   └── volcengine/
│       ├── __init__.py
│       └── plugin.yaml
├── web/
│   └── volcengine/
│       ├── __init__.py
│       ├── plugin.yaml
│       └── provider.py
├── tts/
│   └── volcengine/
│       ├── __init__.py
│       ├── plugin.yaml
│       └── provider.py
└── transcription/
    └── volcengine/
        ├── __init__.py
        ├── plugin.yaml
        ├── provider.py
        └── protocol.py
```

## 命名模型

Hermes 在不同层级会使用不同的名字：

| 层级 | 示例 | 用途 |
|---|---|---|
| manifest `id` | `speech-to-text-volcengine` | `plugin.yaml` 里的稳定插件包机器标识。 |
| manifest `name` | `Volcengine Speech to Text Provider` | `hermes plugins list` 里展示的人类可读名称。 |
| plugin registry key | `transcription/volcengine` | 根据路径派生，写入 `plugins.enabled` 的启用 key。 |
| runtime provider name | `volcengine` | `tts.provider`、`stt.provider`、`web.search_backend` 等配置选择的 provider name。 |

语音部分需要注意：Hermes 插件目录 category 叫 `transcription`，运行时配置 section 叫 `stt`，火山产品名通常叫 ASR。

## 安装方法

### 自动安装

在仓库根目录运行：

```bash
bash install.sh
```

安装脚本会扫描 Hermes Agent profile 目录，提示选择目标 profile，复制插件文件夹，备份 `config.yaml`，去重写入 plugin registry key，并写入非 secret 的 provider 默认配置。

非交互示例：

```bash
bash install.sh \
  --profile /path/to/hermes/profile \
  --mode agent \
  --enable-model \
  --enable-image \
  --enable-video \
  --enable-web-search \
  --enable-tts \
  --enable-stt \
  --set-default-web-search \
  --set-default-tts \
  --set-default-stt
```

常用选项：

```text
--mode agent|coding|api      将 VOLCENGINE_PLAN_MODE 写入 .env。
--base-url URL               将 VOLCENGINE_BASE_URL 写入 .env。
--profile PATH               安装到指定 Hermes profile。
--dry-run                    只打印动作，不修改文件。
--no-config                  只复制插件，不修改 config.yaml 或 .env。
--no-tts / --no-stt          不安装 TTS 或 STT 插件。
```

Secrets 永远不要写入 `config.yaml`。请把 key 放在目标 profile 的 `.env`：

```bash
VOLCENGINE_API_KEY=[REDACTED]
```

`VOLCENGINE_API_KEY` 是火山引擎各服务共享的统一 API Key。当前 provider 也会兼容 fallback 到 `ARK_API_KEY`。

安装后需要重启 Hermes Agent 或 reset session，让新启用的插件被加载。

### 手动安装

复制插件文件夹到你的 Hermes profile 的 `plugins` 目录：

```bash
# `[HERMES_PROFILE]` 是你的 Hermes profile 路径 (~/.hermes/profiles/<name>):
cp -r plugins/_volcengine_common [HERMES_PROFILE]/plugins/
cp -r plugins/model-providers/volcengine [HERMES_PROFILE]/plugins/model-providers/
cp -r plugins/image_gen/volcengine [HERMES_PROFILE]/plugins/image_gen/
cp -r plugins/video_gen/volcengine [HERMES_PROFILE]/plugins/video_gen/
cp -r plugins/web/volcengine [HERMES_PROFILE]/plugins/web/
cp -r plugins/tts/volcengine [HERMES_PROFILE]/plugins/tts/
cp -r plugins/transcription/volcengine [HERMES_PROFILE]/plugins/transcription/
```

#### Linux / macOS
开发模式（从仓库链接到 profile，git pull 后直接生效无需重新复制）：
```bash
# 将 `~/projects/volcengine-hermes-plugin` 替换为你克隆仓库的路径：
for d in _volcengine_common model-providers/volcengine image_gen/volcengine video_gen/volcengine web/volcengine tts/volcengine transcription/volcengine; do
  ln -sf ~/projects/volcengine-hermes-plugin/plugins/$d ~/.hermes/profiles/devops/plugins/$d
done
```

#### Windows (git-bash / MSYS)
开发模式（从仓库创建目录 junction 到 profile）：
```bash
# 将 `C:\Users\yourname\projects\volcengine-hermes-plugin` 替换为你克隆仓库的路径：
for d in _volcengine_common model-providers/volcengine image_gen/volcengine video_gen/volcengine web/volcengine tts/volcengine transcription/volcengine; do
  cmd //c mklink /J ^
C:\\Users\\yourname\\AppData\\Local\\hermes\\profiles\\devops\\plugins\\$d ^
C:\\Users\\yourname\\projects\\volcengine-hermes-plugin\\plugins\\$d
done
```
如果遇到 "permission denied"，请使用管理员权限打开终端再执行 `mklink`。

在 `[HERMES_PROFILE]/config.yaml` 中启用 plugin registry key：

```yaml
plugins:
  enabled:
    - model-providers/volcengine
    - image_gen/volcengine
    - video_gen/volcengine
    - web/volcengine
    - tts/volcengine
    - transcription/volcengine
```

在 `[HERMES_PROFILE]/config.yaml` 中配置 active providers：

```yaml
model:
  provider: volcengine

web:
  search_backend: volcengine

image_gen:
  provider: volcengine
  volcengine:
    model: doubao-seedream-5.0-lite

video_gen:
  provider: volcengine
  volcengine:
    model: doubao-seedance-1.5-pro

tts:
  provider: volcengine
  volcengine:
    model: doubao-seed-tts-2.0
    resource_id: seed-tts-2.0
    voice: zh_female_vv_uranus_bigtts
    format: wav
    sample_rate: 24000

stt:
  enabled: true
  provider: volcengine
  volcengine:
    model: doubao-seed-asr-2.0
    resource_id: volc.seedasr.sauc.duration
    language: auto
```

把 secrets 写入 `[HERMES_PROFILE]/.env`，**绝对不要写入 `config.yaml`**：

```bash
# 至少需要以下其中一个：
VOLCENGINE_API_KEY=[你的-...]
# 如果没有，ARK API key 也可以作为 fallback：
ARK_API_KEY=[你的-ark-key]
```
```

## 端点模式

共享配置 helper 按以下顺序解析 Volcengine Ark base URL：

1. 显式设置的 `VOLCENGINE_BASE_URL`。
2. `VOLCENGINE_PLAN_MODE`：
   - `agent` → `https://ark.cn-beijing.volces.com/api/plan/v3`
   - `coding` → `https://ark.cn-beijing.volces.com/api/coding/v3`
   - `api` → `https://ark.cn-beijing.volces.com/api/v3`
3. 默认使用 Agent Plan。

## 能力说明

### LLM model provider

Model provider 注册 runtime provider name `volcengine`，支持动态 `/models` 拉取，并保留 fallback models，包括 `ark-code-latest`。

### 图像生成

默认模型：

```text
doubao-seedream-5.0-lite
```

图像 provider 首版是 text-to-image only，并把 aspect ratio 映射为适配火山图像端点的高分辨率尺寸。

### 视频生成

默认模型：

```text
doubao-seedance-1.5-pro
```

视频 provider 对火山异步任务生命周期做同步轮询封装，生成成功后返回本地缓存的视频路径。

### Web Search

Web provider 注册 Hermes `web_search` backend，provider name 为 `volcengine`，通过以下配置选择：

```yaml
web:
  search_backend: volcengine
```

### 文本转语音 TTS

TTS provider 通过 `ctx.register_tts_provider(...)` 注册到 Hermes，并通过以下配置选择：

```yaml
tts:
  provider: volcengine
```

本插件提供三个 TTS 端点（与 Agent Plan 对齐）：

| 端点类型 | 协议 | URL | 推荐场景 |
|----------|------|-----|----------|
| 单向 HTTP | HTTP POST | `https://openspeech.bytedance.com/api/v3/plan/tts/unidirectional` | 非流式合成，默认选项。 |
| 双向流式 | WebSocket | `wss://openspeech.bytedance.com/api/v3/plan/tts/bidirection` | 实时流式合成。 |
| 流式输出 | WebSocket | `wss://openspeech.bytedance.com/api/v3/plan/tts/unidirectional/stream` | 单向请求，流式输出合成结果。 |

默认配置：

```text
model: doubao-seed-tts-2.0
resource id: seed-tts-2.0
voice: zh_female_vv_uranus_bigtts
format: wav
sample_rate: 24000
endpoint: 单向 HTTP
```

### 语音转文字 STT / transcription

STT provider 通过 `ctx.register_transcription_provider(...)` 注册到 Hermes，并通过以下配置选择：

```yaml
stt:
  enabled: true
  provider: volcengine
```

本插件提供两个 ASR 端点（均为 WebSocket 协议，与 Agent Plan 对齐）：

| 端点类型 | URL | 推荐场景 |
|----------|-----|----------|
| 单流接口 (nostream) | `wss://openspeech.bytedance.com/api/v3/plan/sauc/bigmodel_nostream` | 准确率优先场景：录制完整音频后发送，上传完成统一返回结果。Hermes 当前 voice dictation（先录音后转写）默认选择此端点。 |
| 双流接口 (async) | `wss://openspeech.bytedance.com/api/v3/plan/sauc/bigmodel_async` | 低延迟实时场景：边发送音频边获取增量识别结果，为未来 Hermes 实时语音接口预留。 |

默认配置：

```text
model: doubao-seed-asr-2.0
resource id: volc.seedasr.sauc.duration
endpoint: 单流 (bigmodel_nostream)
language: auto
```

实现使用 `websockets` Python 包，并把火山 ASR 二进制协议 helper 放在 `plugins/transcription/volcengine/protocol.py`。

## 已知限制

### Desktop GUI 中 TTS / STT provider 下拉不包含 `volcengine`

**现象。** 安装本插件后，Hermes Desktop GUI 的 Settings 面板里其他 Volcengine provider（LLM、图像、视频、Web Search）都能选，但 `tts.provider` 和 `stt.provider` 下拉中**看不到** `volcengine`。此时 `hermes plugins list --enabled` 仍能看到 TTS 与 STT 插件为 `enabled`，命令行侧的语音功能也能正常调用。

**根因。** 这是 Hermes 上游 Desktop GUI 侧的限制，而**不是本插件的 bug**。

- Hermes 已经提供 `ctx.register_tts_provider()` / `ctx.register_transcription_provider()` 插件 hook（`hermes_cli/plugins.py`，约 2026-05-25 加入）。本插件通过这两个 hook 正确注册，运行期 dispatcher（`tools/tts_tool.py::_dispatch_to_plugin_provider`）也会把调用路由到本插件。
- 但 Desktop GUI 的 provider 下拉读取的是 `apps/desktop/src/app/settings/constants.ts` 里的**硬编码白名单**，而不是运行期的 `tts_registry` / `transcription_registry`：

  ```typescript
  // apps/desktop/src/app/settings/constants.ts (Hermes 上游)
  'stt.provider': ['local', 'groq', 'openai', 'mistral', 'xai', 'elevenlabs'],
  'tts.provider': [
    'edge', 'elevenlabs', 'openai', 'xai', 'minimax',
    'mistral', 'gemini', 'neutts', 'kittentts', 'piper'
  ],
  ```

  只要 provider 名字不在这个数组里（包括 `volcengine`），即便插件注册成功，GUI 下拉里也看不到。
- Model provider 之所以能正常显示，是因为 GUI 是从运行时 `provider_registry` 动态填充的；TTS/STT 面板还没有迁移到动态查询。

**受影响版本。** 已在 Hermes Agent `v0.17.0`（2026.6.19）/ 上游 `56a8e81d` 及之前验证存在。未来某个 Desktop 版本可能把 TTS/STT 下拉迁移为动态 registry 查询，届时无需改动本插件即可自动生效。

**Workaround。** 依据用户使用语音功能的方式选择合适的绕过方案：

1. **直接编辑 `config.yaml`**（在任何场景下都可用，GUI-only 用户推荐）：

   ```yaml
   # ~/.hermes/profiles/<name>/config.yaml
   tts:
     provider: volcengine
   stt:
     enabled: true
     provider: volcengine
   ```

   或使用命令行：

   ```bash
   hermes config edit         # 用 $EDITOR 打开 config.yaml
   # 或非交互方式：
   hermes config set tts.provider volcengine
   hermes config set stt.enabled true
   hermes config set stt.provider volcengine
   ```

   写入后 GUI 在运行时会读取该值 —— 即便下拉里看不到 `volcengine`，实际 TTS 走的仍然是火山引擎。多数 GUI 版本在字段值不在白名单时会以自由文本渲染；如果字段仍被锁定为下拉框，请保持 `config.yaml` 已写入并避免在 GUI 中重新打开该字段（打开保存会重置为白名单默认值）。

2. **CLI 语音链路本身可直接使用。** `hermes tools` picker、`hermes chat` 语音输出（`text_to_speech` 工具）、voice dictation 均通过插件 registry 解析，无需修改 GUI 就可以走 `volcengine`。

3. **通过 `install.sh` 自动安装。** 保留安装器默认参数（`--set-default-tts` / `--set-default-stt`）时，安装脚本会自动写入 `tts.provider: volcengine` 与 `stt.provider: volcengine`。首选安装器可以彻底绕开 GUI 下拉。

4. **上游跟踪。** 如需从根上修复，改动位置在 `apps/desktop/src/app/settings/constants.ts` —— 下拉需要从静态数组切换为调用 `useTtsProviders()` / `useSttProviders()` 之类的 hook 去读运行期 registry。可跟进上游 Hermes 仓库的 `register_tts_provider()` hook 工作（issue `#30398`、PR `#31745`）。

**在 GUI 下拉不显示时如何验证插件实际工作正常。**

```bash
# 1. 插件已启用并注册
hermes plugins list --plain --enabled | grep -i volcengine

# 2. 运行期 TTS/STT registry 中包含 volcengine
python -c "from agent.tts_registry import list_providers; print(list_providers())"
python -c "from agent.transcription_registry import list_providers; print(list_providers())"

# 3. 真实端到端往返测试（需要在 .env 中设置 VOLCENGINE_API_KEY）
hermes chat -z 'say hello in Chinese'   # 观察 TTS 输出使用的是火山
```

第 1 步和第 2 步都能看到 `volcengine`，则说明插件本身没问题，下拉缺项纯粹是 GUI 侧的显示问题。

## 验证

运行测试：

```bash
uv run pytest -q
```

检查 Hermes profile 中插件是否已启用：

```bash
hermes plugins list --plain --enabled
```

预期 registry key 包含：

```text
model-providers/volcengine
image_gen/volcengine
video_gen/volcengine
web/volcengine
tts/volcengine
transcription/volcengine
```

真实 TTS → STT roundtrip smoke test 只能在明确提供有效 speech API key 到 `.env` 之后执行。
