# 我做了一个元技能：Skills 的 Skills，一句话批量生产 AI 工具 🏭

家人们，上次写了 Meta-skill 的文章，很多人问："那些 GitHub 项目我不会用啊，能不能更简单点？"

**今天就给你们最简单的方案！**

我做了一个 **元技能（Meta-skill）**，叫 skill-generator。它是 **Skills 的 Skills**，专门用来生成其他 Skills。

就像工厂流水线一样，一句话就能批量生产 AI 工具。

不需要：
- ❌ git clone
- ❌ cp 命令
- ❌ 终端操作
- ❌ 下载任何东西

只需要：
- ✅ 一句话
- ✅ 2-5分钟

**这才是真正的零门槛！**

---

## 🤔 痛点：创建 Skill 为什么这么麻烦？

### 方式1：手动创建

**步骤**：
1. 创建文件夹
2. 写 SKILL.md 文件
3. 写 YAML frontmatter（格式要对）
4. 写执行步骤
5. 写示例
6. 调试格式错误
7. 测试

**耗时**：30-60分钟

**问题**：
- 格式容易错
- 不知道怎么写规范
- 调试很烦

### 方式2：下载社区项目

**步骤**：
```bash
git clone https://github.com/xxx/SkillForge.git
cp -r SkillForge/skillforge ~/.claude/skills/
# 重启 Claude Code
```

**耗时**：10-15分钟

**问题**：
- 需要会用终端
- 需要会 git
- 对新手不友好

### 方式3：用官方 skill-creator

**步骤**：
1. 去 Claude.ai 设置
2. 开启 skill-creator
3. 新建聊天
4. 说 "Use skill-creator to..."
5. 回答一堆问题
6. 下载 zip
7. 上传或解压

**耗时**：5-10分钟

**问题**：
- 步骤还是多
- 要下载上传
- 不够直接

**有没有更简单的方式？**

---

## 💡 解决方案：skill-generator

我做了一个 Meta-skill，叫 **skill-generator**。

**特点**：
- ✅ 零安装：不需要下载任何东西
- ✅ 一句话：直接说"用 skill-generator 创建..."
- ✅ 2-5分钟：自动生成完整 Skill
- ✅ 高质量：遵循最佳实践

### 它能做什么？

1. **创建新 Skill**
   - 自动生成文件结构
   - 自动写 YAML frontmatter
   - 自动写执行步骤
   - 自动生成示例

2. **审查已有 Skill**
   - 检查格式是否正确
   - 检查是否遵循规范
   - 提供改进建议

3. **优化已有 Skill**
   - 添加新功能
   - 改进现有逻辑
   - 更新示例

---

## 🚀 如何使用？超简单！

### Step 1: 复制文件（只需要一次）

把这个 skill-generator 复制到你的 `.claude/skills/` 文件夹。

**文件结构**：
```
.claude/skills/skill-generator/
├── SKILL.md
├── README.md
└── examples/
    ├── example-input.md
    └── example-output.md
```

### Step 2: 重启 Claude Code 或刷新网页

让 Claude 识别这个新 Skill。

### Step 3: 开始用！

**就这么简单**：
```
用 skill-generator 创建一个周报生成 Skill
```

**AI 会问你几个问题**：
- Skill 名称？（建议：weekly-report-generator）
- 核心功能？（自动整理本周工作，生成周报）
- 输入输出？（输入工作内容，输出 Markdown 周报）

**2分钟后**：
```
✅ Skill 已创建：~/.claude/skills/weekly-report-generator/

使用方式：
"用 weekly-report-generator 生成本周周报"
```

**完成！**

---

## 💪 实战演示：5分钟创建3个 Skill

### 场景1：周报生成 Skill

**输入**：
```
用 skill-generator 创建一个周报生成 Skill
```

**AI 确认信息后，2分钟生成**：
```
✅ Skill 已创建：~/.claude/skills/weekly-report-generator/

文件清单：
- SKILL.md（核心指令）
- README.md（使用说明）
- examples/（示例文件）

使用方式：
"用 weekly-report-generator 生成本周周报"
```

**测试**：
```
你：用 weekly-report-generator 生成本周周报

AI：收到！请提供本周工作内容...
（引导式问答）

（生成周报）
# 本周工作周报（2026-01-13 至 2026-01-19）

## 完成的任务
1. 完成 skill-generator 开发
2. 写了2篇技术文章

## 遇到的问题
1. 图片生成 API 超时
   解决：改用本地图片

## 下周计划
1. 优化 skill-generator
2. 创建更多实用 Skills
```

**耗时**：2分钟创建 + 1分钟测试 = 3分钟

---

### 场景2：代码审查 Skill

**输入**：
```
用 skill-generator 创建一个代码审查 Skill，
检查：代码规范、性能问题、安全漏洞
```

**2分钟生成**：
```
✅ Skill 已创建：~/.claude/skills/code-reviewer/

使用方式：
"用 code-reviewer 审查这段代码"
```

**测试**：
```
你：用 code-reviewer 审查这段代码
（粘贴代码）

AI：收到！开始审查...

发现3个问题：
1. 性能问题：循环嵌套过深
   建议：使用 Map 优化查找
2. 安全问题：SQL 注入风险
   建议：使用参数化查询
3. 规范问题：变量命名不规范
   建议：使用驼峰命名
```

**耗时**：2分钟

---

### 场景3：会议纪要 Skill

**输入**：
```
用 skill-generator 创建一个会议纪要整理 Skill
```

**2分钟生成**：
```
✅ Skill 已创建：~/.claude/skills/meeting-notes/

使用方式：
"用 meeting-notes 整理这段会议录音"
```

**测试**：
```
你：用 meeting-notes 整理这段会议录音
（提供会议内容）

AI：收到！开始整理...

【讨论要点】
1. Q1 销售目标：500万
2. 新产品上线：3月15日

【决策事项】
1. 增加市场预算20%（已通过）

【待办任务】
1. 张三：完成产品测试（3月10日前）⚠️紧急
2. 李四：准备发布会PPT（3月12日前）
```

**耗时**：2分钟

---

**总耗时**：3个 Skill，共6分钟！

---

## 🆚 对比：哪种方式最简单？

| 方式 | 耗时 | 需要技能 | 步骤数 | 推荐度 |
|------|------|----------|--------|--------|
| 手动创建 | 30-60分钟 | 会写 YAML、Markdown | 7步 | ⭐ |
| 下载社区项目 | 10-15分钟 | 会用终端、git | 3步 | ⭐⭐⭐ |
| 官方 skill-creator | 5-10分钟 | 会下载上传文件 | 7步 | ⭐⭐⭐ |
| **skill-generator** | **2-5分钟** | **会说话** | **1步** | **⭐⭐⭐⭐⭐** |

**最简单的就是 skill-generator！**

---

## 🎯 高级功能：审查和优化

### 审查已有 Skill

**输入**：
```
用 skill-generator 审查 weekly-report-generator
```

**输出**：
```
正在审查 weekly-report-generator...

【审查结果】

✅ 通过的检查：
- YAML 格式正确
- 有清晰的执行步骤
- 包含示例

⚠️ 需要改进：
1. 缺少边界条件处理
   建议：添加"如果用户没有提供工作内容"的处理
2. 输出格式不够明确
   建议：提供更详细的输出模板

是否需要我自动优化？
```

### 优化已有 Skill

**输入**：
```
用 skill-generator 优化 weekly-report-generator，
增加数据统计功能（工作时长、任务数量）
```

**输出**：
```
正在优化 weekly-report-generator...

【优化内容】
1. 添加数据统计步骤
2. 更新输出格式
3. 更新示例

✅ 优化完成！

新功能：
- 总工作时长统计
- 完成任务数量统计
- 平均每任务耗时
```

---

## 💡 实用技巧

### 技巧1：批量创建

一次创建多个相关 Skills：
```
用 skill-generator 创建一个数据分析 Skill
用 skill-generator 创建一个数据可视化 Skill
用 skill-generator 创建一个数据清洗 Skill
```

### 技巧2：迭代优化

先创建简单版本，再逐步优化：
```
# 第一步：创建基础版本
用 skill-generator 创建一个周报生成 Skill

# 第二步：测试使用

# 第三步：优化
用 skill-generator 优化 weekly-report-generator，
增加数据统计功能
```

### 技巧3：参考示例

查看生成的示例文件，学习如何使用：
```
.claude/skills/weekly-report-generator/examples/
├── example-input.md   # 看这个了解输入格式
└── example-output.md  # 看这个了解输出格式
```

---

## ⚠️ 注意事项

### 1. 生成后要测试

虽然 skill-generator 生成的质量很高，但还是要测试：
- 测试基本功能
- 测试边界情况
- 根据实际使用调整

### 2. 保持功能单一

一个 Skill 只做一件事：
- ✅ 好：周报生成 Skill
- ❌ 不好：周报生成 + 数据分析 + 邮件发送 Skill

如果功能太复杂，拆分成多个 Skills。

### 3. 定期优化

根据实际使用优化：
- 发现问题及时修复
- 添加新功能
- 改进用户体验

---

## 🎁 获取 skill-generator

### 方式1：复制文件（推荐）

我已经把 skill-generator 的完整代码放在文章末尾了，直接复制到你的 `.claude/skills/skill-generator/` 文件夹即可。

### 方式2：自己创建

如果你想自己创建，可以参考我的实现逻辑：
1. 创建 SKILL.md（核心逻辑）
2. 创建 README.md（使用说明）
3. 创建 examples/（示例文件）

---

## 📝 完整代码

### SKILL.md

```markdown
---
name: skill-generator
description: 专门用来创建、优化、审查其他 Claude Skills 的 Meta-skill
---

# Skill Generator

## 功能
帮助用户快速创建高质量的 Claude Skills

## 使用方式
用户说："用 skill-generator 创建一个 [功能描述] Skill"

## 执行步骤

### Step 1: 理解需求
询问用户：
- Skill 名称（kebab-case 格式）
- 核心功能
- 输入输出格式

### Step 2: 生成文件结构
创建：
- SKILL.md（核心指令）
- README.md（使用说明）
- examples/（示例文件）

### Step 3: 生成 SKILL.md 内容
包含：
- YAML frontmatter
- 功能说明
- 执行步骤
- 输出格式
- 边界条件
- 示例

### Step 4: 验证
检查：
- YAML 格式正确
- 指令清晰
- 有完整示例

### Step 5: 输出结果
告知用户：
- 文件路径
- 使用方式
- 下一步操作
```

### README.md

```markdown
# Skill Generator

快速创建 Claude Skills 的 Meta-skill

## 使用方式

创建新 Skill：
\`\`\`
用 skill-generator 创建一个 [功能描述] Skill
\`\`\`

审查已有 Skill：
\`\`\`
用 skill-generator 审查 [skill-name]
\`\`\`

优化已有 Skill：
\`\`\`
用 skill-generator 优化 [skill-name]
\`\`\`

## 特点

- ✅ 2-5分钟创建完整 Skill
- ✅ 自动生成规范文件结构
- ✅ 遵循最佳实践
- ✅ 可审查和优化
```

---

## 🎯 总结

**创建 Claude Skills 从未如此简单！**

**以前**：
- 手动创建：30-60分钟
- 下载项目：10-15分钟
- 官方工具：5-10分钟

**现在**：
- **skill-generator：2-5分钟**
- **一句话搞定**
- **零门槛**

**效率提升：10倍起步！**

---

**你用 skill-generator 创建了哪些 Skills？在评论区分享吧！👇**

**觉得有用的话，点个赞、转发给需要的朋友！💪**

---

## 附录：完整文件内容

为了方便大家使用，我把完整的文件内容都放在这里了。

### 文件结构
```
.claude/skills/skill-generator/
├── SKILL.md
├── README.md
└── examples/
    ├── example-input.md
    └── example-output.md
```

直接复制到你的 `.claude/skills/` 文件夹，重启 Claude Code 或刷新网页即可使用！

**开始创建你的第一个 Skill 吧！** 🚀
