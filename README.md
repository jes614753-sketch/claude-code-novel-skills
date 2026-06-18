# Claude Code Novel Skills

为 Claude Code 打造的 AI 小说写作工具集，包含 4 个专业 skill：

## Skills

| Skill | 说明 |
|-------|------|
| **novel-studio** | AI 小说写作工作室 — 技法库驱动 + 10维度评分 + 复盘反哺，多 Agent 协作 |
| **novel-rewrite** | 小说章节定向改写 — 三步流水线（分析师→写手→检查员），含自动重试 |
| **novel-note-workflow** | 读书笔记工作流 — Chrome CDP 读起点小说 → LM Studio 生成结构化笔记 → 自动上传飞书 |
| **novel-writer-workflow-guide** | 七步系统化创作方法论指导，适合项目启动和工作流组织 |

## 安装

### 前置条件

- [Claude Code](https://claude.ai/code) 已安装
- Python 3.10+
- Node.js 18+（部分 skill 需要）

### 手动安装

将对应 skill 目录复制到 Claude Code skills 目录：

```bash
# Windows
cp -r novel-studio ~/.claude/skills/
cp -r novel-rewrite ~/.claude/skills/
cp -r novel-note-workflow ~/.claude/skills/
cp -r novel-writer-workflow-guide ~/.claude/skills/

# macOS/Linux
cp -r novel-studio ~/.claude/skills/
cp -r novel-rewrite ~/.claude/skills/
cp -r novel-note-workflow ~/.claude/skills/
cp -r novel-writer-workflow-guide ~/.claude/skills/
```

### Windows PowerShell 安装

```powershell
Copy-Item -Recurse novel-studio "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse novel-rewrite "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse novel-note-workflow "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse novel-writer-workflow-guide "$env:USERPROFILE\.claude\skills\"
```

## 使用方法

### Novel Studio（写作工作室）

```
# 创建项目
创建一个玄幻修仙项目，主角叫秦羽

# 启动写作流水线
为第1章启动写作流水线

# 查看技法库
查看技法库中有哪些开篇技法

# 评分
对第3章进行10维度评分

# 复盘
复盘第3章
```

### Novel Rewrite（章节改写）

```
# 基本用法
改写第33章 灰鸥号残片增加奥斯本子承包商标识

# 完整参数
--project 15 --chapter 33 --instructions "改写指令"
```

### Novel Note Workflow（读书笔记）

```
# 读取起点小说生成笔记
帮我读一下起点小说《XXX》前三章，生成笔记上传飞书
```

### Novel Writer Workflow Guide（创作指南）

```
# 启动创作工作流
我想写小说
```

## 架构

```
novel-studio/
├── SKILL.md                    # 主入口
├── skill.json                  # 元数据
├── scripts/
│   ├── word_count.py           # 字数统计工具
│   └── start_backend.ps1       # 启动后端
└── skills/
    ├── expand/                 # 扩写规则
    ├── pipeline/               # 流水线操作
    ├── retrospective/          # 复盘操作
    ├── scoring/                # 评分操作
    ├── techniques/             # 技法库管理
    └── shared-rules.md         # 共享规则

novel-rewrite/
├── SKILL.md
└── prompts/
    ├── rewrite_analyst.md      # 分析师 prompt
    ├── rewrite_writer.md       # 写手 prompt
    ├── rewrite_writer_revision.md  # 修订 prompt
    ├── rewrite_checker.md      # 检查员 prompt
    └── shared/                 # 共享规则

novel-note-workflow/
└── SKILL.md

novel-writer-workflow-guide/
└── SKILL.md
```

## License

MIT
