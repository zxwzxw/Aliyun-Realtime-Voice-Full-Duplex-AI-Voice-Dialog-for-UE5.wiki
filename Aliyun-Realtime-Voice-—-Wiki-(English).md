# Aliyun Realtime Voice — Wiki (English)

A UE5 runtime plugin for a low-latency, full-duplex voice dialog built on **Aliyun Model Studio (百炼)**:

```
Microphone PCM → Paraformer realtime ASR → Qwen streaming LLM → CosyVoice realtime TTS PCM
```

Blueprint-friendly, with PCM stream events ready for **MetaHumanAudioToFaceRuntime**.

- Supported engine: UE 5.6 / 5.7 / 5.8
- Platform: Win64
- Module: `AliyunRealtimeVoice` (Runtime)
- Plugin dependency: `AudioCapture` (engine plugin)

---

## 1. Pipeline

1. The microphone is captured, downmixed to mono and resampled to `Mic Sample Rate` (default 16 kHz).
2. PCM is streamed to **Paraformer realtime ASR** over a DashScope WebSocket; partials raise `OnAsrText`,
   the finalized utterance raises `OnAsrFinal`.
3. The final text (plus history + system prompt) is sent to the **Qwen OpenAI-compatible** chat endpoint
   with `stream=true`; deltas raise `OnAssistantText`.
4. Streamed text is chunked and sent to **CosyVoice realtime TTS**; returned PCM raises
   `OnTtsAudioStarted` / `OnTtsAudioChunk` / `OnTtsAudioFinished` and is optionally played locally.

---

## 2. Quick start

1. Enable **AliyunRealtimeVoice** for the project.
2. Add **Aliyun Realtime Voice Component** to an Actor.
3. Set **Config → API Key** (required). Optionally set **Workspace ID** and **Region**.
4. Press Play. With *Auto Start On Begin Play* + *Auto Start Microphone* (both on by default), just talk.

---

## 3. Endpoints

The host depends only on **Region**; the workspace is passed in the `X-DashScope-WorkSpace` header.

| Service | China (Beijing) | Singapore |
| --- | --- | --- |
| ASR / TTS | `wss://dashscope.aliyuncs.com/api-ws/v1/inference` | `wss://dashscope-intl.aliyuncs.com/api-ws/v1/inference` |
| LLM | `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions` | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1/chat/completions` |

Override with the **Custom ASR/TTS WebSocket URL** and **Custom LLM Endpoint** fields for dedicated hosts.

---

## 4. Configuration reference

### Required
- **API Key** — Model Studio API key.
- **Workspace ID** — optional; non-default workspace only (header, not host).
- **Region** — `China Beijing` / `Singapore`.

### LLM
- **LLM Model** (`qwen3.6-plus`), **System Prompt**, **Custom LLM Endpoint**, **Max History Turns** (0 = stateless),
  **Max Tokens**, **Temperature**, **Disable Thinking** (sends `enable_thinking=false`, lower latency for hybrid Qwen3).

### ASR
- **Input Mode** (`Audio` / `Text` / `Audio + Text`), **ASR Model** (`paraformer-realtime-v2`),
  **ASR End Silence (ms)**, **Language Hints** (e.g. `zh,en`), **Custom ASR WebSocket URL**.

### TTS
- **TTS Model** (`cosyvoice-v3-flash`), **Voice** (`longanyang`), **TTS Sample Rate** (24000 recommended),
  **Custom TTS WebSocket URL**, **Chunk Flush Characters**, **TTS Volume / Rate / Pitch**.

### Advanced
- **Mic Sample Rate** (16000), **ASR Heartbeat**.

### Component-level (Behavior / Audio Output)
- **Auto Start On Begin Play**, **Auto Start Microphone**, **Mute Mic While AI Speaks**,
  **Mic Reopen Delay After Speaking (s)** (keeps the mic muted until buffered playback drains; default 0.5),
  **Auto Say Hello**, **Hello Greeting**, **Microphone Device Index**, **Output Volume**, **Play TTS Locally**,
  **External Audio Component (3D)**, **TTS End Gap Timeout (s)**.

> **Editor UI:** every label is English; every property, event and function has a bilingual (中文 + English)
> tooltip — hover any field or Blueprint pin to see both languages.

---

## 5. API reference

**Functions:** `StartSession`, `StopSession`, `IsSessionActive`, `GetCurrentAsrText`,
`GetCurrentAssistantText`, `SayHello`, `SendText`, `StartMicrophone`, `StopMicrophone`, `SetMicMuted`,
`HasMicrophone`, `GetMicrophoneCount`, `GetMicrophoneNames`, `GetDefaultMicrophoneIndex`,
`SetMicrophoneDevice`, `InterruptSpeaking`, `ClearHistory`.

**Events:** `OnSessionStarted`, `OnSessionFinished`, `OnError(Code, Message)`, `OnAsrText(Text)`,
`OnAsrFinal(Text)`, `OnAssistantText(Text)`, `OnAssistantFinal(Text)`, `OnAssistantSpeechStart`,
`OnAssistantSpeechEnd`, `OnUserInterrupt`, `OnTtsAudioStarted(SampleRate, NumChannels)`,
`OnTtsAudioChunk(Pcm16Bytes, SampleRate, NumChannels)`, `OnTtsAudioFinished`.

See [BlueprintGuide](BlueprintGuide.md) and [CppGuide](CppGuide.md) for usage.

---

## 6. MetaHuman

Wire `OnTtsAudioStarted/Chunk/Finished` to MetaHumanAudioToFace `BeginAudioStream/FeedAudioStream/EndAudioStream`,
keep TTS at 24 kHz, and pick one audio owner (set **Play TTS Locally = false** if MetaHuman plays it).
See [MetaHumanIntegration](MetaHumanIntegration.md).

---

## 7. Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| `API Key 未填写` error | Set **Config → API Key**. |
| ASR/TTS WebSocket connection failed | Check key/region/network; verify the model is enabled on your account. |
| LLM HTTP 4xx | Model id not available, or `enable_thinking` sent to a non-hybrid model — set a valid **LLM Model** or turn off **Disable Thinking**. |
| `task-failed` on TTS | The **TTS Model**/**Voice** isn't enabled for your account — pick a supported pair. |
| Only the first reply has audio | Fixed in 1.0.1 (fresh TTS connection per turn). Make sure you're on ≥ 1.0.1. |
| AI reply cut off mid-sentence (intermittent) | The **TTS End Gap Timeout** fired during a normal gap in CosyVoice's audio stream. Fixed in 1.0.5 (the timeout is now a stall-only fallback armed after `finish-task`, with its window reset on each send and a 3.0 s default). On very slow links, raise **TTS End Gap Timeout (s)** further, or set it to 0 to rely solely on the server's `task-finished`. |
| AI reply cut off mid-sentence, especially on longer / later answers | The LLM hit its token cap: Qwen counts the whole reply against **Max Tokens** and ends the stream with `finish_reason = "length"`, which looks like a normal complete reply (no error, no gap). The default was raised from 256 to **2048** in 1.0.7. Confirm **Max Tokens** (LLM ▸ Advanced) reads 2048 — an older Blueprint that serialized 256 keeps the old value and must be raised by hand. The log prints `LLM reply TRUNCATED by Max Tokens (finish_reason=length, MaxTokens=…)` whenever this happens. |
| AI hears itself / talks forever in a loop | Enable **Mute Mic While AI Speaks**. If it still loops because a buffered player (MetaHuman) keeps playing after the stream ends, this is fixed in 1.0.2 (mic stays muted until playback drains); increase **Mic Reopen Delay After Speaking (s)** if your speakers/room have a long tail. Headphones avoid it entirely. |
| Double / louder voice | Both this component **and** MetaHuman are playing the audio — set **Play TTS Locally = false** when MetaHumanAudioToFace plays it. |
| Conversation stops responding after a few minutes | DashScope ends the realtime ASR task after a max-duration / idle limit. Fixed in 1.0.6 — ASR is reconnected automatically while the session is live, so long chats keep working. Make sure you're on ≥ 1.0.6. |
| No mic input | Check **Microphone Device Index** / `Get Microphone Names`, and OS mic permissions. |

---

## 8. Security

API keys in a game client are sensitive. For public distribution, proxy requests through your own backend
rather than shipping the key. The plugin never logs the key.
