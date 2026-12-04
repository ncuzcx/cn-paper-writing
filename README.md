# cn-paper-writing

中文学术论文写作 Agent Skill。面向经济学、管理学等社科专业的课程论文、学术评述报告、
文献综述与毕业论文初稿，提供从提纲到自查的全流程规范。

## 特性

- **计量结果规范表述**：强制边际效应句式（“当 X 每变动一个单位时，Y 平均变动 β 个单位”），
  区分“不显著”与“无影响”，工具变量结果须交代一阶段 F 与排他性论证。
- **公式与符号**：LaTeX 完整呈现，模型字母首次出现附中文含义注释。
- **GB/T 7714 引用**：顺序编码制，期刊/专著/报纸/政策文件著录格式。
- **学术语体自查清单**：七类删除项＋五类保留项，防止把严谨的校准措辞误改成过度断言。
- **课程论文结构模板**：封面—摘要—关键词—中图分类号—正文—参考文献—英文摘要。

## 安装

纯 Markdown，零运行时依赖。将本仓库克隆到所用 Agent 的 skills 目录即可：

```bash
# 豆包（Windows，目录名与 SKILL.md 的 name 一致）
git clone https://github.com/ncuzcx/cn-paper-writing.git "C:\Users\<你>\Doubao\skills\cn-paper-writing"

# Claude Code
git clone https://github.com/ncuzcx/cn-paper-writing.git ~/.claude/skills/cn-paper-writing
```

安装后新开一轮对话，说“帮我写课程论文提纲”“解释这个回归结果”“按 GB/T 7714 整理参考文献”即可触发。

## 配套技能（第三方，MIT）

| 技能 | 仓库 | 用途 |
|---|---|---|
| paper-writing | [vishalsachdev/claude-code-skills](https://github.com/vishalsachdev/claude-code-skills)（`skills/paper-writing`） | 英文论文全流程＋质量自检脚本 |
| academic-humanizer | [AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer) | 学术论文去 AI 味，锁死数字与引用 |
| humanizer | [blader/humanizer](https://github.com/blader/humanizer) | 通用文体去 AI 味 |

本技能与 academic-humanizer 分工：前者管**写出来**（结构、表述、引用、格式），
后者管**改干净**（去套话、拆长句、校准动词强度）。

## 许可

MIT
