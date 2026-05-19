<p align="center">
  <b>  zongshu</b><br>
  <i>中文经管文献综述写作 Skill</i><br>
  基于真实文献证据、遵循中文顶刊规范的强约束写作流程
</p>

<p align="center">
  <a href="#-文件说明"><img src="https://img.shields.io/badge/文件-18个-1a73e8?style=flat-square"/></a>
  <a href="#-在-claude-code-中安装"><img src="https://img.shields.io/badge/平台-Claude_Code_|_Codex_CLI-34a853?style=flat-square"/></a>
  <a href="https://github.com/youanwang/zongshu-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/许可-MIT-ea4335?style=flat-square"/></a>
  <a href=".claude/skills/zongshu/zongshu-usage-examples.md"><img src="https://img.shields.io/badge/示例-4种场景-fbbc04?style=flat-square"/></a>
</p>

---

##  核心理念

这个 skill **不是**直接生成综述文本的工具，而是一条**强约束流程**。它只做两件事：

1. **让文献综述更像中文经管顶刊**
2. **防止文献综述写成材料堆积、作者清单或无依据扩写**

>   表达可以学顶刊，内容不能替代文献依据。

---

##  适用场景

| 场景 | 说明 |
|------|------|
|   **从零写综述** | 需要起草一段新的中文经管文献综述 |
| ✏️ **修改已有综述** | 按审稿意见或导师反馈重组/改写现有综述 |
|   **文献缺口诊断** | 不确定当前缺什么文献，需要先开需求单再去检索 |
|   **边际贡献写作** | 写或修改"改进与创新""本文贡献"部分 |
|   **质量审查** | 写完后的自我审查，检查是否达到顶刊水准 |

---

##  文件说明

18 个文件按使用流程分为 5 组：

###   主入口与流程控制

| 文件 | 说明 |
|------|------|
| `SKILL.md` | **流程总控**。定义新写/修改两条路径、16 条硬规则、4 处强制停顿、8 条最低输出标准 |
| `zongshu-usage-examples.md` | **调用示例库**。四大场景的可复制调用口径，无需记忆流程 |

###  写作前准备（路径 A：新写综述）

> 按顺序执行：定位 → 定任务 → 开需求单 → 检索 → 回填 → 筛证据

| 步骤 | 文件 | 说明 |
|------|------|------|
| ① | `positioning-card.md` | **写前定位卡**——回答 6 个问题：这段在全文什么位置？核心任务？上文？下文？功能？停在哪？ |
| ② | `literature-review-writing-tasks.md` | **段落任务判断**——5 种顶刊常见段落任务（背景/归纳/分歧/机制/缺口），每段只做一件 |
| ③ | `literature-request-template.md` | **文献需求单**——文献不足时输出需求单（6 项必须包含），配 2-4 组 NotebookLM 提示词 |
| ④ | `notebooklm-prompts.md` | **检索提示词模板**——按功能分类：找主结论 / 找机制 / 找争议 / 找不足 |
| ⑤ | `notebooklm-return-template.md` | **回填格式模板**——一次只回填一个小模块，优先给原句 + 作者年份 |
| ⑥ | `evidence-filtering.md` | **证据筛选标准**——每条证据判断 6 项，防止不合适材料进正文 |

###  写作执行

| 步骤 | 文件 | 说明 |
|------|------|------|
| ⑦ | `literature-review-types.md` | **组织逻辑选择**——5 种结构：叙述递进 / 时间顺序 / 因果链条 / 问题-回答 / 观点对比 |
| ⑧ | `literature-review-citation-distribution.md` | **引文分布规则**——一段 4-6 句、总括句不堆文献、单句 2-4 篇最稳 |
| ⑨ | `citation-budget-card.md` | **引用预算卡**——材料过多时做预算，决定哪些进正文、哪些留后台 |
| ⑩ | `literature-review-templates.md` | **模板句式**——基于真实中文顶刊提炼的段落骨架，可替换不可套话 |
| ⑪ | `literature-review-sentence-bank.md` | **功能句库**——按句子功能分类的表达式库（总括/支撑/评价/边界/缺口/收束） |

###  写作完成后

| 步骤 | 文件 | 说明 |
|------|------|------|
| ⑫ | `literature-review-review-checklist.md` | **审稿清单**——检查问题组织、文献概括、引文密度、段落推进、缺口推出 |
| ⑬ | `transition-frameworks.md` | **承接框架**——模块间 5 种关系判断（并列/递进/对比/收束/转折） |
| ⑭ | `section-integration.md` | **整节统稿**——多模块合并后检查顺序、重复、关系、密度、推进链条 |

###  特殊场景

| 文件 | 说明 |
|------|------|
| `revision-framework-intake.md` | **修改综述框架卡**（路径 B 入口）。必须先确认框架才能改句子，强制停顿 |
| `contribution-writing-guide.md` | **边际贡献写作手册**。三步走：收束前文不足 → 一句话说本文做什么 → 三点式展开贡献 |

---

##  安装

###  在 Claude Code 中安装

<details>
<summary><b>📦 方式一：克隆仓库（推荐，完整独立使用）</b></summary>

```bash
git clone https://github.com/youanwang/zongshu-skill.git
cd zongshu-skill
claude
```

Claude Code 会自动发现 `.claude/skills/zongshu/` 下的 skill。在聊天中输入 `/zongshu` 即可调用。
</details>

<details>
<summary><b>📂 方式二：复制到已有项目</b></summary>

```bash
cd your-research-project
mkdir -p .claude/skills
cp -r path/to/zongshu-skill/.claude/skills/zongshu .claude/skills/
```

在项目 `CLAUDE.md` 中添加：
```markdown
## Skills
- zongshu：`.claude/skills/zongshu/SKILL.md` — 中文经管文献综述写作
```
</details>

<details>
<summary><b>🔗 方式三：远程引用</b></summary>

在项目 `CLAUDE.md` 中添加：
```markdown
## Skills
- zongshu：`https://github.com/youanwang/zongshu-skill`
```

Claude Code 会提示是否下载，确认后即可使用。
</details>

### ⚡ 在 Codex CLI 中安装

<details>
<summary><b>📂 复制到 Codex 技能目录</b></summary>

```bash
cd $CODEX_HOME/skills
git clone https://github.com/youanwang/zongshu-skill.git zongshu
```

重启 Codex CLI 后，通过 `/zongshu` 或 `@zongshu` 调用。
</details>

<details>
<summary><b>⚙️ 项目配置注册</b></summary>

在 `CODEX_HOME/config.toml` 中添加：
```toml
[skills]
zongshu = { path = "path/to/zongshu/.claude/skills/zongshu/SKILL.md" }
```
</details>

---

##  使用示例

```
/zongshu "帮我写一段关于数字化转型对碳排放影响的文献综述"
/zongshu "修改这段综述，审稿人说理论逻辑不够清晰"
/zongshu "先开一份文献需求单，我想知道这段还缺什么文献"
```

详细的调用口径见 [zongshu-usage-examples.md](.claude/skills/zongshu/zongshu-usage-examples.md)。

---

## ⚠️ Skill 执行纪律

| 规则 | 说明 |
|------|------|
|   **禁止跳步** | 必须按 SKILL.md 定义的顺序执行，不得跳过中间步骤 |
|   **强制停顿** | 标注"强制停顿"的节点必须停住，等待确认后再继续 |
|   **路径不混用** | 新写综述和修改综述是两条独立路径，不能混用 |
|   **证据优先** | 没有足够文献证据时不能硬写正文 |

---

##  前提条件

- [Claude Code](https://code.claude.com/) 或 [Codex CLI](https://github.com/openai/codex) 已安装
- 访问 Zotero 文献库或 [NotebookLM](https://notebooklm.google.com/)（用于真实文献检索）
- 建议配合 [ai4scholar](https://github.com/ai4scholar) MCP 工具进行文献搜索

---

<p align="center">
  <sub>Built for Chinese Economics & Management empirical research</sub><br>
  <sub>MIT License · © 2025</sub>
</p>
