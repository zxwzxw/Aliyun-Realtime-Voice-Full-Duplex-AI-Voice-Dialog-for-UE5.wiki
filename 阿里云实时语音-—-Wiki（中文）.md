# 阿里云实时语音 — Wiki（中文）

基于 **阿里云百炼 (Model Studio)** 的 UE5 运行时插件，实现低延迟、全双工的语音对话：

```
麦克风 PCM → Paraformer 实时语音识别 → Qwen 流式大模型 → CosyVoice 实时语音合成 PCM
```

支持蓝图，并提供可直接对接 **MetaHumanAudioToFaceRuntime** 的 PCM 流事件。

- 支持引擎：UE 5.6 / 5.7 / 5.8
- 平台：Win64
- 模块：`AliyunRealtimeVoice`（Runtime）
- 插件依赖：`AudioCapture`（引擎自带插件）

---

## 1. 流水线

1. 采集麦克风，混为单声道并重采样到 `Mic Sample Rate`（默认 16 kHz）。
2. 通过 DashScope WebSocket 把 PCM 流式送给 **Paraformer 实时识别**；中间结果触发 `OnAsrText`，
   整句结束触发 `OnAsrFinal`。
3. 整句文本（加上历史 + 系统人设）以 `stream=true` 发送到 **Qwen OpenAI 兼容** 接口；增量触发 `OnAssistantText`。
4. 流式文本攒成片段送给 **CosyVoice 实时合成**；返回的 PCM 触发
   `OnTtsAudioStarted` / `OnTtsAudioChunk` / `OnTtsAudioFinished`，并可在本地播放。

---

## 2. 快速上手

1. 在项目中启用 **AliyunRealtimeVoice**。
2. 给 Actor 添加 **Aliyun Realtime Voice Component**。
3. 填写 **Config → API Key**（必填），可选填 **Workspace ID** 与 **Region**。
4. 点击运行。默认开启了 *Auto Start On Begin Play* + *Auto Start Microphone*，直接说话即可。

---

## 3. 服务域名

域名只由 **Region** 决定；业务空间通过 `X-DashScope-WorkSpace` 请求头传递。

| 服务 | 中国（北京） | 新加坡 |
| --- | --- | --- |
| ASR / TTS | `wss://dashscope.aliyuncs.com/api-ws/v1/inference` | `wss://dashscope-intl.aliyuncs.com/api-ws/v1/inference` |
| LLM | `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions` | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1/chat/completions` |

如需专属部署，使用 **Custom ASR/TTS WebSocket URL** 与 **Custom LLM Endpoint** 覆盖。

---

## 4. 配置说明

### 必填
- **API Key** — 百炼 API Key。
- **Workspace ID** — 可选，仅在使用非默认业务空间时填写（走请求头，不改域名）。
- **Region** — `China Beijing` / `Singapore`。

### LLM
- **LLM Model**（`qwen3.6-plus`）、**System Prompt**、**Custom LLM Endpoint**、**Max History Turns**（0=无状态）、
  **Max Tokens**、**Temperature**、**Disable Thinking**（发送 `enable_thinking=false`，混合思考的 Qwen3 可降低延迟）。

### ASR
- **Input Mode**（`Audio` / `Text` / `Audio + Text`）、**ASR Model**（`paraformer-realtime-v2`）、
  **ASR End Silence (ms)**、**Language Hints**（如 `zh,en`）、**Custom ASR WebSocket URL**。

### TTS
- **TTS Model**（`cosyvoice-v3-flash`）、**Voice**（`longanyang`）、**TTS Sample Rate**（建议 24000）、
  **Custom TTS WebSocket URL**、**Chunk Flush Characters**、**TTS Volume / Rate / Pitch**。

### 高级
- **Mic Sample Rate**（16000）、**ASR Heartbeat**。

### 组件行为 / 音频输出
- **Auto Start On Begin Play**、**Auto Start Microphone**、**Mute Mic While AI Speaks**、
  **Mic Reopen Delay After Speaking (s)**（保持麦克风静音直到缓冲音频放完, 默认 0.5）、
  **Auto Say Hello**、**Hello Greeting**、**Microphone Device Index**、**Output Volume**、**Play TTS Locally**、
  **External Audio Component (3D)**、**TTS End Gap Timeout (s)**。

> **编辑器界面：** 所有标签均为英文；每个属性、事件、函数都带有中英文双语 Tooltip —— 鼠标悬停在任意字段或蓝图引脚上即可看到两种语言。

---

## 5. API 一览

**函数：** `StartSession`、`StopSession`、`IsSessionActive`、`GetCurrentAsrText`、
`GetCurrentAssistantText`、`SayHello`、`SendText`、`StartMicrophone`、`StopMicrophone`、`SetMicMuted`、
`HasMicrophone`、`GetMicrophoneCount`、`GetMicrophoneNames`、`GetDefaultMicrophoneIndex`、
`SetMicrophoneDevice`、`InterruptSpeaking`、`ClearHistory`。

**事件：** `OnSessionStarted`、`OnSessionFinished`、`OnError(Code, Message)`、`OnAsrText(Text)`、
`OnAsrFinal(Text)`、`OnAssistantText(Text)`、`OnAssistantFinal(Text)`、`OnAssistantSpeechStart`、
`OnAssistantSpeechEnd`、`OnUserInterrupt`、`OnTtsAudioStarted(SampleRate, NumChannels)`、
`OnTtsAudioChunk(Pcm16Bytes, SampleRate, NumChannels)`、`OnTtsAudioFinished`。

用法见 [BlueprintGuide](BlueprintGuide.md) 与 [CppGuide](CppGuide.md)。

---

## 6. MetaHuman

把 `OnTtsAudioStarted/Chunk/Finished` 接到 MetaHumanAudioToFace 的
`BeginAudioStream/FeedAudioStream/EndAudioStream`，TTS 采样率保持 24 kHz，并只让一方播放音频
（若由 MetaHuman 播放，则把 **Play TTS Locally** 关掉）。详见 [MetaHumanIntegration](MetaHumanIntegration.md)。

---

## 7. 常见问题

| 现象 | 可能原因 / 解决 |
| --- | --- |
| 报 `API Key 未填写` | 填写 **Config → API Key**。 |
| ASR/TTS WebSocket 连接失败 | 检查 Key/区域/网络；确认模型已在账号开通。 |
| LLM HTTP 4xx | 模型 ID 不可用，或对非混合模型发送了 `enable_thinking` —— 改用有效 **LLM Model** 或关闭 **Disable Thinking**。 |
| TTS 报 `task-failed` | 账号未开通该 **TTS Model**/**Voice** —— 换成支持的组合。 |
| 只有第一句有声音 | 1.0.1 已修复（每轮新建 TTS 连接），请确认版本 ≥ 1.0.1。 |
| 回答说到一半就断了（偶发） | **TTS End Gap Timeout** 在 CosyVoice 音频流的正常间隙里误触发了。1.0.5 已修复（该超时改为仅在发送 `finish-task` 之后作为「卡死兜底」生效，每次发送都会重置计时窗口，默认值提高到 3.0 秒）。网络很慢时可继续调大 **TTS End Gap Timeout (s)**，或设为 0 完全依赖服务端的 `task-finished`。 |
| 回答说到一半就停了，尤其是聊了一会儿之后较长的回答 | LLM 撞到了 token 上限：Qwen 把整段回复都算进 **Max Tokens**，超出后就以 `finish_reason = "length"` 结束输出 —— 这在插件看来和一段正常完整回复一样（没有报错、也没有间隙）。1.0.7 已把默认值从 256 提升到 **2048**。请确认 **Max Tokens**（LLM ▸ Advanced）显示 2048；旧蓝图若已把它存成 256，会保留旧值，需要手动调大。发生截断时日志会打印 `LLM reply TRUNCATED by Max Tokens (finish_reason=length, MaxTokens=…)`。 |
| AI 听到自己 / 一直说停不下来 | 开启 **Mute Mic While AI Speaks**。若仍循环（因为 MetaHuman 等缓冲播放器在网络流结束后还在放音），1.0.2 已修复（麦克风保持静音直到播放真正放完）；扬声器/房间回声长可调大 **Mic Reopen Delay After Speaking (s)**。用耳机可彻底避免。 |
| 声音重叠 / 偏大 | 本组件和 MetaHuman 同时在播放音频 —— 由 MetaHumanAudioToFace 播放时，请把 **Play TTS Locally** 关掉。 |
| 对话几分钟后就不再回复 | DashScope 的实时语音识别任务有最长时长/空闲限制，到点后会结束识别任务。1.0.6 已修复——会话存续期间自动重连 ASR，长时间对话也能持续工作。请确认版本 ≥ 1.0.6。 |
| 没有麦克风输入 | 检查 **Microphone Device Index** / `Get Microphone Names`，以及系统麦克风权限。 |

---

## 8. 安全

游戏客户端内的 API Key 属于敏感信息。对外发布时请通过自有后端转发请求，不要把 Key 直接打包进客户端。插件不会记录 Key。
