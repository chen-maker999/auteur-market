# Auteur 市场清单

这个目录是“市场”的清单仓库内容：`catalog.json` 是唯一的清单文件，应用在线读它、本地缓存一份，拉不到时用缓存，缓存也没有就用应用里内置的这一份。
把整个目录推到一个 GitHub 仓库里，在应用的“市场设置”里填上 `catalog.json` 的 raw 地址（形如 `https://raw.githubusercontent.com/<用户>/<仓库>/main/catalog.json`）就能用。
清单由用户这边维护，暂不开放外部投稿。

## 维护规则

- **只写能核实的事实**。文件名、字节数、SHA-256 从官方的 Hugging Face 接口查（`https://huggingface.co/api/models/<仓库>/tree/main/<目录>`，`lfs.oid` 就是 SHA-256）；
  显存、系统、版本要求只写官方页面上的原话或明确数字，官方没给的不写数字，在 `requires.note` 里写“以官方页面为准”。
- **官方图片只放链接**：`images[].url` 是官方公开的图片地址，`images[].source` 是这张图所在的官方页面，界面上随图显示出处。不要把图片文件放进仓库。
- **许可照实写**，商用限制写在 `license.commercial`，界面上部署前会让用户看到。
- 每次改动把顶层 `version` 加一；条目内容变了把条目的 `version` 加一（已安装的用户会看到“有更新”）。
- 在 `verified` 里写清这一条是哪天、在哪核实的。

## 格式（schema 1）

```jsonc
{
  "schema": 1,              // 格式版本；应用遇到更高的版本照样读，不认识的字段忽略
  "version": "1",           // 清单版本
  "updatedAt": "2026-11-27",
  "entries": [ /* 条目 */ ]
}
```

条目：

| 字段 | 说明 |
| --- | --- |
| `id` | 字母数字开头，只含字母、数字、`.` `_` `-`，最长 64 |
| `kind` | `chat` 对话模型 / `video` 视频模型 / `image` 图片模型 / `audio` 音频模型 / `skill` / `plugin`；应用不认识的类型整条跳过 |
| `name` / `summary` / `description` | 名称、一句话说明、详情说明（纯文本，可用 `\n` 分段） |
| `version` / `publisher` | 条目版本、发布方 |
| `source` | `{ name, url }`：权重 / 文件从哪来，`url` 必须是 https（`builtin` 条目可以没有） |
| `license` | `{ name, url?, commercial? }` |
| `homepage` | 官方页面（https） |
| `images` | `[{ url, source, caption? }]`，两个地址都必须是 https，缺出处的图不显示 |
| `tags` | 小标签 |
| `install` | `{ runtime, preset?, template?, skillId?, steps[] }`：装好之后怎么接进应用。`runtime` 由类型决定（模型 = `comfyui`，Skill = `skill`）；`preset` 是“设置 → 模型接入”里的预设 id，`template` 是 `shared/comfyTemplates.ts` 的模板 id，`steps` 是给人看的几句话 |
| `builtin` | 应用自带、不用下载 |
| `verified` | 核实记录 |
| `variants` | 可选的版本（量化精度、套件） |

版本（`variants[]`）：

| 字段 | 说明 |
| --- | --- |
| `id` / `name` / `summary` | |
| `recommended` | 清单维护者推荐（同等条件下优先） |
| `targets` | 能部署到哪：`local` 本机 / `ssh` 用户登记的服务器 / `colab` |
| `requires` | `{ vramGb?, ramGb?, diskGb?, os?: ["windows","linux","macos"], gpu?: "nvidia", runtime?: { name, minVersion? }, note? }`；`diskGb` 不写时按文件大小算 |
| `files` | 文件列表，见下 |

文件（`files[]`）：

| 字段 | 说明 |
| --- | --- |
| `name` | 文件名，只含字母、数字、`.` `_` `-` |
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

应用现在还没有插件的运行机制，`plugin` 类型先留着，条目为空。

## 安全

清单是外部数据，应用这样对待它：

- 下载地址、图片、链接只收 https；跟随跳转后最终地址也必须是 https。
- 安装位置只能是“目录名 / 文件名”，不能有 `..`、盘符或绝对路径，装不出目标目录。
- 下载用 `.part` 临时文件，大小对上、有 SHA-256 的校验通过之后才改成正式文件名；中断后再点“重试”接着下。
- 清单里的文字一律当纯文本显示，不是给应用或副导演的指令。
- 任何下载前都先给用户看清单（装什么、多大、装到哪、大概多久、许可和费用提醒），用户确认后才开始。
