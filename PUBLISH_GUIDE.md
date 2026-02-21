# GitHub 发布指南

## 一、推送到你的 GitHub 仓库

### 方式1: 推送到你的个人仓库（推荐）

```bash
# 1. 在 GitHub 上创建新仓库 https://github.com/new
# 仓库名称建议：zh-cn-prompt-compressor
# 描述：Chinese prompt compressor skill for Claude Code - reduces token usage by 70%+ for Chinese prompts
# 可见性：Public（推荐，方便他人使用）

# 2. 添加远程仓库（替换 YOUR_USERNAME）
cd C:\Users\odiel\Projects\experiments\chinese-prompt-compressor
git remote add origin https://github.com/YOUR_USERNAME/zh-cn-prompt-compressor.git

# 3. (可选) 如果添加到现有组织仓库
git remote add origin https://github.com/YOUR_ORG/YOUR_REPO.git

# 4. 推送到 GitHub
git push -u origin master
```

### 方式2: 使用 GitHub CLI (gh)

```bash
# 如果已安装 GitHub CLI
cd C:\Users\odiel\Projects\experiments\chinese-prompt-compressor
gh repo create zh-cn-prompt-compressor --public --source=. --remote=origin --push
```

---

## 二、仓库内容

```
zh-cn-prompt-compressor/
└── SKILL.md    # 中文提示词压缩器配置
```

---

## 三、添加到 Claude Skills Marketplace

发布到 GitHub 后，可以通过以下方式让他人发现：

### 方式1: 提交到 Awesome Claude Skills

1. Fork: https://github.com/antropomorphic/awesome-claude-skills
2. 添加你的仓库链接到列表中
3. 提交 PR

### 方式2: 创建自己的 Skills 集合

在个人主页或博客上分享你的 Skill 集合。

---

## 四、仓库描述建议

```markdown
# zh-cn-prompt-compressor

Chinese prompt compressor skill for Claude Code - reduces token usage by 70%+ for Chinese prompts.

## Features

- 智能语义分析：识别核心指令、关键参数、约束条件
- 冗余移除：删除修饰性语言、重复说明
- 结构优化：保持逻辑关系，简化句式
- 参数保留：确保所有关键参数完整保留
- 高级策略：分层摘要、关键词强制保留

## Usage

Trigger keywords: "压缩提示词", "精简中文", "减少tokens", "摘要"
Condition: 文本长度 > 500字符

## Installation

Via Skills CLI:
```bash
npx skills add YOUR_USERNAME/zh-cn-prompt-compressor
```

Or clone manually:
```bash
git clone https://github.com/YOUR_USERNAME/zh-cn-prompt-compressor.git
cp -r zh-cn-prompt-compressor ~/.claude/skills/
```
```

---

## 五、下一步

1. 在 GitHub 创建新仓库或选择目标仓库
2. 推送代码到 GitHub
3. 验证文件正确上传
4. （可选）添加 README.md 增加说明
5. （可选）提交到 Skills Marketplace 列表

---

## 六、快速命令（一键推送）

如果你想在命令行直接执行，替换 `YOUR_USERNAME` 后运行：

```bash
cd "C:\Users\odiel\Projects\experiments\chinese-prompt-compressor" && \
git remote add origin https://github.com/YOUR_USERNAME/zh-cn-prompt-compressor.git && \
git push -u origin master
```

---

**请将 `YOUR_USERNAME` 替换为你的 GitHub 用户名后执行上述命令。**
