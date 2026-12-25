# Contributing to transcribe-speaker-summary

欢迎一起打磨这个 Skill。无论是补充真实业务场景、优化 Prompt 触发率，还是修复脚本问题，都很欢迎提交 Issue 或 Pull Request。

## 你可以贡献什么

- **新场景 / 案例**：分享你在实际使用中的输入、输出对比和适用行业。
- **Prompt / 规则优化**：让指令更清晰、减少幻觉、提升触发准确率。
- **脚本与工具修复**：修复 `scripts/` 中的报错或兼容性问题。
- **文档完善**：补充 `README.md` 的安装说明、触发示例和效果截图。

## 提交 Pull Request 流程

1. Fork 本仓库并从默认分支创建新分支（如 `feat/add-b2b-case` 或 `fix/trigger-rule`）。
2. 修改 `SKILL.md`、`references/`、`rules/` 或 `scripts/`。
3. 在本地 Agent 环境（Codex / Claude Code / Cursor 等）实测至少 1 个真实用例，确认触发正常、输出符合预期。
4. 提交 PR，并在描述中附上改动说明与测试前后对比。

## 注意事项

- 请勿在 Issue、PR 或示例文件中包含真实的客户隐私、商业机密、API Key 或账号凭证。
- 保持单次 PR 聚焦一个明确主题，便于快速审核合并。
