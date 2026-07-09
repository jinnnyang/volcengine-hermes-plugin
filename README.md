# Volcengine Doubao Plugin Integration for Hermes Agent (`volcengine`)

This repository provides Volcengine / Doubao backend providers for Hermes Agent:

- LLM model provider: Agent Plan, Coding Plan, and standard Ark API endpoint modes.
- Image generation: Doubao Seedream.
- Video generation: Doubao Seedance.
- Web search: Volcengine / Doubao Search backend for Hermes `web_search`.
- Text to speech: Doubao Seed TTS backend for Hermes `text_to_speech`.
- Speech to text: Doubao Seed ASR backend for Hermes transcription / voice input.

The provider name used by Hermes runtime configuration is `volcengine`.

## Directory structure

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

## Naming model

Hermes uses several names at different layers:

| Layer | Example | Purpose |
|---|---|---|
| Manifest `id` | `speech-to-text-volcengine` | Stable plugin bundle identifier in `plugin.yaml`. |
| Manifest `name` | `Volcengine Speech to Text Provider` | Human-readable display name in `hermes plugins list`. |
| Plugin registry key | `transcription/volcengine` | Path-derived enable key stored in `plugins.enabled`. |
| Runtime provider name | `volcengine` | Value selected by `tts.provider`, `stt.provider`, `web.search_backend`, etc. |

For voice, Hermes' plugin directory category is `transcription`, while the runtime config section is `stt`. Volcengine's product terminology is ASR.

## Installation

### Automatic installation

Run from the repository root:

```bash
bash install.sh
```

The installer scans for Hermes Agent profile directories, prompts you to choose one, copies the selected plugin folders, backs up `config.yaml`, enables plugin registry keys with de-duplication, and writes non-secret provider defaults.

Common non-interactive example:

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

Useful options:

```text
--mode agent|coding|api      Write VOLCENGINE_PLAN_MODE to .env.
--base-url URL               Write VOLCENGINE_BASE_URL to .env.
--profile PATH               Install to a specific Hermes profile.
--dry-run                    Print actions without changing files.
--no-config                  Copy plugins only; do not edit config.yaml or .env.
--no-tts / --no-stt          Skip TTS or STT installation if not needed.
```

Secrets are never written to `config.yaml`. Put keys in the target profile `.env`:

```bash
VOLCENGINE_API_KEY=[REDACTED]
```

`VOLCENGINE_API_KEY` is the shared key used by all Volcengine services. The current providers also fall back to `ARK_API_KEY` for compatibility.

After installation, restart Hermes Agent or reset the session so newly enabled plugins are loaded.

### Manual installation

Copy plugin folders to your Hermes profile's `plugins` directory:

```bash
# Where `[HERMES_PROFILE]` is the path to your Hermes profile (~/.hermes/profiles/<name>):
cp -r plugins/_volcengine_common [HERMES_PROFILE]/plugins/
cp -r plugins/model-providers/volcengine [HERMES_PROFILE]/plugins/model-providers/
cp -r plugins/image_gen/volcengine [HERMES_PROFILE]/plugins/image_gen/
cp -r plugins/video_gen/volcengine [HERMES_PROFILE]/plugins/video_gen/
cp -r plugins/web/volcengine [HERMES_PROFILE]/plugins/web/
cp -r plugins/tts/volcengine [HERMES_PROFILE]/plugins/tts/
cp -r plugins/transcription/volcengine [HERMES_PROFILE]/plugins/transcription/
```

#### Linux / macOS
For development (link from repo to profile so changes are live after git pull):
```bash
# Replace `~/projects/volcengine-hermes-plugin` with your repo clone path:
for d in _volcengine_common model-providers/volcengine image_gen/volcengine video_gen/volcengine web/volcengine tts/volcengine transcription/volcengine; do
  ln -sf ~/projects/volcengine-hermes-plugin/plugins/$d ~/.hermes/profiles/devops/plugins/$d
done
```

#### Windows (git-bash / MSYS)
For development (junction from repo to profile):
```bash
# Replace `C:\Users\yourname\projects\volcengine-hermes-plugin` with your repo clone path:
for d in _volcengine_common model-providers/volcengine image_gen/volcengine video_gen/volcengine web/volcengine tts/volcengine transcription/volcengine; do
  cmd //c mklink /J ^
C:\\Users\\yourname\\AppData\\Local\\hermes\\profiles\\devops\\plugins\\$d ^
C:\\Users\\yourname\\projects\\volcengine-hermes-plugin\\plugins\\$d
done
```
(Use elevated terminal for `mklink` if you get "permission denied".)

Enable plugin registry keys in `[HERMES_PROFILE]/config.yaml`:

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

Configure active providers in `[HERMES_PROFILE]/config.yaml`:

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

Put secrets in `[HERMES_PROFILE]/.env`, **never in `config.yaml`**:

```bash
# At least one of these is required:
VOLCENGINE_API_KEY=[your-ark-api-key]
# ARK API key also works as a fallback:
ARK_API_KEY=[your-ark-api-key]
```

```

## Endpoint modes

The shared config helper resolves the Volcengine Ark base URL as follows:

1. `VOLCENGINE_BASE_URL`, if explicitly set.
2. `VOLCENGINE_PLAN_MODE`, mapped to:
   - `agent` → `https://ark.cn-beijing.volces.com/api/plan/v3`
   - `coding` → `https://ark.cn-beijing.volces.com/api/coding/v3`
   - `api` → `https://ark.cn-beijing.volces.com/api/v3`
3. Agent Plan by default.

## Capabilities

### LLM model provider

The model provider registers the runtime provider name `volcengine` and supports dynamic `/models` discovery with fallback models, including `ark-code-latest`.

### Image generation

Default model:

```text
doubao-seedream-5.0-lite
```

The image provider is text-to-image only and maps aspect ratios to high-resolution sizes suitable for Volcengine image endpoints.

### Video generation

Default model:

```text
doubao-seedance-1.5-pro
```

The video provider wraps Volcengine's async task lifecycle with synchronous polling and returns a local cached video path when generation succeeds.

### Web search

The web provider registers a Hermes `web_search` backend named `volcengine` and is selected with:

```yaml
web:
  search_backend: volcengine
```

### Text to speech

The TTS provider registers with Hermes via `ctx.register_tts_provider(...)` and is selected with:

```yaml
tts:
  provider: volcengine
```

Three TTS endpoints are provided (aligned with Agent Plan):

| Endpoint | Protocol | URL | Recommended for |
|----------|----------|-----|------------------|
| Unidirectional HTTP | HTTP POST | `https://openspeech.bytedance.com/api/v3/plan/tts/unidirectional` | Non-streaming synthesis, default. |
| Bidirectional streaming | WebSocket | `wss://openspeech.bytedance.com/api/v3/plan/tts/bidirection` | Real-time streaming synthesis. |
| Streaming output | WebSocket | `wss://openspeech.bytedance.com/api/v3/plan/tts/unidirectional/stream` | Unidirectional request with streaming output. |

Defaults:

```text
model: doubao-seed-tts-2.0
resource id: seed-tts-2.0
voice: zh_female_vv_uranus_bigtts
format: wav
sample_rate: 24000
endpoint: unidirectional HTTP
```

### Speech to text / transcription

The STT provider registers with Hermes via `ctx.register_transcription_provider(...)` and is selected with:

```yaml
stt:
  enabled: true
  provider: volcengine
```

Two ASR endpoints are provided (both WebSocket, aligned with Agent Plan):

| Endpoint | URL | Recommended for |
|----------|-----|------------------|
| Single-stream (nostream) | `wss://openspeech.bytedance.com/api/v3/plan/sauc/bigmodel_nostream` | Accuracy-first scenarios: send full audio after recording, unified result returned when upload completes. This is the default for Hermes voice dictation (record-first then transcribe). |
| Async / dual-stream | `wss://openspeech.bytedance.com/api/v3/plan/sauc/bigmodel_async` | Low-latency real-time scenarios: stream audio and get incremental recognition results. Available for future Hermes real-time voice interfaces. |

Defaults:

```text
model: doubao-seed-asr-2.0
resource id: volc.seedasr.sauc.duration
endpoint: single-stream (bigmodel_nostream)
language: auto
```

The implementation uses the `websockets` Python package and keeps the Volcengine ASR binary protocol helpers in `plugins/transcription/volcengine/protocol.py`.

## Known limitations

### Desktop GUI: `volcengine` does not appear in the TTS / STT provider dropdown

**Symptom.** After installing this plugin, the Settings panel of Hermes Desktop GUI shows every other Volcengine provider (LLM model, image, video, web search) but the `tts.provider` and `stt.provider` dropdowns do **not** offer `volcengine`. `hermes plugins list --enabled` still shows the TTS and STT plugins as `enabled` and CLI voice commands work.

**Root cause.** This is a Hermes upstream (desktop GUI) limitation, not a bug in this plugin.

- Hermes exposes `ctx.register_tts_provider()` / `ctx.register_transcription_provider()` plugin hooks (`hermes_cli/plugins.py`, added around 2026-05-25). This plugin registers correctly through those hooks and the runtime dispatcher (`tools/tts_tool.py::_dispatch_to_plugin_provider`) routes calls to it.
- However, the Desktop GUI's provider dropdown reads a **hard-coded whitelist** in `apps/desktop/src/app/settings/constants.ts`, not the runtime `tts_registry` / `transcription_registry`:

  ```typescript
  // apps/desktop/src/app/settings/constants.ts (Hermes upstream)
  'stt.provider': ['local', 'groq', 'openai', 'mistral', 'xai', 'elevenlabs'],
  'tts.provider': [
    'edge', 'elevenlabs', 'openai', 'xai', 'minimax',
    'mistral', 'gemini', 'neutts', 'kittentts', 'piper'
  ],
  ```

  Any provider name not on this list — including `volcengine` — is invisible in the GUI dropdown even after the plugin registers successfully.
- Model providers behave differently because the GUI populates the model provider list from `provider_registry` at runtime; TTS/STT panels have not been migrated yet.

**Affected Hermes versions.** Confirmed on Hermes Agent up to at least `v0.17.0` (2026.6.19) / upstream `56a8e81d`. Future desktop releases may migrate the TTS/STT dropdowns to a dynamic registry query and resolve this without any change to this plugin.

**Workarounds.** Pick whichever fits how the user actually invokes voice features:

1. **Edit `config.yaml` directly** (works everywhere, recommended for GUI-only users):

   ```yaml
   # ~/.hermes/profiles/<name>/config.yaml
   tts:
     provider: volcengine
   stt:
     enabled: true
     provider: volcengine
   ```

   Or from a terminal:

   ```bash
   hermes config edit         # opens config.yaml in $EDITOR
   # or non-interactive:
   hermes config set tts.provider volcengine
   hermes config set stt.enabled true
   hermes config set stt.provider volcengine
   ```

   Once persisted, the GUI honours the value at runtime — voice output uses Volcengine even though the dropdown does not display `volcengine`. In most GUI builds the field is rendered as free-text once the value is outside the whitelist; if the field remains locked as a dropdown, keep the setting in `config.yaml` and avoid re-opening the field in the GUI (opening it may reset to a whitelisted default when saved).

2. **CLI voice paths already work.** `hermes tools` picker, `hermes chat` voice output (`text_to_speech` tool), and voice dictation all resolve through the plugin registry and use `volcengine` without any GUI changes.

3. **Automated setup via `install.sh`.** The bundled installer writes `tts.provider: volcengine` and `stt.provider: volcengine` for you when its defaults are kept (`--set-default-tts` / `--set-default-stt`). Preferring the installer avoids the GUI dropdown altogether.

4. **Upstream tracking.** If you need this fixed at the source, the relevant piece is `apps/desktop/src/app/settings/constants.ts` — the dropdown needs to switch from a static array to `useTtsProviders()` / `useSttProviders()` hooks that query the runtime registry. Follow the `register_tts_provider()` hook work in the upstream Hermes repo (issue `#30398`, PR `#31745`).

**How to verify the plugin is genuinely working despite the missing dropdown entry.**

```bash
# 1. The plugin is enabled and registered
hermes plugins list --plain --enabled | grep -i volcengine

# 2. The TTS/STT registry contains 'volcengine' at runtime
python -c "from agent.tts_registry import list_providers; print(list_providers())"
python -c "from agent.transcription_registry import list_providers; print(list_providers())"

# 3. Real end-to-end round trip (requires VOLCENGINE_API_KEY set)
hermes chat -z 'say hello in Chinese'   # observe TTS audio output uses Volcengine
```

If step 1 and step 2 both show `volcengine`, the plugin is fine and the missing dropdown row is purely a GUI cosmetic issue.

## Verification

Run the test suite:

```bash
uv run pytest -q
```

Check plugin enablement in a Hermes profile:

```bash
hermes plugins list --plain --enabled
```

Expected registry keys include:

```text
model-providers/volcengine
image_gen/volcengine
video_gen/volcengine
web/volcengine
tts/volcengine
transcription/volcengine
```

A real TTS → STT roundtrip smoke test should only be run after explicitly providing a valid speech API key in `.env`.
