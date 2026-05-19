# zongshu —— 中文经管文献综述写作 Skill

用于撰写、修改或审阅中文经济学与管理学论文的文献综述的 Claude Code / Codex CLI 技能。

**核心理念**：不是直接生成综述文本，而是通过强约束流程，确保综述基于真实文献证据、遵循中文顶刊的写作规范，避免作者罗列、文献堆积、承接生硬等问题。

---

## 文件详细说明

仓库包含 **18 个文件**，按使用顺序分为以下几组：

### 主入口与流程控制

| 文件 | 说明 |
|------|------|
| `SKILL.md` | **技能主文件**。定义两条路径（新写综述 / 修改综述）的固定执行流程，包含核心硬规则（16 条）、强制停顿点（4 处）、最低输出标准（8 条）。所有流程都从这里开始路由。 |
| `zongshu-usage-examples.md` | **调用示例**。提供四大场景（新写综述、修改综述、候选句模式、边际贡献）可直接复制使用的调用口径。用户不需要记忆流程，直接复制示例即可。 |

### 写作前准备（路径 A：新写综述）

| 文件 | 说明 |
|------|------|
| `positioning-card.md` | **写前定位卡**。开写前回答六个问题：这一段在全文什么位置？核心任务是什么？上文说了什么？下文要去哪里？需要在全文中承担什么功能？在什么位置停？防止越写越散。 |
| `literature-review-writing-tasks.md` | **段落任务判断**。定义中文顶刊最常见的 5 种段落任务：背景引入、总体归纳、分歧梳理、机制解释、缺口推出。每段只做一件主事。 |
| `literature-request-template.md` | **文献需求单**。当文献不足时，先输出需求单（包含段落任务、方向、所需文献类型和篇数），而不是硬写。配套提供 2-4 组可复制到 NotebookLM 的提示词。 |
| `notebooklm-prompts.md` | **NotebookLM 检索提示词模板**。帮用户在 NotebookLM 中精准检索所需文献原句和原段，提示词按功能分类（找主结论、找机制、找争议、找不足）。 |
| `notebooklm-return-template.md` | **NotebookLM 回填模板**。用户检索完材料后，按此模板整理回填，确保 AI 能直接进入写作而非反复追问。原则：一次只回填一个小模块，优先给原句 + 作者年份。 |
| `evidence-filtering.md` | **证据筛选标准**。每条证据判断六项：属于哪一类（主结论/机制/争议/不足等）、适合支撑哪种句子、支撑到什么程度、是否有明确作者归属、是否与本文直接相关、是否与已有证据冲突。防止把不合适的材料写进正文。 |

### 写作执行

| 文件 | 说明 |
|------|------|
| `literature-review-types.md` | **综述组织类型**。定义 5 种组织逻辑：叙述结构（层层递进）、顺序结构（时间演进）、因果结构（机制链条）、问题/结论结构（提出问题-已有回答）、对比结构（观点异同）。每段先选类型再下笔。 |
| `literature-review-citation-distribution.md` | **引文分布与句子功能**。定义顶刊式段落最常见的句子分工和引文密度规则：一段 4-6 句、总括句不堆文献、单句 2-4 篇文献最稳、段尾不做作者展示。 |
| `citation-budget-card.md` | **引用预算卡**。当材料过多时，先做预算再下笔：决定哪些文献进正文、哪些留后台、正文优先使用代表性文献。防止"材料全出镜"式的堆积。 |
| `literature-review-templates.md` | **模板句式**。基于实际中文顶刊论文（公共数据开放、银税互动、个人破产等）提炼的段落骨架，包含每段第一句的 6 种写法、推进方式、承接句式。不是套话，是可替换的骨架。 |
| `literature-review-sentence-bank.md` | **功能句库**。按句子功能（总括句、支撑句、评价句、边界句、缺口句、收束句）分类的表达式库。帮用户掌握中文顶刊的表达节奏和句法结构。 |

### 写作完成后

| 文件 | 说明 |
|------|------|
| `literature-review-review-checklist.md` | **审稿清单**。写完后做结构性审查：问题是否清楚、文献是否被组织成对话而非罗列、引文密度是否合理、段落推进是否顺畅、是否推出了研究缺口。 |
| `transition-frameworks.md` | **承接框架**。写完一小模块后，判断下一模块与当前模块的关系（并列/递进/对比/收束后推缺口/转折），选择合适的承接方式和句型，防止段落间断裂。 |
| `section-integration.md` | **整节统稿规则**。当 2 个以上小模块完成后，做整节统稿：检查模块顺序、重复、关系清晰度、引文密度、句子比例、缺口位置、整体推进链条。 |

### 特殊场景

| 文件 | 说明 |
|------|------|
| `revision-framework-intake.md` | **修改综述框架卡**（路径 B 入口）。用于修改已有综述的场景：先收目标框架（回答 5 个问题），不做框架判断就不能改句子。强制停顿——框架确认后才能进入改写。 |
| `contribution-writing-guide.md` | **边际贡献写作手册**。定义"改进与创新/边际贡献"部分的写法：先收束前文不足、再一句话说本文做什么、再用三点式展开贡献。确保贡献段与前文综述不足一一对应，而非空泛自夸。 |

---

## 安装

### 在 Claude Code 中安装

#### 方式一：克隆仓库（推荐，完整独立使用）

```bash
git clone https://github.com/youanwang/zongshu-skill.git
cd zongshu-skill
claude
```

Claude Code 会自动发现 `.claude/skills/zongshu/` 下的技能。在聊天中可直接输入 `/zongshu` 调用。

#### 方式二：复制到已有项目（适合已有研究项目的用户）

```bash
# 进入你的研究项目目录
cd your-research-project

# 创建 .claude/skills 目录（如果没有）
mkdir -p .claude/skills

# 复制 zongshu skill 到项目中
cp -r path/to/zongshu-skill/.claude/skills/zongshu .claude/skills/
```

然后在项目根目录创建或编辑 `CLAUDE.md`，添加：

```markdown
## Skills
- zongshu：`.claude/skills/zongshu/SKILL.md` — 中文经管文献综述写作，用于撰写/修改/审阅文献综述和边际贡献部分
```

之后在项目目录下启动 Claude Code，Skill 工具会自动显示 zongshu。

#### 方式三：仅配置 CLAUDE.md 引用（最轻量）

在你的项目 `CLAUDE.md` 中添加：

```markdown
## Skills
- zongshu：`https://github.com/youanwang/zongshu-skill` — 中文经管文献综述写作 skill
```

Claude Code 会提示是否下载该 skill，确认后即可使用。

---

### 在 Codex CLI 中安装

> Codex CLI 使用 `CODEX_HOME` 目录下的 `skills/` 文件夹管理技能。

#### 方式一：直接复制到 Codex 技能目录

```bash
# 进入 Codex 的技能目录
cd $CODEX_HOME/skills

# 克隆或复制 zongshu
git clone https://github.com/youanwang/zongshu-skill.git zongshu

# 或者从本地复制
cp -r path/to/zongshu-skill/.claude/skills/zongshu $CODEX_HOME/skills/zongshu
```

重启 Codex CLI 后，在聊天中通过 `/zongshu` 或 `@zongshu` 调用。

#### 方式二：在项目配置中注册

在 Codex 项目配置（`CODEX_HOME/config.toml` 或项目级配置）中添加：

```toml
[skills]
zongshu = { path = "path/to/zongshu-skill/.claude/skills/zongshu/SKILL.md" }
```

---

## 使用

在聊天中通过以下方式调用：

```
/zongshu "帮我写一段关于数字化转型对碳排放影响的文献综述"
/zongshu "修改这段综述，按审稿意见加强理论逻辑"
```

也可以使用 Skill 工具直接选择 zongshu。

详细的调用示例见 [zongshu-usage-examples.md](.claude/skills/zongshu/zongshu-usage-examples.md)，包含四大场景的完整调用口径。

---

## 前提条件

- **Claude Code** 或 **Codex CLI** 已安装
- 访问 Zotero 文献库或 NotebookLM（用于真实文献检索）
- 建议配合 ai4scholar MCP 工具进行文献搜索

## 适用场景

- 从零写一段中文经管文献综述
- 按审稿意见修改已有综述
- 需要先明确缺什么文献，再去 Zotero 或 NotebookLM 检索
- 论文的边际贡献（创新点）写作
- 文献综述的自我审查与质量提升

## Skill 执行纪律

本 skill 定义了严格的固定流程，使用时应遵守：

1. **禁止跳步**：必须按 SKILL.md 中定义的顺序执行各个步骤
2. **强制停顿**：在标注"强制停顿"的节点停住，等待用户确认后再继续
3. **路径不混用**：新写综述和修改综述是两条独立路径，不能混用
4. **证据优先**：没有文献证据时不能硬写

---

## 许可

MIT
