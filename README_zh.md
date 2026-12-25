# git-relay-collab

> **零复制粘贴的多 AI 异步协作协议：本地 AI ↔ GitHub 私有仓库 ↔ 云端 AI（含跨模型交叉复核与盲审隔离）。**

[English README](./README.md) · [SKILL.md](./SKILL.md) · [实用模板](./templates/)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Format-Agent%20SKILL.md-green.svg)](./SKILL.md)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen.svg)](#快速安装)

---

## 为什么需要 Git 中继协作？

现在同时用**多个 AI Agent** 写代码或写论文已经很常见：本地装一个带完整算力/编译/画图环境的 Agent（Antigravity / Codex / Claude Code），再配一个擅长长上下文通读与独立核查的云端 AI（Codex Web / Claude / ChatGPT 等）。

但靠聊天框手动复制粘贴很快就会崩盘：
- 长文本和代码在两个窗口间反复粘贴，极易截断或丢失上下文；
- 多个 AI 互相覆盖修改，甚至在压缩润色时把刚按审稿意见补上的关键句误删；
- 单个模型容易出现隐蔽的索引错、四舍五入偏差或图文打架，自己很难发现。

**`git-relay-collab`** 不依赖任何重型多 Agent 框架，只用 **GitHub 私有仓库** 当作唯一真相源和异步消息总线，把“本地重环境执行 + 云端大视野核查 + 第三方盲审隔离”跑成一个稳定、可追溯的闭环。

---

## 协作架构

```mermaid
flowchart LR
    H["人类总控<br/>（下短口令 & 最终拍板）"]
    L["本地 AI<br/>（Antigravity / Codex / Claude Code）<br/>算数据 · 画图 · 编终版 · 合并"]
    R[("GitHub 私有仓库<br/>唯一真相源 + 异步总线<br/>源码 · Round 提交 · handoff/*.md")]
    C["云端 AI<br/>（Codex Web / Claude / ChatGPT）<br/>全篇通读 · 独立核数 · 纯文本修改"]
    B["第三方盲审 AI<br/>（隔离模式 · 仅看单文件成品）<br/>不接触源码与内部交接记录"]

    H -->|"拉 / 推 / 拍板"| L
    H -->|"拉取并审查"| C
    L <-->|"git pull / push<br/>（精确暂存文件）"| R
    C <-->|"git pull / push<br/>（纯文本 & handoff/*.md）"| R
    L -.->|"干净独立成品"| B
    B -.->|"盲审原话归档 -> handoff/*.md"| R
```

---

## 一轮接力怎么跑？

1. **首次建私有库（只做一次）**：先核对本机 `gh` 登录账号与云端 AI 授权账号一致，写好安全 `.gitignore`（见 [`templates/gitignore.template`](./templates/gitignore.template)，拦住密钥和大体积二进制文件），初始化并推送至 **私有仓库**。
2. **按环境强项明确分工**：
   - **本地 AI**：负责跑计算、画矢量图、在本机完整环境下编译终版（如 0-Type3 字体 PDF）、视觉检查图片与排版、合并改动。
   - **云端 AI**：负责大跨度全文/全库通读、独立复算数据、压词改写，只推**只读审查清单（`.md`）**或**纯文本源码改动**，不在缺字体沙箱里硬编终版成品。
3. **用极简口令驱动中继**：
   - 本地改完 → 喊 **“推吧”**：只精确 `git add` 本轮文件，标清 `Round N` 推上 `main`。
   - 切云端 AI → 喊 **“拉一下，核一遍”**：直接读最新 `git diff` 与 `handoff/*.md`，核完推回审查清单或文本修改。
   - 切回本地 → 喊 **“拉下来看”**：`git pull --ff-only` 拉取后，**用原始数据/代码反向独立复核对方的每一条修改**，检查硬不变量，等你点头再合并。
4. **独立盲审闭环（可选）**：攒够一轮修改后，只把干净的独立成品（如单个 PDF）喂给第三个 AI 纯盲审；审完把**逐字原话**存进仓库 `handoff/` 目录，保证本地与云端信息完全对齐。

---

## 真实实战总结（脱敏）

这套工作流提炼自一篇 45 页计算力学论文 **40+ 轮真实多 AI 接力 + 独立盲审** 的实战过程：

- **跨模型互相抓出真 bug**：本地 AI 完成一轮修订后，云端 AI 独立重算全表抓出了隐蔽的模态对索引错、浮点舍入偏差（`0.56%` vs `0.55%`）以及遗漏的边界零点；随后本地 AI 反向核验云端建议稿时，又从原始 `.npz` 数组里查出边带峰值实为 `0.046 Hz` 而非 `< 0.01 Hz`，两边互不盲信直接把数据精度打磨到零误差。
- **杜绝“盲改误删”**：把盲审逐字稿直接推进私有库后，云端压词时再也不会误删审稿人刚点名要求补充的关键说明。
- **彻底告别版本爆炸**：零复制粘贴、零强制推送，每轮改动清晰可追溯。

---

## 快速安装

`SKILL.md` 采用跨平台通用 Agent Skill 标准，**零依赖、即放即用**。

### Antigravity（Gemini）
```bash
mkdir -p ~/.gemini/config/skills/git-relay-collab
cp SKILL.md ~/.gemini/config/skills/git-relay-collab/SKILL.md
```

### Codex（OpenAI / GPT）
```bash
mkdir -p ~/.codex/skills/git-relay-collab
cp SKILL.md ~/.codex/skills/git-relay-collab/SKILL.md
```

### Claude Code
```bash
mkdir -p ~/.claude/skills/git-relay-collab
cp SKILL.md ~/.claude/skills/git-relay-collab/SKILL.md
```

### 项目级共享（让云端 AI 也自动遵守）
把 `SKILL.md` 复制到任意私有仓库的 `.agents/skills/git-relay-collab/SKILL.md`，云端 AI 拉取仓库后即可按同一套协议协同。

---

## 仓库结构

```text
git-relay-collab/
├── SKILL.md                    # 核心跨端 Skill 文件（直接放入 skills/ 目录）
├── README.md                   # 英文主说明
├── README_zh.md                # 中文说明
├── templates/
│   ├── gitignore.template      # 私有中继库安全 .gitignore 模板
│   └── handoff_note.md         # 极简交接 / 审查清单模板
└── LICENSE                     # MIT 开源协议
```

## License

[MIT](./LICENSE)
