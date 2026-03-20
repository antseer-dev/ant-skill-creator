# Ant Skill Creator

![Supports](https://img.shields.io/badge/Supports-Claude%20Code%20%7C%20Open%20Code%20%7C%20Cursor%20%7C%20OpenClaw-blue)

一个平台无关的技能创建工具，用于创建、测试和改进AI代理技能。

## 目录

- [简介](#简介)
- [支持的平台](#支持的平台)
- [安装方法](#安装方法)
  - [Claude Code](#claude-code)
  - [OpenCode](#opencode)
  - [Cursor](#cursor)
  - [OpenClaw](#openclaw)
- [使用方法](#使用方法)
  - [创建新技能](#创建新技能)
  - [改进现有技能](#改进现有技能)
  - [运行测试](#运行测试)
  - [打包技能](#打包技能)
- [核心工作流程](#核心工作流程)
- [文件结构说明](#文件结构说明)
- [常见问题](#常见问题)

---

## 简介

Ant Skill Creator 是一个通用的技能创建工具，帮助您：

- 从零开始创建新的AI代理技能
- 修改和改进现有技能
- 运行测试以验证技能性能
- 优化技能描述以提高触发准确性
- 打包技能以便分发

该工具遵循 Agent Skills 开放标准，可在多个AI编程工具中使用。

---

## 支持的平台

| 平台 | 触发方式 | 说明 |
|------|----------|------|
| **Claude Code** | `/ant-skill-creator` 斜杠命令 | Anthropic的AI编程工具 |
| **OpenCode** | `/ant-skill-creator` 斜杠命令 | 开源AI代理框架 |
| **Cursor** | 自动触发 | 通过description描述自动匹配 |
| **OpenClaw** | 自动触发 | 开源AI代理框架 |

---

## 安装方法

### Claude Code

#### 方法1：全局安装

```bash
# 复制到Claude Code的skills目录
cp -r /path/to/ant-skill-creator ~/.claude/skills/
```

#### 方法2：项目级安装

```bash
# 复制到项目目录
cp -r /path/to/ant-skill-creator /your/project/.claude/commands/
```

#### 方法3：通过marketplace注册

在 `.claude-plugin/marketplace.json` 中添加：

```json
{
  "plugins": [
    {
      "name": "my-skills",
      "description": "My custom skills",
      "source": "./",
      "skills": [
        "./skills/ant-skill-creator"
      ]
    }
  ]
}
```

### OpenCode

#### 方法1：全局安装

```bash
# 创建skill目录（如果不存在）
mkdir -p ~/.config/opencode/skill

# 复制到全局skill目录
cp -r /path/to/ant-skill-creator ~/.config/opencode/skill/
```

#### 方法2：项目级安装

```bash
# 在项目根目录创建skill目录
mkdir -p skill

# 复制到项目skill目录
cp -r /path/to/ant-skill-creator ./skill/
```

#### 验证安装

```bash
# 重启OpenCode后，输入以下命令测试
/ant-skill-creator
```

### Cursor

#### 方法1：个人级安装

```bash
# 创建skills目录（如果不存在）
mkdir -p ~/.cursor/skills

# 复制到个人skills目录
cp -r /path/to/ant-skill-creator ~/.cursor/skills/
```

#### 方法2：项目级安装

```bash
# 创建项目skills目录
mkdir -p .cursor/skills

# 复制到项目skills目录
cp -r /path/to/ant-skill-creator .cursor/skills/
```

#### 方法3：兼容目录

Cursor 也支持以下目录：
- `.agents/skills/`
- `.claude/skills/`
- `.codex/skills/`

```bash
# 使用兼容目录
mkdir -p .agents/skills
cp -r /path/to/ant-skill-creator .agents/skills/
```

#### 触发方式

Cursor 使用自动触发机制。当您输入以下内容时，skill 会自动激活：

- "我想创建一个技能"
- "帮我创建一个skill"
- "创建新技能"
- "测试技能"
- "改进技能"

### OpenClaw

#### 方法1：项目级安装

```bash
# 创建skills目录
mkdir -p skills

# 复制到skills目录
cp -r /path/to/ant-skill-creator ./skills/
```

#### 方法2：通过ClawHub安装（如果已发布）

```bash
npx clawhub@latest install ant-skill-creator
```

#### 触发方式

OpenClaw 使用自动触发机制。当您输入以下内容时，skill 会自动激活：

- "创建技能"
- "我想做一个skill"
- "帮我开发一个新技能"

---

## 使用方法

### 创建新技能

#### 步骤1：启动skill

**Claude Code / OpenCode：**
```
/ant-skill-creator
```

**Cursor / OpenClaw：**
```
我想创建一个技能，用于自动格式化代码
```

#### 步骤2：描述需求

AI会询问以下问题：

1. **技能的功能是什么？**
   - 例如："这个技能应该能够自动格式化Python代码"

2. **什么时候触发这个技能？**
   - 例如："当用户提到'格式化代码'、'format code'、'代码美化'时"

3. **期望的输出格式是什么？**
   - 例如："直接修改文件，或者输出格式化后的代码"

4. **是否需要测试用例？**
   - 对于有客观验证输出的技能，建议设置测试用例

#### 步骤3：编写技能

AI会帮您创建 SKILL.md 文件，包含：

```yaml
---
name: python-formatter
description: |
  Format Python code according to PEP 8 standards.
  Use this skill when the user mentions formatting, 
  beautifying, or cleaning up Python code.
---

# Python Code Formatter

[详细的技能指令...]
```

#### 步骤4：创建测试用例

AI会创建 `evals/evals.json` 文件：

```json
{
  "skill_name": "python-formatter",
  "evals": [
    {
      "id": 1,
      "prompt": "Format this Python file according to PEP 8",
      "expected_output": "Formatted Python code",
      "files": ["sample.py"],
      "expectations": [
        "Code follows PEP 8 style",
        "Imports are sorted",
        "No trailing whitespace"
      ]
    }
  ]
}
```

### 改进现有技能

#### 步骤1：指定技能

**Claude Code / OpenCode：**
```
/ant-skill-creator
我想改进现有的python-formatter技能
```

**Cursor / OpenClaw：**
```
帮我改进 python-formatter 这个技能
```

#### 步骤2：描述改进点

告诉AI您想要改进的地方：

- "技能触发不够准确"
- "输出格式需要调整"
- "需要支持更多文件类型"

#### 步骤3：迭代改进

AI会：
1. 修改技能内容
2. 运行测试验证
3. 根据反馈继续改进
4. 重复直到满意

### 运行测试

#### 并行执行（Claude Code / OpenCode）

AI会同时启动多个子代理执行测试：

```
测试任务1：执行测试用例1（使用技能）
测试任务2：执行测试用例1（不使用技能，基线对比）
测试任务3：执行测试用例2（使用技能）
测试任务4：执行测试用例2（不使用技能，基线对比）
```

#### 串行执行（Cursor / OpenClaw）

AI会依次执行每个测试：

```
1. 执行测试用例1（使用技能）→ 保存结果
2. 执行测试用例1（不使用技能）→ 保存结果
3. 执行测试用例2（使用技能）→ 保存结果
4. 执行测试用例2（不使用技能）→ 保存结果
```

#### 查看测试结果

**使用评估查看器：**

```bash
python eval-viewer/generate_review.py <workspace>/iteration-1 --skill-name my-skill
```

这会打开浏览器显示测试结果。

**手动查看：**

测试结果保存在 `<skill-name>-workspace/` 目录：

```
my-skill-workspace/
├── iteration-1/
│   ├── eval-0/
│   │   ├── with_skill/
│   │   │   └── outputs/
│   │   └── without_skill/
│   │       └── outputs/
│   ├── eval-1/
│   │   ├── with_skill/
│   │   │   └── outputs/
│   │   └── without_skill/
│   │       └── outputs/
│   ├── grading.json
│   └── benchmark.json
```

### 打包技能

当技能开发完成后，可以打包为 `.skill` 文件：

```bash
python -m scripts.package_skill /path/to/my-skill
```

打包后的文件可以：
- 分享给其他人
- 发布到技能市场
- 备份存档

---

## 核心工作流程

### 完整流程图

```
┌─────────────────────────────────────────────────────────────┐
│                     创建新技能流程                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 理解需求 ──→ 2. 编写技能 ──→ 3. 创建测试用例              │
│       │              │              │                        │
│       ↓              ↓              ↓                        │
│  询问功能        创建SKILL.md    创建evals.json              │
│  询问触发条件                                                     │
│  询问输出格式                                                     │
│                                                             │
│  4. 执行测试 ──→ 5. 评估结果 ──→ 6. 迭代改进                   │
│       │              │              │                        │
│       ↓              ↓              ↓                        │
│  并行/串行执行    定量+定性评估   根据反馈修改                  │
│  保存输出         用户评审        重复直到满意                  │
│                                                             │
│  7. 打包技能（可选）                                          │
│       │                                                      │
│       ↓                                                      │
│  生成.skill文件                                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 快速参考

| 步骤 | 动作 | 输出 |
|------|------|------|
| 1. 理解需求 | 与AI对话 | 需求文档 |
| 2. 编写技能 | 创建SKILL.md | 技能文件 |
| 3. 创建测试 | 创建evals.json | 测试用例 |
| 4. 执行测试 | 运行测试 | 输出文件 |
| 5. 评估结果 | 检查输出 | 评估报告 |
| 6. 迭代改进 | 修改技能 | 改进版本 |
| 7. 打包技能 | 运行打包脚本 | .skill文件 |

---

## 文件结构说明

### 技能目录结构

```
my-skill/
├── SKILL.md           # 必需：技能主文件
├── LICENSE.txt        # 可选：许可证
├── scripts/           # 可选：辅助脚本
│   └── helper.py
├── references/        # 可选：参考文档
│   └── api-docs.md
├── assets/            # 可选：资源文件
│   └── template.html
└── evals/             # 可选：测试用例
    └── evals.json
```

### SKILL.md 结构

```yaml
---
name: my-skill                    # 技能名称（必需）
description: |                    # 触发描述（必需）
  这个技能做什么...
  什么时候触发...
---

# 技能标题

## 概述
技能的概述说明...

## 使用方法
具体的使用步骤...

## 示例
输入输出示例...
```

### evals.json 结构

```json
{
  "skill_name": "my-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "用户提示",
      "expected_output": "期望输出描述",
      "files": ["输入文件路径"],
      "expectations": [
        "断言1：输出包含X",
        "断言2：使用了脚本Y"
      ]
    }
  ]
}
```

### 评估结果结构

```
my-skill-workspace/
├── iteration-1/
│   ├── eval-0/
│   │   ├── with_skill/
│   │   │   ├── outputs/           # 技能输出
│   │   │   └── transcript.md      # 执行记录
│   │   └── without_skill/
│   │       └── outputs/           # 基线输出
│   ├── eval-1/
│   │   ├── with_skill/
│   │   └── without_skill/
│   ├── grading.json               # 评估结果
│   ├── benchmark.json             # 基准数据
│   └── feedback.json              # 用户反馈
├── iteration-2/
│   └── ...
└── feedback.json                  # 最终反馈
```

---

## 常见问题

### Q: 如何知道skill是否正确安装？

**Claude Code / OpenCode：**
输入 `/ant-skill-creator`，如果出现响应说明安装成功。

**Cursor / OpenClaw：**
输入 "我想创建一个技能"，如果AI开始询问需求说明触发成功。

### Q: 测试用例应该写几个？

建议从2-3个测试用例开始，覆盖：
1. 典型使用场景
2. 边界情况
3. 可能的错误输入

随着技能迭代，可以逐步增加测试用例。

### Q: 如何优化技能触发？

如果技能触发不准确：

1. 运行触发测试评估
2. 查看哪些查询应该触发但没有触发
3. 查看哪些查询不应该触发但触发了
4. 调整SKILL.md中的description字段
5. 重复测试直到触发准确

### Q: 支持哪些文件类型？

技能可以处理任何文件类型，常见类型包括：
- 文本文件：.txt, .md, .json, .csv
- 代码文件：.py, .js, .ts, .java, .go
- 文档文件：.pdf, .docx, .xlsx
- 图片文件：.png, .jpg, .svg

### Q: 如何分享技能？

1. 打包技能：`python -m scripts.package_skill <skill-path>`
2. 分享生成的 `.skill` 文件
3. 接收方解压到对应的skills目录即可

### Q: 技能可以调用外部API吗？

可以！在技能的scripts目录中放置脚本，脚本可以：
- 调用REST API
- 执行数据库查询
- 读写文件系统
- 运行命令行工具

### Q: 多个技能会冲突吗？

不会。每个技能独立运行，AI会根据用户的输入选择最匹配的技能。确保每个技能的description足够独特即可。

---

## 技术支持

如有问题或建议，请通过以下方式联系：

- 提交Issue到项目仓库
- 查看 `references/schemas.md` 了解详细的JSON结构
- 阅读 `agents/` 目录下的子代理文档

---

## 许可证

本项目使用 Apache License 2.0 许可证。详见 `LICENSE.txt` 文件。
