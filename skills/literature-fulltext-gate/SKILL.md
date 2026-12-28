---
name: literature-fulltext-gate
description: >-
  Enforce full-text verification before using, quoting, or comparing specific academic literature.
  Always check the workspace `paper-reference/` folder (and uploaded attachments) for local full-text
  PDFs/texts first; if a target paper is not found locally and sits behind a paywall, pause and
  provide DOI/download URLs so the user can download it into `paper-reference/` instead of guessing
  from abstracts or search snippets. Activate whenever citing specific papers, checking notation,
  formulas, theorems, paragraphs, methodology, or experimental details, or writing related work.
  触发词：引用文献、查文献、核对公式、核对符号、文献对比、写相关工作、对照某篇论文、读取 paper-reference。
---

# 文献全文门禁规范（Literature Full-Text Gate）

## 背景与动机

AI 在学术写作与文献综述中，往往只能依靠已公开的文献片段（如标题、摘要、目录或搜索引擎二次概括），并据此结合统计先验进行猜测和补全，这极易导致符号张冠李戴、公式与段落编造等“幻觉”问题。在引用或对照具体文献前，优先读取本地 `paper-reference/` 文献库，缺文时暂停并由用户提供完整全文，可以在很大程度上避免此类幻觉。

当对话涉及**使用、引用、对照或核查具体学术文献的正文内容**（包括但不限于：数学符号、公式编号、定理条件、假设前提、算法步骤、实验参数、具体段落表述或写法借鉴）时，必须严格执行以下流程。

## 核心铁律

1. **优先读取本地 `paper-reference/` 目录**：在联网检索或要求用户下载之前，必须先扫描并核对当前工作区下的 `paper-reference/` 文件夹（以及当前对话中已上传的 PDF/截图）。
2. **禁止无全文硬用**：严禁仅凭搜索引擎返回的摘要、付费墙前的片段、检索工具的二次概括或模型参数记忆，去推断、补全或声称某篇具体文献使用了某种数学符号、公式写法、定理结论或段落表述。
3. **遇付费墙即暂停**：一旦本地未收录该文献，且目标文献位于付费墙后（如 IEEE Xplore、ScienceDirect/Elsevier、Springer、Wiley、Taylor & Francis、CNKI 知网等），**必须停下当前文献分析/改写流程**，给出下载网址让用户下载并放入 `paper-reference/`（或直接上传）后，再继续使用该文献。

---

## 执行步骤

### 第 1 步：优先扫描并读取 `paper-reference/` 与当前对话全文
在分析或引用某篇具体文献前，按以下顺序检查本地全文：
1. **检查当前工作区的 `paper-reference/` 文件夹**（支持 `.pdf`、`.txt`、`.md` 等格式，递归扫描子目录）：
   - 按作者姓氏、年份、题名关键词或简称不区分大小写匹配文件（例如 `lin.pdf`、`cho.pdf`、`Guan.pdf`）；
   - 若文件名较简略（如仅含作者姓氏），先读取首页标题与作者信息，确认与目标文献一致后再读取对应章节；
   - 若直接命中目标全文，直接读取并逐字核对，标注所依据的文件路径、章节、页码或公式号后即可继续，**无需暂停**。
2. **检查当前对话附件与其他本地文献目录**：若 `paper-reference/` 中未找到（或该目录不存在），再检查当前对话中用户已上传的 PDF / 关键页截图，以及工作区内其他显式文献目录（如 `references/`、`papers/`）。

### 第 2 步：定位文献网址与判断可获取性
若本地（含 `paper-reference/`）均未找到全文，仅允许通过联网检索确认以下**公开元数据**：
- 准确题名、作者、期刊/会议、年份、卷期页码；
- DOI 链接（`https://doi.org/...`）、出版商官方页面网址、或可公开访问的预印本/机构仓储链接（如 arXiv、高校开源库）。

随后判断全文可获取状态：
- **情况 A（可完整读取开放获取全文）**：如 arXiv 或 Open Access 期刊确实能读取到完整正文，且核对目标在正文中可见，则需先向用户说明所读版本（如“arXiv 预印本，可能与期刊终版排版/公式号略有差异”），再基于实际读到的正文继续。
- **情况 B（存在付费墙或仅能获取摘要/片段）**：**立即触发门禁，执行第 3 步并暂停对话**，不得跳过。

### 第 3 步：暂停对话并请求用户下载全文（标准输出模板）
触发门禁后，停止基于该文献的进一步推导、对比或改写，直接向用户输出以下信息并等待回复：

1. **暂停原因**：明确说明已检查本地 `paper-reference/` 未找到该全文，且目标文献受限于付费墙（或仅能检索到公开摘要/元数据），未读到完整正文前不推断其符号、公式或段落写法。
2. **待下载文献清单与网址**（每篇均须给出可点击链接）：
   - 文献题名、作者、期刊与年份；
   - **下载/访问网址**：优先提供 DOI 直链（`https://doi.org/...`）及出版商页面链接（若有官方预印本或知网检索提示也一并给出）；
   - **本次需核对的具体目标**（例如：“需核对第 2 节系统建模与事件触发保持值记号”）。
3. **继续条件**：请用户下载全文后保存到工作区的 `paper-reference/` 文件夹（推荐，便于后续对话自动复用），或直接上传 PDF / 关键页截图到对话中，收到原文后再继续后续分析与写作。

#### 标准暂停回复示例
> **已暂停文献核对（触发全文门禁）**  
> 已检查本地 `paper-reference/` 目录，暂未收录目标文献；该文献位于付费墙后，当前仅能获取公开摘要与元数据。为避免仅凭公开片段猜测导致符号或细节幻觉，请先下载全文后再继续：
> - **文献**：Author et al. (Year), *Paper Title*, *Journal*, Vol(Issue): pp.
> - **下载链接**：`https://doi.org/10.xxxx/xxxxxx`
> - **本次待核对内容**：第 2 节系统建模符号与式 (6)–(8) 的具体写法。
>
> 请您下载后放入工作区的 `paper-reference/` 目录并告诉我一声（或直接上传 PDF / 关键页截图），收到全文后我立即逐字核对并继续。

### 第 4 步：收到全文后的核验与使用
用户将 PDF 放入 `paper-reference/` 或上传至对话后：
- 直接读取并核对目标章节、公式、符号与原句；
- 引用或对比时，明确给出在原文中的**具体位置**（文件名、章节、页码、公式号或图/表号）；
- 若实际原文与先前猜测或常见领域写法不同，以原文为准并明确指出差异。

---

## 允许不停下的例外边界

仅在以下情况无需强制暂停，但**必须显式声明“以下仅基于公开摘要/元数据，未核对正文”**：
- 用户明确只要求“列出相关文献清单/检索线索供挑选”，尚不涉及正文符号、公式或具体写法；
- 用户明确要求“仅核对参考文献书目格式（作者、题名、期刊、年份、DOI）”；
- 用户明确指示“先按公开摘要做粗筛，不必下载全文”。
