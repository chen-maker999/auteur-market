# 核实出处

每一条清单条目是哪天、在哪核实的（2026-11-27 这一版）。更新条目时在这里改对应的行。

通用的核实方法：

- 文件名、字节数、SHA-256：Hugging Face 接口 `https://huggingface.co/api/models/<仓库>/tree/main/<目录>`（逐个文件比对，`lfs.oid` 是 SHA-256）。
- 用到哪些文件：ComfyUI 官方模板 `https://github.com/Comfy-Org/workflow_templates`（`templates/<模板>.json` 里登记的模型），对照官方教程 `https://docs.comfy.org/tutorials/...`。
- 预览图：模板仓库的 `templates/<模板>-1.webp`，放之前用只取响应头的请求确认能打开。
- 许可：Hugging Face 模型页的许可标签与 LICENSE 原文。
- 云端接口：应用内置的接入预设（预设本身 2026-11-15 按各家官方文档核对），链接是各家官方文档。
- Ollama：Ollama 模型库页面 `https://ollama.com/library/<模型>`（能力标记 vision / tools）与 `https://ollama.com/library/<模型>/tags`（各档名字、大小、上下文长度、“Text, Image input”）；许可取自 Hugging Face 官方模型页。
- 本地对话模型的参数量、能不能看图、上下文、函数调用：Hugging Face 接口 `https://huggingface.co/api/models/<仓库>?expand[]=safetensors&expand[]=config`（`safetensors.total` 是参数总数，含视觉部分；`pipeline_tag` 为 image-text-to-text）与官方模型卡原文；混合专家模型的“总参数 / 激活参数”照模型卡原话。
- 显存 / 内存：只写官方给的（Google Gemma 文档的显存表、Meta / Mistral 模型卡里的说法），其余写“以官方页面为准”。
- llama.cpp：启动命令的写法（`-hf 仓库:量化档`、自动下载 mmproj、`--port`，默认地址 `127.0.0.1:9931`）取自 llama.cpp 官方文档 `https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md` 与 `docs/multimodal.md`。
- 示意封面：清单维护者用 AI 生成（见文末“封面”）。
- 下载量（社区优化版）：Hugging Face 接口 `https://huggingface.co/api/models/<仓库>` 的 `downloads`，查到什么写什么。
- 应用自带的 Skill：按应用仓库的 Skill 清单（server/skills/INDEX.md，2026-11-27）生成，随应用发布。

## 对话模型

| 条目 | 出处 | 核实记录 |
| --- | --- | --- |
对话模型以本地开源大模型为主（用户 2026-11-27：“对话模型需要的是本地 LLM，放参数小于 70B 的上去”）。本应用的导演、执行、看图看片三个角色都要求能看图，导演、执行和看图看片的检查任务还要求能调用工具（`src/agent/core/models.ts`、`shared/visionOnly.ts`），所以本地条目只收能看图、能调用工具的。

| 条目 | 参数量（Hugging Face 接口 / 模型卡） | 出处 | 核实记录 |
| --- | --- | --- | --- |
| `ollama-qwen3.8` Qwen3.8 27B | 稠密；模型卡写语言模型 27B，接口总数 27.78B（含视觉） | <https://ollama.com/library/qwen3.8><br><https://huggingface.co/Qwen/Qwen3.8-27B> | 2026-11-27 Ollama 模型库：标 vision / tools / thinking；档 `27b-q4_K_M` 18GB、`27b-q8_0` 30GB、`27b-bf16` 56GB，上下文 256K，输入 Text, Image。Hugging Face：image-text-to-text，许可 apache-2.0，原生上下文 262,144。显存官方没写。 |
| `ollama-qwen3.6` Qwen3.6 27B / 35B-A3B | 27B 稠密（接口 27.78B）；35B-A3B 混合专家，模型卡写“35B in total and 3B activated”（接口 35.95B） | <https://ollama.com/library/qwen3.6><br><https://huggingface.co/Qwen/Qwen3.6-27B><br><https://huggingface.co/Qwen/Qwen3.6-35B-A3B> | 2026-11-27 Ollama：vision / tools / thinking；`27b-q4_K_M` 17GB、`27b-q8_0` 30GB、`35b-a3b-q4_K_M` 24GB、`35b-a3b-q8_0` 39GB，上下文 256K。Hugging Face：image-text-to-text，apache-2.0，256 个专家、每词激活 8 路由 + 1 共享。显存官方没写。 |
| `ollama-qwen3.5` Qwen3.5 2B / 4B / 9B | 接口 2.27B / 4.66B / 9.65B（含视觉） | <https://ollama.com/library/qwen3.5><br><https://huggingface.co/Qwen/Qwen3.5-9B> | 2026-11-27 Ollama：vision / tools / thinking；`2b-q4_K_M` 1.9GB、`4b-q4_K_M` 3.3GB、`9b-q4_K_M` 6.6GB、`9b-q8_0` 10GB，上下文 256K。27B / 35B-A3B 两档改由 Qwen3.6 / 3.8 条目提供。显存官方没写。 |
| `ollama-gemma4` Gemma 4 | E2B / E4B（有效 2.3B / 4.5B，含嵌入 5.1B / 8B）、12B（11.95B）、26B A4B（总 25.2B、激活 3.8B）、31B（30.7B） | <https://ollama.com/library/gemma4><br><https://huggingface.co/google/gemma-4-31B-it><br><https://ai.google.dev/gemma/docs/core> | 2026-11-27 Ollama：vision / tools / thinking / audio；`e2b-it-q4_K_M` 4.6GB、`e4b-it-q4_K_M` 6.6GB（上下文 128K），`12b-it-q4_K_M` 8.0GB、`26b-a4b-it-q4_K_M` 18GB、`31b-it-q4_K_M` 20GB、`31b-it-q8_0` 34GB（256K）。模型卡：所有档能看图、原生函数调用。显存取自 Google 官方表（只算权重）：4 位 2.9 / 4.5 / 6.7 / 14.4 / 17.5GB，8 位 5.7 / 8.9 / 13.4 / 28.8 / 34.9GB，16 位 11.4 / 17.9 / 26.7 / 57.7 / 69.9GB。许可 Apache 2.0。 |
| `ollama-muse-glimmer` Muse Glimmer 30B（Meta） | 稠密；模型卡写约 29.6B（含约 1.8B 视觉编码器），接口 29.78B | <https://ollama.com/library/muse-glimmer><br><https://huggingface.co/meta-models/Muse-Glimmer-30B> | 2026-11-27 Ollama：vision / tools / thinking；`30b-q4_K_M` 18GB、`30b-q8_0` 31GB、`30b-bf16` 57GB，上下文 128K。Hugging Face：组织 meta-models 为认证的“Meta Inc.”，作者 Meta Superintelligence Lab，2026 年 8 月发布，Apache 2.0（另附使用政策）。显存取自模型卡：全精度 64GB，两种约 4 位量化面向 32GB / 24GB。 |
| `ollama-ministral-3` Ministral 3 3B / 8B / 14B | 模型卡：13.5B + 0.4B 视觉、8.4B + 0.4B、3.4B + 0.4B（接口 13.95B / 8.92B / 3.85B） | <https://ollama.com/library/ministral-3><br><https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512> | 2026-11-27 Ollama：vision / tools；`3b-instruct-2512-q4_K_M` 3.0GB、`8b-…-q4_K_M` 6.0GB、`14b-…-q4_K_M` 9.1GB、`14b-…-q8_0` 15GB，上下文 256K。模型卡：原生函数调用，FP8 下 14B / 8B / 3B 能放进 24 / 12 / 8GB 显存。许可 apache-2.0。 |
| `llamacpp-glm-4.6v-flash` GLM-4.6V-Flash（智谱） | 模型卡写 9B，接口 10.29B（含视觉） | <https://huggingface.co/zai-org/GLM-4.6V-Flash><br><https://huggingface.co/ggml-org/GLM-4.6V-Flash-GGUF><br><https://github.com/zai-org/GLM-V> | 2026-11-27 Ollama 模型库没有（`/library/glm-4.6v-flash` 404），智谱 GLM-V 仓库指向 ggml-org 的 GGUF 合集。文件（Hugging Face 接口）：`GLM-4.6V-Flash-Q4_K_M.gguf` 6166577888 字节、`GLM-4.6V-Flash-Q8_0.gguf` 9999614816 字节、`mmproj-GLM-4.6V-Flash-Q8_0.gguf` 980055680 字节，SHA-256 见清单。模型卡：训练上下文 128K、原生函数调用，许可 MIT。显存官方没写。 |
| `api-openai-chat` OpenAI 兼容 · 对话（能看图） | 云端接口 | <https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的对话模型标了能看图、能调用工具。 |
| `api-anthropic-chat` Anthropic Claude · 对话（能看图） | 云端接口 | <https://platform.claude.com/docs/en/api/messages/create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的对话模型标了能看图、能调用工具。 |

用户点名的两个型号：“qwen3.8 27b” 就是 `Qwen/Qwen3.8-27B`（Ollama `qwen3.8:27b`）；“qwen3.6 35b A3B” 就是 `Qwen/Qwen3.6-35B-A3B`（Ollama `qwen3.6:35b-a3b`）。两个都存在，名字与用户说的一致。

查过、没收的（2026-11-27）：

| 模型 | 没收的原因 |
| --- | --- |
| Qwen3-VL（原 `ollama-qwen3-vl`） | 2025 年的视觉专用版，已被原生多模态的 Qwen3.5 / 3.6 / 3.8 取代，换成上面三条 |
| Qwen3.8-Flash-Next | 接口总数约 180B，超过 70B |
| GLM-5.3-Flash（智谱） | 接口总数约 321B，超过 70B；Ollama 上只有云端档 |
| DeepSeek-V4-Flash-Vision-Exp / V4.1-Flash | 接口总数约 305B / 763B，超过 70B；DeepSeek 的小型蒸馏模型（R1-Distill 1.5B–70B）接口上都是 text-generation，只能读文字，本应用用不上 |
| Llama 4 Scout（Meta） | 接口总数约 109B，超过 70B；Meta 现在的小型开放模型是上面的 Muse Glimmer 30B |
| Mistral Small 4 / Mistral Medium 3.5 | 接口总数约 119.4B / 127.7B，超过 70B |
| MiniCPM-V 4.7（面壁） | Ollama 版（`openbmb/minicpm-v4.7`）只标了 vision、没标 tools，排不上导演 / 执行 / 看图看片 |
| Inkling 2 Mini（Thinking Machines） | 2026-11-20 刚发布；官方建议 32GB 以上显存，官方页面把 Ollama 列在 Apple 芯片一栏，NVIDIA 显卡上的本地跑法还要再核实，暂不收 |

## 图片模型

| 条目 | 出处 | 核实记录 |
| --- | --- | --- |
| `api-openai-image` OpenAI 兼容 · 图像 | <https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-minimax-image` MiniMax H3-Image · 图像 | <https://platform.minimax.io/docs/api-reference/video-generation-v2-create> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `api-ark-image` 火山方舟 Seedream 5.5 · 图像 | <https://www.volcengine.com/docs/82379/1520757> | 2026-11-27 对照应用内置的接入预设（预设本身 2026-11-15 按官方文档核对）；预设里的模型名、能力与限制见“接入”后的模型列表。 |
| `z-image-turbo` Z-Image-Turbo 文生图 | <https://docs.comfy.org/tutorials/image/z-image/z-image-turbo><br><https://huggingface.co/Comfy-Org/Z-Image-Turbo> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 image_z_image_turbo / image_z_image_turbo_int8 登记的文件一致；显存说法取自官方教程；许可取自 Tongyi-MAI 官方模型页。 |
| `flux2-klein-4b` FLUX.2 Klein 4B 文生图（蒸馏版） | <https://docs.comfy.org/tutorials/flux/flux-2-klein><br><https://huggingface.co/Comfy-Org/Flux-2-Klein-4B> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 image_flux2_klein_text_to_image 登记的文件一致；显存与速度取自官方教程；许可取自 Hugging Face 模型页标签。 |
| `qwen-image-2.1` Qwen Image 2.1 文生图与改图 | <https://docs.comfy.org/tutorials/image/qwen/qwen-image-2-1><br><https://huggingface.co/Comfy-Org/Qwen-Image-2.1> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口，与官方模板 image_qwen_image_2_1_t2i 登记的文件一致；许可读的是官方 LICENSE 原文。 |
| `qwen-image-2.1-lightning` Qwen Image 2.1 Lightning 4 步 LoRA（社区优化 · 非官方） | <https://docs.comfy.org/tutorials/image/qwen/qwen-image-2-1><br><https://huggingface.co/lightx2v/Qwen-Image-2.1-Lightning> | 2026-11-27 文件名、字节数与 SHA-256 取自 Hugging Face 接口；用法与提醒取自 ComfyUI 官方 Qwen Image 2.1 教程（文档称其为 unofficial）；作者页面没有许可标签，照实写。作者仓库下载量约 13 万（Hugging Face 接口，2026-11-27）。封面用的是作者模型卡里的 4 步出图示例 `assets/t2i/03/lightning_4step.png`（2026-11-27 确认能打开）。 |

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

## 封面（2026-11-27）

规则：只有真正展示这个模型 / 产品效果的官方图才用（官方模板的出图预览、模型卡里的效果图）；文档站自动生成的标题卡、站点通用图、logo 图不用。

- **官方效果图（15 条）**：原有 14 条（ComfyUI 官方模板 `templates/<模板>-1.webp` 的出图预览），加上 `qwen-image-2.1-lightning`（作者 lightx2v 模型卡里的 4 步出图示例）。
- **查过、没用的官方页面图**：各条目官方页面声明的展示图（`og:image`）是文档站标题卡（Mintlify 自动生成）、站点通用图（三个 Ollama 模型拿到的是同一张 Ollama 通用图）或 logo；ACE-Step 1.5 模型卡与模板缩略图是 logo 卡；MiniMax H3 加速 LoRA 作者页只有在线界面截图。这些都不是效果图，没用。
- **AI 示意封面（55 条）**：其余条目（含新加的本地对话模型）用应用自己的出图任务生成（图像模型 GPT Image 2.6 Flare，16:9，正式档），统一转成 1280×720 JPEG（质量约 82，单张最大 184KB），放在 `covers/<条目 id>.jpg`，清单里标“AI 生成的示意封面”。
  - 风格：电影感的写实场景 / 静物，画面说明按“摄影指导给出的一段说明”写；同一分类同一种光和色调——对话模型是深青夜色里的暖钨丝灯，图片模型是北窗日光的画室，视频模型是蓝调时刻的片场，音频模型是紫红丝绒的录音间，Skill 是午后斜光的工作台，Skill 风险卡是暗色石板上一盏琥珀色警示光。
  - 画面里不放任何文字、字母、数字、logo、商标或品牌标识，不画真人。出完逐张看过（含局部放大），`skill-risk-hands` 第一次出的木手模手指长短不对，重出了一次；其余没有文字、怪异肢体或跑题。
