<div align="center">

# ai-paper-deep-read

**一个让 AI 助手像同行一样讲论文的 skill：直觉先行，紧扣原文，分清哪些是论文声称、哪些经过核查、哪些只是推测。**

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-D97757)](#安装)
[![Codex skill](https://img.shields.io/badge/Codex-skill-1f2328)](#安装)
[![Antigravity skill](https://img.shields.io/badge/Antigravity-skill-4285F4)](#安装)
[![输出：简体中文](https://img.shields.io/badge/output-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-0969da)](#一览)
[![许可证：MIT](https://img.shields.io/badge/license-MIT-2da44e)](LICENSE)

[English](README.md) · **简体中文**

[一览](#一览) · [档位](#四个档位) · [七部分](#七部分讲解) · [证据](#证据标准) · [安装](#安装) · [使用](#使用)

</div>

---

`ai-paper-deep-read` 是给 Claude Code、Codex、Antigravity 等编程助手用的 skill。给它一篇论文的标题、链接或 PDF，它会核读原文，按固定的七部分结构、以四种深度之一讲解。它面向的读者是 AI 方向的博士生：已经学过一轮经典论文，现在兼读经典与前沿，目标是建立研究判断、提炼自己的 idea。

skill 本身（[`SKILL.md`](ai-paper-deep-read/SKILL.md)）和讲解内容都使用简体中文，保留必要的英文术语。

## 一览

| | |
| :-- | :-- |
| **输入** | 论文标题、链接或 PDF，可附带档位（A–D，默认 B） |
| **输出** | 一次完整的讲解，按七个编号部分组织，简体中文 |
| **深度** | A 精读 · B 阅读 · C 略读 · D 快速了解 |
| **证据** | 核读 PDF、附录和官方代码；关键数字标注章节、公式、图表或代码位置；每条信息注明来源类型 |
| **笔记** | 只有在你明确要求时，才写 Obsidian 复习笔记，并且写到你确认的路径 |
| **默认不做** | 掌握度测试、写代码、复现实验，以及检索公开审稿意见和 rebuttal |

<p align="center"><img src="docs/assets/how-it-reads_zh.svg" alt="流程：核读原文（PDF、附录、官方代码），按 A–D 档位深浅做七部分讲解，局部回答追问，只在明确要求时写 Obsidian 笔记" width="100%"></p>

## 四个档位

档位同时决定读原文读到多深、七部分里每一节讲多深。不指定时默认 **B 档**。

| 档位 | 正式讲解 | 复习笔记 | 覆盖内容 |
| :-- | --: | --: | :-- |
| **A · 精读** | 3500–7000 字 | 约 1500 字 | 前作路线、思考路径推演、关键模块与核心推导、训练与推理、主实验与决定性消融，深入分析脆弱假设、反例与可验证的研究方向 |
| **B · 阅读** | 1800–3500 字 | 约 1000 字 | 讲透问题与思考路径、核心直觉与机制流程、关键公式、主要证据与核心消融，精选最值得讨论的不足、反例与研究启发 |
| **C · 略读** | 900–1600 字 | 约 500 字 | 任务、关键前置与相关路线、一个核心机制、主要区别、一项有条件的关键结果，以及最重要的边界 |
| **D · 快速了解** | 约 500 字 | 约 200 字 | 任务、核心动机、方法主线、代表性结果或价值，以及一个重要限制 |

字数指中文正文，讲解不含摘要翻译，笔记不含基本信息。低档位压缩每一节，但保留七部分主线；不凑字数，也不为压字数删掉必要的解释。

## 七部分讲解

首次讲解一次性完整交付，使用论文标题和下面七个编号标题：

| 部分 | 内容 |
| :-- | :-- |
| **零、全文一句话** | 用一句通俗准确的话交代：具体问题 → 核心做法 → 论文报告的结果或价值 |
| **一、摘要翻译** | 忠实完整的中文翻译，保留作者的限定语和语气 |
| **二、背景、前置知识与相关工作** | 只补理解这篇方法真正需要的前置知识，再定位本文：前作解决了什么，本文继承、修改或绕开了什么 |
| **三、Motivation** | 已有方法在什么条件下卡住、为什么没解决好。A/B 档还会推演作者可能怎样想到这个思路，并标明是推演 |
| **四、Method** | 先讲第一性原理直觉，再用最小例子讲清输入 → 关键处理 → 输出，配图、流程或张量形状；讲清训练与推理，A/B 档推导核心公式 |
| **五、Experiments** | 每个实验按“提出了什么问题 → 固定什么、改变什么 → 得到什么答案”组织，交代条件和反例，拆清收益来自方法还是数据、规模或算力 |
| **六、局限、提升空间与研究启发** | 最脆弱的假设和如何构造反例击穿它、后续进展、最值得改进的环节，按“假设 → 改动 → 预期机制 → 关键对照”写出 idea，以及可迁移的经验 |

结尾给出不超过 20 字的核心思想和简短的复习流程。之后的追问只针对当前困惑作答，不重讲整篇。

## 证据标准

- **严格区分四类信息：**
  1. 原文明确声称的；
  2. 经文献或代码核查的；
  3. 基于证据的合理推断；
  4. 待验证的假设与猜测。

  没运行过的实验标为“论文报告”；读过代码不等于运行验证；“没报告”不等于“做不到”。
- **一手来源优先：** 先核清题名、年份和版本，优先读原文 PDF、官方项目和作者代码；PDF 提取的文字或公式有歧义时，直接看原页面。
- **可回查的锚点：** 关键机制和数字标注章节、公式、图表或代码位置。
- **口径一致：** 核对任务、指标方向、基线、数据与训练/推理预算，以及单模型、集成或多次采样等条件；区分百分点与相对变化、FLOPs 减少与实测加速。
- **按需检索后续工作：** 对已发表一段时间的论文，或 A 档需要判断 idea 新颖性时，主动查后续扩展和反驳，并与本文引用分开说明。

## Obsidian 复习笔记

讲解、讨论和笔记是三种不同的产物。只有你明确要求时，skill 才会按 [`references/obsidian-notes.md`](ai-paper-deep-read/references/obsidian-notes.md) 写笔记：

- 保存到你给的路径，或本次会话中已约定的目录；否则先问清楚再写。更新前先读取原文件，没有你的同意不会覆盖。
- 笔记比讲解精简得多，沿用七部分结构，其中“一、摘要翻译”改为“一、摘要要义”；把追问中澄清的内容融入对应章节，而不是照搬问答。
- 未解决的问题标 `待确认`，研究假设标 `待验证`。
- 写完后回读文件，检查篇幅、LaTeX、链接，以及其他内容是否保持原样。

## 安装

skill 就是仓库里的 `ai-paper-deep-read/` 文件夹，里面只有 `SKILL.md` 和 `references/`。仓库只需克隆一次，各客户端读的都是这同一个文件夹：

| 客户端 | 怎么找到 skill |
| :-- | :-- |
| Claude Code | `~/.claude/skills/` 里的软链接（快捷方式） |
| Codex | `~/.agents/skills/` 里的软链接 |
| Antigravity（App 和 `agy` 命令行） | `~/.gemini/config/skills.json` 里的一条登记 |

> [!IMPORTANT]
> Antigravity 会跳过软链接形式的 skill 文件夹，所以要用下面的 `skills.json` 登记。

```sh
git clone https://github.com/jerrymaxxx8/ai-paper-deep-read.git ~/GitHub-Projects/ai-paper-deep-read
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s ~/GitHub-Projects/ai-paper-deep-read/ai-paper-deep-read ~/.agents/skills/ai-paper-deep-read   # Codex
ln -s ~/GitHub-Projects/ai-paper-deep-read/ai-paper-deep-read ~/.claude/skills/ai-paper-deep-read   # Claude Code
```

Antigravity：新建 `~/.gemini/config/skills.json`，内容如下；如果文件已经存在，把这一条加进它的 `entries` 列表：

```json
{
  "entries": [
    { "path": "~/GitHub-Projects/ai-paper-deep-read", "include_only": ["ai-paper-deep-read"] }
  ]
}
```

这样在仓库里改完，所有客户端立刻生效，`git pull` 一次就全部更新。已经打开的 Antigravity 会话需要输入 `/skills reload`。如果克隆到别的位置，把路径改成对应的。

想按自己的情况调整，修改 `ai-paper-deep-read/SKILL.md` 第 1 节的读者画像即可。

## 使用

用中文或英文提问，需要时指定档位：

```text
B 档讲解这篇论文：https://arxiv.org/abs/xxxx.xxxxx
A 档精读 ~/papers/some-paper.pdf
D 档快速了解一下 Mamba
把刚才的讲解和讨论整理成 Obsidian 笔记，存到 ~/notes/论文/
```

## 目录结构

```
ai-paper-deep-read/                    skill 本体，也是 AI 唯一会加载的部分
├── SKILL.md                           档位、七部分框架、证据标准、交付前自检
└── references/obsidian-notes.md       笔记规范，只在要求写笔记时加载
docs/assets/                           README 用的示意图
```

## 许可证

[MIT](LICENSE)
