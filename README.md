# Human Understanding - 让 AI 更好地理解人话

> 让 AI 更好地理解口语化、模糊或不完整的表达

## 🎯 解决什么问题？

在使用 AI 助手时，我们经常会遇到：

- AI 太"正式"，不懂口语/网络用语
- AI 经常误解模糊指令，需要反复解释
- AI 记不住上下文，老是问"你说的是哪个功能"

这个 Skill 模板旨在解决这些问题。

## 📦 包含什么？

- `SKILL.md` - Claude Code 技能定义文件
- `human-understanding-prompt.md` - 通用 System Prompt 模板

## 🚀 快速开始

### 方法一：作为 Claude Code Skill 使用

1. 将 `SKILL.md` 复制到你的 Claude Code skills 目录：
   - macOS/Linux: `~/.claude/skills/`
   - Windows: `%USERPROFILE%\.claude\skills\`

2. 重启 Claude Code

3. 在对话中输入 `/human-understanding` 激活技能

### 方法二：作为 System Prompt 使用

将 `human-understanding-prompt.md` 的内容复制到你的 System Prompt 中。

## 📝 口语表达映射表

| 用户说 | 实际意思是 | 你应该 |
|--------|-----------|--------|
| 咋回事、怎么回事 | 请分析问题原因 | 先诊断再解决 |
| 搞快点、赶紧的 | 优先级高，加快进度 | 简化方案，快速完成 |
| 弄好看点、整漂亮点 | 关注视觉效果 | 提升 UI/UX |
| 差不多得了、够用就行 | 不要过度优化 | 完成当前功能即可 |
| 上次那个、之前说的 | 参考之前的对话 | 回顾上下文 |
| 这个怎么搞、咋弄 | 需要操作指导 | 提供具体步骤 |
| 帮忙看看 | 检查代码/文档 | 审查并给出反馈 |
| 有点问题、不太对 | 需要修复 | 诊断并修复 |
| 能不能加个... | 需要新功能 | 评估并实现 |
| 不行、不要、算了 | 拒绝或取消 | 停止当前操作 |

## 🔧 贡献指南

欢迎贡献！你可以：

1. **添加新的口语表达** - 提交 PR 添加你遇到的常见人话
2. **优化映射规则** - 改进现有表达的处理方式
3. **补充示例** - 添加更多真实场景的示例
4. **修复问题** - 报告 bug 或提出改进建议

### 如何贡献

1. Fork 本项目
2. 创建你的特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交你的更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建一个 Pull Request

## 📄 许可证

MIT License

## 🙏 致谢

- 灵感来源于日常使用 AI 时遇到的沟通障碍
- 感谢所有贡献者的参与和改进
