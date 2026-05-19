# zongshu —— 中文经管文献综述写作 Skill

用于撰写、修改或审阅中文经济学与管理学论文的文献综述的 Claude Code 技能。

**核心理念**：不是直接生成综述文本，而是通过强约束流程，确保综述基于真实文献证据、遵循中文顶刊的写作规范。

## 内容

仓库包含以下文件：

| 文件 | 说明 |
|------|------|
| `SKILL.md` | 技能主文件，定义使用场景和核心流程 |
| `literature-review-types.md` | 文献综述的组织类型 |
| `literature-review-templates.md` | 综述模板句式 |
| `literature-review-sentence-bank.md` | 功能句库 |
| `literature-review-writing-tasks.md` | 写作步骤任务 |
| `literature-review-review-checklist.md` | 自我审查清单 |
| `literature-review-citation-distribution.md` | 引文分布规范 |
| `citation-budget-card.md` | 引文预算规划 |
| `evidence-filtering.md` | 证据筛选方法 |
| `literature-request-template.md` | 文献需求单模板 |
| `notebooklm-prompts.md` | NotebookLM 提示词 |
| `notebooklm-return-template.md` | NotebookLM 返回格式模板 |
| `positioning-card.md` | 定位卡片 |
| `section-integration.md` | 段落整合方法 |
| `transition-frameworks.md` | 过渡框架 |
| `contribution-writing-guide.md` | 边际贡献写作指南 |
| `revision-framework-intake.md` | 审稿意见处理框架 |
| `zongshu-usage-examples.md` | 调用示例 |

## 安装

### 方式一：克隆整个仓库（推荐）

```bash
git clone https://github.com/youanwang/zongshu-skill.git
cd zongshu-skill
code .        # 在 VS Code 中打开
# 或直接在此目录启动 Claude Code
```

Claude Code 会自动发现 `.claude/skills/zongshu/` 下的技能。

### 方式二：仅复制技能到已有项目

```bash
# 在你的项目目录下
mkdir -p .claude/skills
cp -r path/to/zongshu-skill/.claude/skills/zongshu .claude/skills/
```

### 方式三：直接引用远程 skill（需 Claude Code 支持）

在项目的 `CLAUDE.md` 中添加：

```
## Skills
- zongshu：`.claude/skills/zongshu/SKILL.md`
```

## 使用

在 Claude Code 中，通过 `Skill` 工具调用，或在聊天中输入：

```
/zongshu "帮我写一段关于数字化转型对碳排放影响的文献综述"
/zongshu "修改这段综述，按审稿意见加强理论逻辑"
```

## 前提条件

- [Claude Code](https://code.claude.com/) 已安装
- 访问 Zotero 文献库或 NotebookLM（用于真实文献检索）
- 建议配合 [ai4scholar](https://github.com/ai4scholar) MCP 工具进行文献搜索

## 适用场景

- 从零写一段中文经管文献综述
- 按审稿意见修改已有综述
- 需要先明确缺什么文献，再去 Zotero 或 NotebookLM 检索
- 论文的边际贡献（创新点）写作

## 许可

MIT
