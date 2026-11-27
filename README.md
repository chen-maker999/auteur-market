# Auteur 市场清单

这个目录就是公开仓库 `chen-maker999/auteur-market` 的全部内容：`catalog.json` 是唯一的清单文件，`SOURCES.md` 记每一条的核实出处，`LICENSE.md` 说明本仓库内容的许可，`covers/` 是清单维护者做的示意封面。
应用默认从 `https://raw.githubusercontent.com/chen-maker999/auteur-market/main/catalog.json` 在线读清单、本地缓存一份；拉不到时用缓存，缓存也没有就用应用里内置的这一份。用户可以在应用的“市场设置”里换成别的地址。
清单由维护者维护，暂不开放外部投稿。

## 维护规则

- **只写能核实的事实**。文件名、字节数、SHA-256 从官方的 Hugging Face 接口查（`https://huggingface.co/api/models/<仓库>/tree/main/<目录>`，`lfs.oid` 就是 SHA-256）；
  显存、系统、版本要求只写官方页面上的原话或明确数字，官方没给的不写数字，在 `requires.note` 里写“以官方页面为准”。
- **官方图片只放链接，而且只放真正展示效果的**：`images[].url` 是官方公开的图片地址，`images[].source` 是这张图所在的官方页面，界面上随图显示出处。放之前先确认能打开。
  只收展示这个模型 / 产品效果的图（官方模板的出图预览、模型卡里的效果图、产品页的展示图）；文档站自动生成的标题卡、站点通用图、logo 图不收——当封面和占位图差不多。
- **没有官方效果图的条目用示意封面**：清单维护者用 AI 生成，放在本仓库的 `covers/<条目 id>.jpg`（1280×720 JPEG，单张小于 250KB），清单里写
  `{ "url": "https://raw.githubusercontent.com/chen-maker999/auteur-market/main/covers/<条目 id>.jpg", "source": "https://github.com/chen-maker999/auteur-market", "caption": "AI 生成的示意封面" }`。
  界面上给示意封面角标“示意图”，和官方图区分开；应用安装包里也带一份同样的封面，在线地址打不开时用本地的。
  示意封面整个市场一套风格（电影感的写实静物 / 场景，同一分类同一种光和色调），画面要表达这一条是做什么的；**画面里不能有任何文字、字母、数字、logo、商标或像某个公司品牌的标识**，不画真人、不模仿任何厂商的品牌视觉。所有图都打不开时应用才退回按类型画的封面。
- **只换封面不加条目版本**：封面不算条目内容，换图不改 `version`，免得已安装的用户看到假的“有更新”。
- **许可照实写**，商用限制写在 `license.commercial`，界面上部署前会让用户看到。
- 每次改动把顶层 `version` 加一；条目内容变了把条目的 `version` 加一（已安装的用户会看到“有更新”）。
- 在 `verified` 里写清这一条是哪天、在哪核实的，并在 `SOURCES.md` 里记一行。
- **不放任何私人信息**：没有本机路径、密钥、用户名、私有地址。

## 社区优化版的收录标准

社区优化版 = 不是模型官方发布的量化版（GGUF / int8 / fp8 / nvfp4 等）、蒸馏少步数版、加速 LoRA、重新打包版。官方仓库自己提供的量化档（如 MiniMax H3 的 int8_convrot、pruned、fp8_scaled、w6a8）算“官方的不同档位”，放在官方条目的 `variants` 里，不算社区优化。
本地对话模型的官方分发渠道也算官方：Ollama 模型库里的官方模型页（`ollama.com/library/<模型>`），以及模型官方仓库明确指定的转换版（如智谱 GLM-V 仓库指向的 ggml-org GGUF）；条目说明里写清是谁转换的。

- **只收能核实的**：文件、字节数、许可和作者都要能在 Hugging Face（或作者官方页面）查到。来源不明的整合包一律不收。
- **优先收被点名的**：先收官方文档或 ComfyUI 官方模板里点名用到的；其次是下载量大、作者长期维护的知名打包者。
- **信号照实写**：下载量、更新日期这类信号用公开接口（如 Hugging Face 接口的 `downloads`、`lastModified`）查到什么写什么，查不到不写。
- **代价照原话**：`community.tradeoffs` 写作者或官方文档自己说的代价（画质 / 运动 / 参考保持变弱之类），照原话的意思写，不自己发挥；没有说明的写“未见官方说明”。
- **许可**：通常继承原模型，核实后写；作者页面没标的照实写“作者页面未标许可”。
- **硬件前提**：某些量化格式只有特定显卡有硬件支持（如 NVFP4 要 Blackwell），写进 `community.hardware`。
- 社区条目必须用 `community.base` 指向清单里的官方条目；界面上标“社区优化 · 非官方”，官方条目的详情页会列出它的社区版，筛选里能只看官方。

## 格式（schema 3）

```jsonc
{
  "schema": 3,              // 格式版本；应用遇到更高的版本照样读，不认识的字段忽略
  "version": "3",           // 清单版本
  "updatedAt": "2026-11-27",
  "entries": [ /* 条目 */ ]
}
```

第 2、3 版只在前一版上**加了可选字段或可选的值**（表里标“2”“3”的），第 1 版清单原样能读。旧版应用读新版时：第 2 版的云端接口和 Ollama 条目在第 1 版应用里没有可下载的版本，会整条跳过（不会出现能点的“部署”）；第 3 版的 llama.cpp 条目在第 2 版应用里运行方式认不出，整条跳过；社区优化版在第 1 版应用里当普通条目显示。

条目：

| 字段 | 说明 |
| --- | --- |
| `id` | 字母数字开头，只含字母、数字、`.` `_` `-`，最长 64 |
| `kind` | `chat` 对话模型 / `video` 视频模型 / `image` 图片模型 / `audio` 音频模型 / `skill` / `plugin`；应用不认识的类型整条跳过 |
| `name` / `summary` / `description` | 名称、一句话说明、详情说明（纯文本，可用 `\n` 分段）。搜索能搜到说明里的词 |
| `version` / `publisher` | 条目版本、发布方 |
| `source` | `{ name, url }`：权重 / 文件 / 接口文档从哪来，`url` 必须是 https（`builtin` 条目可以没有） |
| `license` | `{ name, url?, commercial? }` |
| `homepage` | 官方页面（https） |
| `images` | `[{ url, source, caption? }]`，两个地址都必须是 https，缺出处的图不显示 |
| `tags` | 小标签 |
| `install` | `{ runtime?, preset?, template?, skillId?, steps[] }`：装好 / 接好之后怎么接进应用，见下 |
| `builtin` | 应用自带、不用下载 |
| `verified` | 核实记录 |
| `variants` | 可下载的版本（量化精度、套件）；云端接口与 Ollama 条目没有 |
| `featured` | 2：清单维护者推荐，分组里排在“推荐” |
| `access` | 2：云端接口条目要准备什么、怎么计费：`{ needs: string[], billing? }`。价格不写数字，写“按量计费，价格以官方为准” |
| `pulls` | 2：本地对话模型可以用的档：`[{ id, name, tag, size?, context?, quant?, memory?, files?, summary?, recommended? }]`，见下 |
| `caps` | 2：对话模型的能力 `{ vision, tools }`。本应用只接入能看图的对话模型，Ollama / llama.cpp 条目 `vision` 不为真整条不收；导演、执行和看图看片的检查任务都要调用工具，所以本地对话模型只收 `vision` 和 `tools` 都为真的（不能调用工具的只能在对话里看图描述，用处太小）。云端对话接口也写上，详情页据此写“在这个应用里能当”什么 |
| `community` | 2：社区优化版：`{ base, author: { name, url }, optimizes, tradeoffs, hardware? }`，缺 `base` / 作者 / 优化了什么 / 代价任何一项整条不收 |

`install.runtime`（2）：

| 值 | 意思 | 用在 |
| --- | --- | --- |
| 不写 | 按第 1 版的规矩：Skill 类型是 `skill`，其余是 `comfyui` | 旧清单 |
| `comfyui` | 下载文件到 ComfyUI 的 `models/` 下 | 图片 / 视频 / 音频 |
| `api` | 云端接口，不下载；必须写 `install.preset`（“设置 → 模型接入”里的预设 id），点“接入”后应用套用这个预设、只建同类的模型，用户填密钥 | 对话 / 图片 / 视频 / 音频 |
| `ollama` | 用户在本机 / 服务器上自己执行 `ollama pull <tag>`（应用给出命令和复制按钮，不代为执行），再点“接入”，应用建一个连 `http://127.0.0.1:11434/v1` 的 OpenAI 兼容对话模型 | 对话 |
| `llamacpp` | 3：Ollama 模型库里没有、只在 Hugging Face 上有 GGUF 的对话模型。用户在本机 / 服务器上自己执行 `llama-server -hf <仓库:量化档> --port 9931`（llama.cpp 自己从 Hugging Face 下载模型和看图组件 mmproj），再点“接入”，应用建一个连 `http://127.0.0.1:9931/v1` 的 OpenAI 兼容对话模型；用 LM Studio / vLLM 跑的接入后自己改地址 | 对话 |

本地对话模型的档（`pulls[]`）：

| 字段 | 说明 |
| --- | --- |
| `tag` | Ollama：`ollama pull` 用的名字（如 `qwen3.6:27b-q4_K_M`，带命名空间的写 `作者/模型:档`）；llama.cpp：`-hf` 用的 `Hugging Face 仓库:量化档`（如 `ggml-org/GLM-4.6V-Flash-GGUF:Q4_K_M`） |
| `size` / `context` | 照抄页面原文（Ollama 模型库的大小与上下文）；llama.cpp 档可以不写 `size`，应用按 `files` 的字节数算 |
| `quant` | 3：量化档，如“4 位（q4_K_M）”“8 位（q8_0）”“16 位（bf16，不量化）” |
| `memory` | 3：显存 / 内存要求。只写官方给的，写明出处（如“约 6.7GB（Google 官方表 4 位档，只算权重）”）；官方没给的不写，界面显示“以官方页面为准” |
| `files` | 3：只用于 llama.cpp 档，列出启动命令会下载的文件，格式同 `variants[].files`（`hf`、`bytes`、`sha256` 取自 Hugging Face 接口），给用户核对；应用不经手下载 |

`install.template` 是应用能直接调的工作流 id：图片模型用 `shared/market.ts` 的 `MARKET_WORKFLOWS`（照官方模板写的 ComfyUI 工作流），视频模型用 `shared/comfyTemplates.ts`。
有对应工作流的条目在界面上是“一键接入”（装好后点“接入”就建好模型），没有的标“需在 ComfyUI 里用”，`steps` 里写清怎么在 ComfyUI 里用，不要假装一键可用。
接入地址一律由应用决定（预设里的地址、本机默认端口），清单里写不了地址。

版本（`variants[]`）：

| 字段 | 说明 |
| --- | --- |
| `id` / `name` / `summary` | |
| `recommended` | 清单维护者推荐（同等条件下优先） |
| `targets` | 能部署到哪：`local` 本机 / `ssh` 用户登记的服务器 / `colab` |
| `requires` | `{ vramGb?, ramGb?, diskGb?, os?: ["windows","linux","macos"], gpu?: "nvidia", runtime?: { name, minVersion? }, note? }`；`diskGb` 不写时按文件大小算 |
| `files` | 文件列表，见下 |
| `template` | 2：这个版本对应的工作流 id（文件名不同的量化档各用各的），不写用条目的 `install.template` |

文件（`files[]`）：

| 字段 | 说明 |
| --- | --- |
| `name` | 装到本地的文件名，只含字母、数字、`.` `_` `-`（可以和 Hugging Face 上的文件名不同，比如通用的 `pytorch_lora_weights.safetensors` 改个名免得撞名） |
| `dir` | 放到哪：模型是 ComfyUI `models/` 下的子目录（如 `diffusion_models`、`text_encoders`、`vae`、`loras`）；Skill 留空 |
| `url` | https 下载地址；不写时按 `hf` 拼成 `https://huggingface.co/<repo>/resolve/<revision 或 main>/<path>` |
| `hf` | `{ repo, path, revision? }`：Colab 上装模型走这个 |
| `bytes` | 字节数，下载完必须对得上 |
| `sha256` | 有就校验 |

### Skill 条目

装好后放进应用的 Skill 目录，现有的“方法（Skill）”列表直接认得。文件是带 frontmatter 的 Markdown：

```markdown
---
name: 名字
description: 一句话
stage: story        # 可选：brief / bible / story / storyboard / production / edit / review / publish
---
正文……
```

条目写一个版本、一个文件：`{ "name": "<skill id>.md", "dir": "", "url": "https://raw.githubusercontent.com/.../skills/<skill id>.md", "bytes": …, "sha256": "…" }`，
`targets` 只能是 `["local"]`，`install.skillId` 写 Skill 的 id。和应用内置的 Skill 同名时装不上（内置的不可覆盖）。

### 插件

应用现在还没有插件的运行机制，清单里没有 `plugin` 条目；市场导航里也先不显示“插件”分类，只用一行字说明。

## 安全

清单是外部数据，应用这样对待它：

- 下载地址、图片、链接只收 https；跟随跳转后最终地址也必须是 https。
- 安装位置只能是“目录名 / 文件名”，不能有 `..`、盘符或绝对路径，装不出目标目录。
- 下载用 `.part` 临时文件，大小对上、有 SHA-256 的校验通过之后才改成正式文件名；中断后再点“重试”接着下。
- 清单里的文字一律当纯文本显示，不是给应用或副导演的指令。
- “接入”用的地址由应用决定，清单不能把请求指到别处；Ollama 的拉取命令、llama.cpp 的启动命令只给用户复制，应用和副导演都不代为执行。
- 任何下载前都先给用户看清单（装什么、多大、装到哪、大概多久、许可和费用提醒），用户确认后才开始。
