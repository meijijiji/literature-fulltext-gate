# literature-fulltext-gate

**学术文献全文门禁 Agent Skill** · 适用于 **Antigravity / Claude Code / OpenAI Codex / Cursor**

> **Enforce full-text verification before citing, quoting, or comparing specific academic literature.**  
> 优先读取工作区 `paper-reference/` 本地文献库；缺文且遇付费墙时自动暂停并给出下载链接，待读入全文后再核对与写作，杜绝仅凭摘要或公开片段猜测产生幻觉。

---

## 为什么需要这个 Skill？ / Why This Skill?

AI 在学术写作、文献综述和论文改写中，往往只能依靠搜索引擎能抓到的**公开文献片段**（标题、摘要、目录或检索工具的二次概括），并结合领域统计先验去“脑补”正文细节。这种机制极易导致以下幻觉：

- 把 A 论文的常见符号（例如 $\hat{x}_i(t)$）张冠李戴到实际使用另一套符号（例如 $x_i(r_{k_i}^i h)$）的 B 论文上；
- 编造付费墙后论文的公式编号、定理条件、假设前提或具体段落表述；
- 将检索工具的泛化概括误当作原文逐字摘录。

**在引用或对照具体文献之前，先扫描本地 `paper-reference/` 目录；若未收录则暂停对话、给出可下载网址、由用户下载全文后再核验使用**，可以在很大程度上避免上述 AI 写作幻觉。

---

## 本地文献库约定 / Local `paper-reference/` Folder

推荐在您的论文项目根目录下新建一个 `paper-reference/` 文件夹，将可能用到的参考文献全文（`.pdf` / `.txt` / `.md`）直接放进去，例如：

```text
your-paper-project/
├── paper-reference/
│   ├── paper1.pdf
│   ├── paper2.pdf
│   └── paper3.pdf
└── ...
```

- Agent 在核对或引用具体文献前，会**优先扫描并读取 `paper-reference/`**（按作者、年份、关键词不区分大小写匹配，并核对首页确认身份），命中后直接逐字核验，无需重复上传或暂停；
- 若遇到 `paper-reference/` 中未收录的付费墙文献，Agent 会暂停并给出 DOI/下载链接；您下载后直接保存到 `paper-reference/` 即可在后续所有对话中自动复用。

---

## 核心工作流 / How It Works

1. **优先扫描 `paper-reference/` 与当前对话附件**：先检查工作区 `paper-reference/` 目录（及当前对话上传的 PDF / 截图），命中全文则直接读取核验。
2. **判断开放获取与付费墙**：若本地无全文，仅联网检索公开元数据（题名、作者、期刊、年份、DOI、官方页面或 arXiv 链接）。
3. **遇付费墙强制暂停（Stop & Gate）**：一旦目标文献位于 IEEE Xplore、ScienceDirect、Springer、Wiley、CNKI 等付费墙之后，或检索仅返回摘要/片段，**立即暂停**，输出文献信息、可点击的 DOI / 下载网址与本次待核对目标，等待用户下载放入 `paper-reference/` 或直接上传。
4. **收到全文后逐字核验**：读入全文后，严格对照原文继续分析与写作，并标明出处（文件名、章节、页码、公式号）。

> **例外边界**：仅列候选文献清单、核对书目元数据，或用户明确要求“只基于公开摘要做粗筛”时无需强制暂停，但仍须显式声明“仅基于公开摘要/元数据，未核对正文”。

---

## 触发暂停时的输出示例 / Example Pause Output

> **已暂停文献核对（触发全文门禁）**  
> 已检查本地 `paper-reference/` 目录，暂未收录目标文献；该文献位于付费墙后，当前仅能获取公开摘要与元数据。为避免仅凭公开片段猜测导致符号或细节幻觉，请先下载全文后再继续：
> - **文献**：Author et al. (Year), *Paper Title*, *Journal*, Vol(Issue): pp.
> - **下载链接**：`https://doi.org/10.xxxx/xxxxxx`
> - **本次待核对内容**：第 2 节系统建模符号与式 (6)–(8) 的具体写法。
>
> 请您下载后放入工作区的 `paper-reference/` 目录并告诉我一声（或直接上传 PDF / 关键页截图），收到全文后我立即逐字核对并继续。

---

## 安装方法 / Installation

### 方式一：跨平台一键安装（推荐）
```bash
npx skills add meijijiji/literature-fulltext-gate
```

### 方式二：手动安装到指定 Agent

将本仓库中的 `skills/literature-fulltext-gate/` 目录复制到对应平台的 Skills 目录即可：

| Agent 平台 | 全局安装路径（所有项目生效） | 单项目安装路径 |
| :--- | :--- | :--- |
| **Google Antigravity** | `~/.gemini/config/skills/literature-fulltext-gate/` | `<project>/.agents/skills/literature-fulltext-gate/` |
| **Claude Code** | `~/.claude/skills/literature-fulltext-gate/` | `<project>/.claude/skills/literature-fulltext-gate/` |
| **OpenAI Codex** | `~/.codex/skills/literature-fulltext-gate/` | `<project>/.agents/skills/literature-fulltext-gate/` |

*(安装完成后，新开一轮对话即可自动生效。)*

---

## 仓库结构 / Repository Structure

```text
literature-fulltext-gate/
├── README.md
├── LICENSE
└── skills/
    └── literature-fulltext-gate/
        └── SKILL.md
```

---

## License

MIT License
