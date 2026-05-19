# 能源环境经济实证研究

## 技术栈
- Stata 18 MP
- LaTeX（latexmk + xelatex）
- Zotero 文献管理

## 数据路径
- 数据文件：`数据/`
- 结果输出：`结果/`
- 论文：`论文/`

## Stata 规范
- do 文件命名：`NN_verb_object.do`
- 变量命名：`lowercase_underscore`
- 所有 do 文件开头：`clear all` + `set more off`
- 输出表格优先用 `esttab` / `outreg2` 导出为 LaTeX

## 可用 Skills

本仓库自带以下 Claude Code skill：

### zongshu —— 中文经管文献综述写作
位置：`.claude/skills/zongshu/`
调用方式：在聊天中输入 `/zongshu` 或 `@zongshu`（Claude Code 会自动发现）

用于撰写、修改或审阅中文经济学与管理学论文的文献综述。
流程：明确文献需求 → 搜索真实文献 → 基于证据写作 → 按顶刊规范组织。

用法示例：
- `/zongshu "帮我写一段关于数字化转型对碳排放影响的文献综述"`
- `/zongshu "修改这段综述，按审稿意见加强理论逻辑"`

## 输出规范
- 回归结果统一用 `esttab` 导出 LaTeX 表格
- 图表输出到 `结果/`
- 论文 LaTeX 编译用 `latexmk -xelatex`
