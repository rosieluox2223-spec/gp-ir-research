# gp-ir-research
A skill for private equity investor relations, covering LP screening, fund terms, and institutional research with verifiable sources.

这是一套面向私募股权募资与投资者关系（GP IR）的中文研究流程。适用于潜在 LP 筛选、母基金与子基金条款核查、地方国资和产业资本研究，以及拜访前的机构与关键人核验。

## 研究方法

- 先建研究底稿，为关键事实记录时点、口径和原始来源。
- 优先查官方披露及原始文件，记录不同来源之间的冲突和待核实项。
- 按任务输出机构报告、条款对照表或研究摘要。需要查最新资料时，使用具备联网检索能力的工具或提供原始文件。Word 导出取决于客户端能力。

## 安装

在 GitHub 仓库页面选择 **Code → Download ZIP**，解压后找到内层的 `gp-ir-research/` 文件夹。复制或压缩这个内层文件夹，保留 `SKILL.md` 和 `references/` 的相对位置。

| 工具 | 安装方式 |
| --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | 将技能文件夹放进项目的 `.agents/skills/`。 |
| [Claude Code](https://code.claude.com/docs/en/skills) | 将技能文件夹放进项目的 `.claude/skills/`。 |
| [Claude 网页版](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | 将内层技能文件夹单独打成 ZIP，在 **Customize → Skills** 上传。 |
| [Cursor](https://cursor.com/help/customization/skills) | 将技能文件夹放进项目的 `.cursor/skills/`。 |
| [Gemini CLI](https://geminicli.com/docs/cli/using-agent-skills/) | 将技能文件夹放进项目的 `.gemini/skills/`。 |
| [腾讯 WorkBuddy](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) | 将内层技能文件夹单独打包，在 **技能 → 添加技能 → 上传技能** 导入本地技能包。 |
| [Kimi Work](https://www.kimi.com/features/skills) / [Kimi Code](https://www.kimi.com/code/docs/kimi-code-cli/customization/skills.html) | Kimi Work 可上传内层文件夹打成的 ZIP。Kimi Code 可将技能文件夹放进项目的 `.agents/skills/`。 |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/skill/skill-filesystem/README.zh.md) | 将技能文件夹放进项目的 `.agents/skills/` 或 `.dsh/skills/`。 |

在 **DeepSeek 网页版或 App** 等普通聊天工具里，可将下方两份 Markdown 的内容贴进对话，并明确要求按其中的流程研究。

## 使用示例

> 用 gp-ir-research 调研【机构名称】作为潜在 LP 的可行性。核对出资主体、近期 GP 遴选与实际出资记录，并用表格列出出资比例上限、返投要求和注册地要求。每项关键事实请附披露日期和原始链接，无法核实的条款注明待核实。

## 文件

- [SKILL.md](gp-ir-research/SKILL.md) · 主流程与交付核验
- [research-standards.md](gp-ir-research/references/research-standards.md) · 工商、财务、基金与关键人核验细则
