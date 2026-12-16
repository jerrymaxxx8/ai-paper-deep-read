<div align="center">

# ai-paper-deep-read

**An agent skill that explains AI and CS papers the way a colleague would: intuition first, grounded in the paper, and honest about what is claimed, checked or guessed.**

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-D97757)](#install)
[![Codex skill](https://img.shields.io/badge/Codex-skill-1f2328)](#install)
[![Antigravity skill](https://img.shields.io/badge/Antigravity-skill-4285F4)](#install)
[![Output: Simplified Chinese](https://img.shields.io/badge/output-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-0969da)](#at-a-glance)
[![License: MIT](https://img.shields.io/badge/license-MIT-2da44e)](LICENSE)

**English** · [简体中文](README_zh.md)

[At a glance](#at-a-glance) · [Levels](#four-depth-levels) · [Seven parts](#seven-part-explanation) · [Evidence](#evidence-rules) · [Install](#install) · [Usage](#usage)

</div>

---

`ai-paper-deep-read` is a skill for coding agents such as Claude Code, Codex and Antigravity. Give it a paper, a link or a PDF, and it reads the original and explains it in a fixed seven-part structure, at one of four depths. It is written for a PhD student in AI who already knows the classics and reads new work to build research judgment and find their own ideas.

The skill itself ([`SKILL.md`](ai-paper-deep-read/SKILL.md)) and its explanations are in Simplified Chinese, keeping English technical terms.

## At a glance

| | |
| :-- | :-- |
| **Input** | A paper title, link or PDF, plus an optional level (A–D, default B) |
| **Output** | One complete explanation in seven numbered parts, in Simplified Chinese |
| **Depth** | A: close reading · B: reading · C: skim · D: quick overview |
| **Evidence** | Reads the PDF, appendix and official code; anchors key numbers to sections, equations, figures or code; labels every claim by source |
| **Notes** | Writes an Obsidian review note only when asked, to a path you confirm |
| **Off by default** | Quizzes, code, reproductions, and public reviews or rebuttals |

<p align="center"><img src="docs/assets/how-it-reads.svg" alt="The skill reads the source (PDF, appendix, official code), explains it in seven parts at a depth set by level A to D, answers follow-up questions locally, and writes an Obsidian note only when asked" width="100%"></p>

## Four depth levels

The level sets both how much of the paper is read and how deep each of the seven parts goes. Without a level, the skill uses **B**.

| Level | Explanation | Review note | Covers |
| :-- | --: | --: | :-- |
| **A · Close reading** | 3,500–7,000 characters | ~1,500 | Prior work, the authors' likely path to the idea, key modules and derivations, training and inference, main experiments and decisive ablations, fragile assumptions, counterexamples and testable directions |
| **B · Reading** | 1,800–3,500 | ~1,000 | The problem and path to the idea, core intuition and mechanism, key equations, main evidence and core ablations, the most useful critiques and ideas |
| **C · Skim** | 900–1,600 | ~500 | Task, essential background, one core mechanism, the main difference, one key result with its conditions, the main limit |
| **D · Quick overview** | ~500 | ~200 | Task, motivation, method in brief, a representative result, one important limitation |

Lengths are counted in Chinese characters, excluding the abstract translation and the note's metadata. Lower levels compress each part rather than dropping it, and do not pad to reach a length.

## Seven-part explanation

The first explanation is delivered in one piece, under the paper's title and these seven numbered headings:

| Part | What it does |
| :-- | :-- |
| **0 · One sentence** | The problem, the core idea, and the reported result or value, in one plain sentence |
| **1 · Abstract** | A faithful, complete translation that keeps the authors' qualifiers |
| **2 · Background and related work** | Only the background this method needs, and where the paper sits among earlier approaches: what it inherits, changes or avoids |
| **3 · Motivation** | Where earlier methods break and why. At A and B, a reconstruction of how the authors could have reached the idea, labeled as such |
| **4 · Method** | First-principles intuition, then input → processing → output with a small concrete example, figures or tensor shapes, training and inference, and core derivations at A and B |
| **5 · Experiments** | Each experiment as question → design (what is fixed, what changes) → answer, with conditions, counterexamples, and which gains come from the method versus data, scale or compute |
| **6 · Limits and research ideas** | The most fragile assumption and how to break it, later work, where to improve, ideas written as hypothesis → change → expected mechanism → deciding experiment, and transferable lessons |

It ends with a core idea in at most 20 Chinese characters and a short review sequence. Follow-up questions are answered on their own, without repeating the whole explanation.

## Evidence rules

- **Four kinds of information**, always kept apart:
  1. what the paper states;
  2. what was checked in the literature or code;
  3. what is reasonably inferred from evidence;
  4. hypotheses still to be tested.

  Unrun experiments are marked as reported by the paper. Reading code is not running it. "Not reported" is not "cannot be done".
- **Primary sources first.** The skill identifies the exact version, reads the original PDF, project page and authors' code, and looks at the rendered page when extracted text or formulas are ambiguous.
- **Anchors.** Key mechanisms and numbers point to a section, equation, figure, table or code location.
- **Like with like.** It checks task, metric direction, baselines, data and compute budgets, and single-model versus ensemble or multi-sample results. It separates percentage points from relative change, and FLOPs reductions from measured speed-ups.
- **Recent work.** For papers that have been out for a while, or to judge novelty at level A, it looks up follow-ups and rebuttals and keeps them separate from the paper's own citations.

## Obsidian review notes

An explanation, a discussion and a note are different things. The skill writes a note only when you ask for one, following [`references/obsidian-notes.md`](ai-paper-deep-read/references/obsidian-notes.md):

- It saves to the path you give, or to a folder agreed earlier in the session; otherwise it asks first. It reads an existing note before updating it and never overwrites without your consent.
- A note is much shorter than the explanation, keeps the seven parts with "1 · Abstract" reduced to its key points, and folds in what your follow-up questions clarified rather than pasting the Q&A.
- Open questions are marked `待确认` (to confirm) and research hypotheses `待验证` (to test).
- After writing, it rereads the file to check length, LaTeX, links, and that nothing else changed.

## Install

The skill is the `ai-paper-deep-read/` folder inside the repository, which holds only `SKILL.md` and `references/`. Clone the repository once; each client then reads that same folder:

| Client | How it finds the skill |
| :-- | :-- |
| Claude Code | A symbolic link in `~/.claude/skills/` |
| Codex | A symbolic link in `~/.agents/skills/` |
| Antigravity (app and `agy` CLI) | An entry in `~/.gemini/config/skills.json` |

> [!IMPORTANT]
> Antigravity skips skill folders that are symbolic links, so it needs the `skills.json` entry below instead.

```sh
git clone https://github.com/jerrymaxxx8/ai-paper-deep-read.git ~/GitHub-Projects/ai-paper-deep-read
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s ~/GitHub-Projects/ai-paper-deep-read/ai-paper-deep-read ~/.agents/skills/ai-paper-deep-read   # Codex
ln -s ~/GitHub-Projects/ai-paper-deep-read/ai-paper-deep-read ~/.claude/skills/ai-paper-deep-read   # Claude Code
```

For Antigravity, create `~/.gemini/config/skills.json` with this content, or add the entry to its `entries` list if the file already exists:

```json
{
  "entries": [
    { "path": "~/GitHub-Projects/ai-paper-deep-read", "include_only": ["ai-paper-deep-read"] }
  ]
}
```

An edit in the clone now takes effect in every client at once, and `git pull` updates all of them. An Antigravity session that is already open needs `/skills reload`. If you clone somewhere else, change the paths to match.

To fit it to yourself, edit the reader profile in section 1 of `ai-paper-deep-read/SKILL.md`.

## Usage

Ask in Chinese or English and name a level if you want one:

```text
B 档讲解这篇论文：https://arxiv.org/abs/xxxx.xxxxx
A 档精读 ~/papers/some-paper.pdf
D 档快速了解一下 Mamba
把刚才的讲解和讨论整理成 Obsidian 笔记，存到 ~/notes/论文/
```

## Layout

```
ai-paper-deep-read/                    the skill itself, and all an agent loads
├── SKILL.md                           levels, seven parts, evidence rules, self-check
└── references/obsidian-notes.md       note-writing rules, loaded only when a note is requested
docs/assets/                           diagrams for this README
```

## License

[MIT](LICENSE)
