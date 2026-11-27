# 核实出处

每一条清单条目是哪天、在哪核实的（2026-11-27 这一版）。更新条目时在这里改对应的行。

通用的核实方法：

- 文件名、字节数、SHA-256：Hugging Face 接口 `https://huggingface.co/api/models/<仓库>/tree/main/<目录>`（逐个文件比对，`lfs.oid` 是 SHA-256）。
- 用到哪些文件：ComfyUI 官方模板 `https://github.com/Comfy-Org/workflow_templates`（`templates/<模板>.json` 里登记的模型），对照官方教程 `https://docs.comfy.org/tutorials/...`。
- 预览图：模板仓库的 `templates/<模板>-1.webp`，放之前用只取响应头的请求确认能打开。
- 许可：Hugging Face 模型页的许可标签与 LICENSE 原文。
- 云端接口：应用内置的接入预设（预设本身 2026-11-15 按各家官方文档核对），链接是各家官方文档。
- Ollama：Ollama 模型库页面 `https://ollama.com/library/<模型>` 上的档名、大小、上下文长度与 vision / tools 标记；许可取自 Hugging Face 官方模型页。
- 下载量（社区优化版）：Hugging Face 接口 `https://huggingface.co/api/models/<仓库>` 的 `downloads`，查到什么写什么。
- 应用自带的 Skill：按应用仓库的 Skill 清单（server/skills/INDEX.md，2026-11-27）生成，随应用发布。

## 对话模型

| 条目 | 出处 | 核实记录 |
| --- | --- | --- |
| `api-openai-chat` OpenAI 兼容 · 对话（能看图） | <https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-anthropic-chat` Anthropic Claude · 对话（能看图） | <https://platform.claude.com/docs/en/api/messages/create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `ollama-qwen3-vl` Qwen3-VL（通义千问视觉） | <https://ollama.com/library/qwen3-vl> | 2026-11-27 在 Ollama 模型库页面核对了各档名字、大小、上下文长度和“vision / tools”能力标记；许可取自 Hugging Face 官方模型页。显存要求页面上没写，以官方页面为准。 |
| `ollama-gemma4` Gemma 4（Google） | <https://ollama.com/library/gemma4> | 2026-11-27 在 Ollama 模型库页面核对了各档名字、大小、上下文长度和“vision / tools”能力标记；许可取自 Hugging Face 官方模型页。显存要求页面上没写，以官方页面为准。 |
| `ollama-qwen3.5` Qwen3.5（通义千问） | <https://ollama.com/library/qwen3.5> | 2026-11-27 在 Ollama 模型库页面核对了各档名字、大小、上下文长度和“vision / tools”能力标记；许可取自 Hugging Face 官方模型页。显存要求页面上没写，以官方页面为准。 |

## 图片模型

| 条目 | 出处 | 核实记录 |
| --- | --- | --- |
| `api-openai-image` OpenAI 兼容 · 图像 | <https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-minimax-image` MiniMax H3-Image · 图像 | <https://platform.minimax.io/docs/api-reference/video-generation-v2-create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-ark-image` 火山方舟 Seedream 5.5 · 图像 | <https://www.volcengine.com/docs/82379/1520757> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `z-image-turbo` Z-Image-Turbo 文生图 | <https://docs.comfy.org/tutorials/image/z-image/z-image-turbo><br><https://huggingface.co/Comfy-Org/Z-Image-Turbo> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 image_z_image_turbo / image_z_image_turbo_int8 登记的文件一致；显存说法取自官方教程；许可取自 Tongyi-MAI 官方模型页。 |
| `flux2-klein-4b` FLUX.2 Klein 4B 文生图（蒸馏版） | <https://docs.comfy.org/tutorials/flux/flux-2-klein><br><https://huggingface.co/Comfy-Org/Flux-2-Klein-4B> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 image_flux2_klein_text_to_image 登记的文件一致；显存与速度取自官方教程；许可取自 Hugging Face 模型页标签。 |
| `qwen-image-2.1` Qwen Image 2.1 文生图与改图 | <https://docs.comfy.org/tutorials/image/qwen/qwen-image-2-1><br><https://huggingface.co/Comfy-Org/Qwen-Image-2.1> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 image_qwen_image_2_1_t2i 登记的文件一致；许可读的是官方 LICENSE 原文。 |
| `qwen-image-2.1-lightning` Qwen Image 2.1 Lightning 4 步 LoRA（社区优化 · 非官方） | <https://docs.comfy.org/tutorials/image/qwen/qwen-image-2-1><br><https://huggingface.co/lightx2v/Qwen-Image-2.1-Lightning> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口；用法与提醒取自 ComfyUI 官方 Qwen Image 2.1 教程（文档称其为 unofficial）；作者页面没有许可标签，照实写。作者仓库下载量约 13 万（Hugging Face 接口，2026-11-27）。 |

## 视频模型

| 条目 | 出处 | 核实记录 |
| --- | --- | --- |
| `api-minimax-video` MiniMax H3 · 视频（云端） | <https://platform.minimax.io/docs/api-reference/video-generation-v2-create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-ark-video` 火山方舟 Seedance 2.5 · 视频 | <https://www.volcengine.com/docs/82379/1520757> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-fal-video` fal.ai · Seedance 2.0 / 可灵 O3 Pro | <https://docs.fal.ai/model-endpoints/queue> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-kling-video` 可灵 3.0 · 文生视频 | <https://app.klingai.com/global/dev/document-api/api/video/3-0-omni> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-dashscope-video` 阿里云百炼 万相 2.7 · 图生视频 | <https://help.aliyun.com/zh/model-studio/image-to-video-general-api-reference> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-runway-video` Runway gen4.5 · 图生视频 | <https://docs.dev.runwayml.com/> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `minimax-h3-ref2va` MiniMax H3 参考图生视频（开源权重） | <https://docs.comfy.org/tutorials/video/minimax/minimax-h3><br><https://huggingface.co/Comfy-Org/MiniMax-H3> | 2026-11-27 从 Hugging Face 接口逐个核对了文件名、字节数与 SHA-256；许可、商用限制与 ComfyUI 最低版本取自官方文档与模型页。 |
| `minimax-h3-fl2va` MiniMax H3 首尾帧生视频（开源权重） | <https://docs.comfy.org/tutorials/video/minimax/minimax-h3><br><https://huggingface.co/Comfy-Org/MiniMax-H3> | 2026-11-27 从 Hugging Face 接口逐个核对了文件名、字节数与 SHA-256；许可、商用限制与 ComfyUI 最低版本取自官方文档与模型页。预览图取自官方模板 video_minimax_h3_i2v（模板里登记的扩散模型是 minimax_h3_fl2va_pruned_int8_convrot）。 |
| `wan22-ti2v-5b` Wan 2.2 TI2V 5B 图生视频 | <https://docs.comfy.org/tutorials/video/wan/wan2_2><br><https://huggingface.co/Comfy-Org/Wan-2.2> | 2026-11-27 从 Hugging Face 接口核对了文件名、字节数与 SHA-256；显存说法与许可取自官方教程；与仓库里的 tools/colab/workflows/wan2.2-ti2v-5b-i2v.json 用的是同一套文件。 |
| `wan22-i2v-14b-flf2v` Wan 2.2 I2V 14B 首尾帧（四步 LoRA） | <https://docs.comfy.org/tutorials/video/wan/wan2_2><br><https://huggingface.co/Comfy-Org/Wan-2.2> | 2026-11-27 从 Hugging Face 接口核对了文件名、字节数与 SHA-256；许可取自官方教程；与仓库里的 tools/colab/workflows/wan2.2-i2v-14b-flf2v.json 用的是同一套文件。 |
| `ltx-2.3-i2v` LTX-2.3 图生视频（带声音） | <https://docs.comfy.org/tutorials/video/ltx/ltx-2-3><br><https://huggingface.co/Lightricks/LTX-2.3-fp8> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 video_ltx2_3_i2v 登记的文件一致；许可取自 Hugging Face 模型页与 LICENSE 原文。 |
| `hunyuan-video-1.5-i2v` HunyuanVideo 1.5 图生视频（720p） | <https://docs.comfy.org/tutorials/video/hunyuan/hunyuan-video-1-5><br><https://huggingface.co/Comfy-Org/Hunyuan-Video-1.5> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 video_hunyuan_video_1.5_720p_i2v 登记的文件一致；显存说法取自官方教程；许可读的是 LICENSE 原文。 |
| `seedvr2` SeedVR2 视频放大与修复 | <https://docs.comfy.org/tutorials/utility/seedvr2><br><https://huggingface.co/Comfy-Org/SeedVR2> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口（3B int8 与官方模板 utility_seedvr2_3b_int8_upscale_video 登记的一致，其余两档是官方教程列出的文件）；许可取自 Hugging Face 模型页。 |
| `realesrgan-x4plus` Real-ESRGAN 4 倍放大 | <https://docs.comfy.org/tutorials/utility/video-upscale><br><https://huggingface.co/Comfy-Org/Real-ESRGAN> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 utility-gan_upscaler 登记的文件一致；许可取自 Hugging Face 模型页标签（BSD-3-Clause）。 |
| `fasth3-8step` FastH3 8 步（MiniMax H3 蒸馏版）（社区优化 · 非官方） | <https://docs.comfy.org/tutorials/video/minimax/minimax-h3-fastvideo><br><https://huggingface.co/FastVideo/FastVideo-FastH3-Comfy><br><https://huggingface.co/FastVideo> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 video_fastvideo_fasth3_i2v 登记的文件一致；能力与代价取自 ComfyUI 官方 FastH3 文档；许可取自作者模型页（继承 MiniMax H3 社区许可）。作者仓库下载量约 61.7 万（Hugging Face 接口，2026-11-27）。 |
| `fasth3-omniref` FastH3 OmniRef 8 步（带参考）（社区优化 · 非官方） | <https://huggingface.co/FastVideo/FastH3-Omni-NVFP4-QAD-Comfy><br><https://huggingface.co/FastVideo/FastH3-Omni-Comfy><br><https://huggingface.co/FastVideo> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口（int8 档与官方模板 video_fasth3_ominiref_r2v 登记的一致；NVFP4 档 13773998700 字节，约 12.8GB）；硬件前提与“输出可能不同”取自作者模型页；许可取自作者模型页（MiniMax H3 社区许可）。 |
| `minimax-h3-ref2v-turbo-lora` MiniMax H3 参考生视频 4 步加速 LoRA（社区优化 · 非官方） | <https://docs.comfy.org/tutorials/video/minimax/minimax-h3-native><br><https://huggingface.co/Comfy-Org/MiniMax-H3><br><https://huggingface.co/lightx2v/Minimax-h3-Turbo> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口（与作者仓库 lightx2v/Minimax-h3-Turbo 里的同名文件一致）；代价说法取自 ComfyUI 官方 H3 原生工作流文档；许可继承 MiniMax H3。作者仓库下载量约 179 万（Hugging Face 接口，2026-11-27）。 |
| `minimax-h3-fl2v-turbo-lora` MiniMax H3 首尾帧加速 LoRA（8 步 / 4 步）（社区优化 · 非官方） | <https://docs.comfy.org/tutorials/video/minimax/minimax-h3-native><br><https://huggingface.co/Comfy-Org/MiniMax-H3><br><https://huggingface.co/lightx2v/Minimax-h3-Turbo> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口（8 步版与作者仓库同名文件一致）；代价说法取自 ComfyUI 官方 H3 原生工作流文档；许可继承 MiniMax H3。 |

## 音频模型

| 条目 | 出处 | 核实记录 |
| --- | --- | --- |
| `api-minimax-tts` MiniMax TTS 2.8 · 配音 | <https://platform.minimax.io/docs/api-reference/video-generation-v2-create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-openai-audio` OpenAI 兼容 · 配音与识别 | <https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `ace-step-1.5` ACE-Step 1.5 作曲（带人声） | <https://docs.comfy.org/tutorials/audio/ace-step/ace-step-v1-5><br><https://huggingface.co/Comfy-Org/ACE-Step-1.5> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 audio_ace_step_1_5_split 登记的文件一致；速度与显存说法取自官方教程；许可取自 Hugging Face 模型页标签。官方模板的预览是音频，没有图。 |
| `stable-audio-3-medium` Stable Audio 3 Medium 音效与配乐 | <https://docs.comfy.org/tutorials/audio/stable-audio/stable-audio-3><br><https://huggingface.co/Comfy-Org/stable-audio-3> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 audio_stable_audio_3_medium 登记的文件一致；Comfy-Org 打包仓库不需要登录即可下载；许可说法取自官方教程与模型页标签。 |

## Skill

全部 32 条应用自带，不用下载：

 `skill-one-pager`、`skill-scene-breakdown`、`skill-causality-check`、`skill-cold-read`、`skill-dialogue-polish`、`skill-film-type`、`skill-duration-ledger`、`skill-scene-intent`、`skill-coverage`、`skill-segment-writing`、`skill-blocking-memory`、`skill-generation-units`、`skill-keyframe-design`、`skill-character-continuity`、`skill-micro-expression`、`skill-camera-moves`、`skill-take-review`、`skill-retro`、`skill-pacing-fix`、`skill-edit-transitions`、`skill-sound-layers`、`skill-title-cover`、`skill-model-minimax-h3`、`skill-risk-smile`、`skill-risk-skin-color`、`skill-risk-hands`、`skill-risk-plastic-skin`、`skill-risk-lookalike-crowd`、`skill-risk-slow-words`、`skill-risk-midclip-cut`、`skill-risk-negation`、`skill-risk-speaker-mismatch`
