# 从零开始，将你的工作流转化为一套可用 Skill —— 以 `web-video-presentation` 为例

> 本文档深入拆解 `web-video-presentation` Skill 的设计与实现，提炼出一套**可复用的 Skill 构建方法论**。读完你会理解：一个生产级 Skill 由哪些部分组成、每一层解决什么问题、以及如何将你自己的领域经验编码成 AI 可执行的工作流。

---

## 目录

1. [什么是 Skill？—— 思维模型](#1-什么是-skill--思维模型)
2. [`web-video-presentation` 全貌拆解](#2-web-video-presentation-全貌拆解)
   - [2.1 文件结构总览](#21-文件结构总览)
   - [2.2 SKILL.md —— Skill 的主程序](#22-skillmd--skill-的主程序)
   - [2.3 manifest.json —— 元数据名片](#23-manifestjson--元数据名片)
   - [2.4 references/ —— 领域方法论库](#24-references--领域方法论库)
   - [2.5 templates/ —— 可执行产物模板](#25-templates--可执行产物模板)
   - [2.6 themes/ —— 可配置化资产](#26-themes--可配置化资产)
   - [2.7 scripts/ —— 自动化脚本](#27-scripts--自动化脚本)
3. [核心设计模式提炼](#3-核心设计模式提炼)
4. [构建你自己的 Skill：六步法](#4-构建你自己的-skill六步法)
5. [质量自检清单](#5-质量自检清单)
6. [常见陷阱与反模式](#6-常见陷阱与反模式)

---

## 1. 什么是 Skill？—— 思维模型

一个 Skill 本质上是一个 **"AI 可执行的操作手册"**。它不是简单的提示词（prompt），而是一个结构化的知识包，包含：

| 层次 | 是什么 | 类比 |
|---|---|---|
| **SKILL.md** | 顶层工作流编排 + 硬性约束 | 主程序 / 总指挥 |
| **references/** | 各阶段的详细方法论 | 子函数 / 操作规范 |
| **templates/** | 可复制的代码 / 文件模板 | 脚手架 / 样板 |
| **themes/** | 可配置的资产包 | 配置项 / 插件 |
| **scripts/** | 自动化命令行工具 | 构建脚本 |
| **manifest.json** | 元数据（名称 / 版本 / 兼容性） | package.json |

**Skill 的核心价值**：将你在某个领域的最佳实践、隐性知识、判断标准，转化为 AI agent 可以**严格遵照执行**的结构化指令。好的 Skill 让 AI 产出的质量接近甚至达到专家水平。

---

## 2. `web-video-presentation` 全貌拆解

### 2.1 文件结构总览

```
skills/web-video-presentation/
├── manifest.json              # 元数据：名称、版本、分类、兼容平台
├── SKILL.md                   # ★ 主文件：完整工作流 + 硬性协议 + 各阶段指引
├── README.md                  # 人类可读的 Skill 介绍（英文）
├── README.zh-CN.md            # 人类可读的 Skill 介绍（中文）
│
├── references/                # ★ 领域方法论（AI 执行时的"知识库"）
│   ├── SCRIPT-STYLE.md        #   文章 → 口播稿的风格指南（8原则+去AI味5类+平台变体）
│   ├── OUTLINE-FORMAT.md      #   outline.md 格式规范（字段约定+命名规则+信息池）
│   ├── CHAPTER-CRAFT.md       #   章节开发单一入口（原则+决策树+工具箱+反模式+自检）
│   ├── THEMES.md              #   主题系统完整契约（token清单+创作流程+反模式）
│   ├── AUDIO.md               #   音频合成流程（provider-agnostic架构+故障排查）
│   ├── RECORDING.md           #   录屏与后期指南
│   └── EXAMPLES/              #   可选的结构参考（不是抄袭模板）
│       ├── hook-chapter/      #   钩子型开场完整代码
│       ├── list-reveal/       #   列举型章节完整代码
│       └── case-tech-review/  #   科技测评型章节
│
├── templates/                 # ★ 可执行产物模板（脚手架复制到用户项目）
│   ├── index.html
│   ├── vite.config.ts
│   └── src/
│       ├── App.tsx            #   主应用：step驱动+音频播放+模式切换
│       ├── main.tsx           #   入口
│       ├── registry/          #   章节注册系统
│       │   ├── types.ts       #     ChapterDef / Narration 类型定义
│       │   └── chapters.ts    #     章节注册表（单一真相源）
│       ├── hooks/             #   核心 hooks
│       │   ├── useStepper.ts  #     全局step游标（持久化+键盘+跳转）
│       │   ├── useStageScale.ts
│       │   ├── useAudioPlayer.ts
│       │   └── useAutoMode.ts
│       ├── components/        #   舞台组件
│       │   ├── Stage.tsx      #     16:9固定舞台+点击推进
│       │   ├── ProgressBar.tsx#     隐藏式进度条
│       │   ├── MaskReveal.tsx #     遮罩揭示动画
│       │   ├── AutoStartGate.tsx
│       │   └── AutoToggle.tsx
│       ├── chapters/01-example/  # 示例章节
│       ├── styles/            #   基础样式+动画+字体
│       └── scripts/           #   音频流水线脚本
│           ├── extract-narrations.ts
│           ├── synthesize-audio.sh
│           └── tts-providers/ #   可插拔TTS后端
│
├── themes/                    # ★ 23套主题（每套 = theme.json + tokens.css）
│   ├── midnight-press/
│   ├── paper-press/
│   ├── newsroom/
│   └── ... (20 more)
│
└── scripts/
    └── scaffold.sh            # 一键脚手架脚本
```

**关键观察**：这个 Skill 的代码量超过 5000 行（不含主题），但它不是一股脑扔给 AI 的。每一层都有**明确的"何时读"指令**，AI agent 在正确的阶段只读正确的文件。

---

### 2.2 SKILL.md —— Skill 的主程序

`SKILL.md` 是一个 Skill 的**大脑**。它的结构可以抽象为一个通用模板：

```markdown
---
name: <skill-name>
description: <一句话说清楚这个 Skill 做什么 + 适用场景>
---

# <Skill 标题>

## 适用场景（When to use）
- 场景 1
- 场景 2
- 场景 3

## 工作流总览（一张图）
```
Phase 1 → Checkpoint → Phase 2 → Checkpoint → Phase 3 → Phase 4
```
+ 工作目录约定（文件树）

## 硬性自检协议（贯穿全流程的铁律）
| 产出 | 自检清单 | 执行方式（优先级降级） |

## 各阶段文件读取指南（一张表）
| 阶段 | 必读 | 按需查 |
- 这是性能优化 + 防止 agent 遗忘的关键设计

## Phase 1 —— ...
### 1.1 识别输入（分支表）
### 1.2 核心产出（具体怎么做 + 边界约束）

## Checkpoint A —— 硬节点（必须停！）
- agent 要做的预备工作
- 展示模板
- 收到反馈后的行为

## Phase 2 —— ...
### 2.1 ...
### 2.2 ...
...

## Checkpoint B —— ...

## Phase 3 —— ...

## 常见反馈速查
```

#### 设计要点分析

**① YAML Frontmatter —— 让 Skill 可被发现**

```yaml
---
name: web-video-presentation
description: 把一篇文章或口播稿，做成"看起来像视频"的点击驱动 16:9 网页演示...
---
```

这个 description 是 Skill 被检索和匹配时的关键字段。它应该包含：
- 这个 Skill 做什么（核心功能）
- 适用于什么场景（触发条件）
- 产出什么（交付物）

**② 工作流总览 —— 给 agent 一张地图**

```
Phase 1   内容编写
   1.1  识别用户输入
   1.2  一次产出 script.md + outline.md
   ▼
[Checkpoint Plan]      ← 必须停。一次对齐 5 件事
   ▼
Phase 2   网页开发
   2.1  脚手架
   2.2  第 1 章 = 主线程 + 强制验收
        ▼
        [硬节点] 用户验收第 1 章 ← 不可跳过
        ▼
   2.3  第 2~N 章（按选定模式）
   ▼
[Checkpoint Audio]     ← 必须停
   ▼
Phase 3   音频合成（可选）
   ▼
Phase 4   录屏 + 后期
```

这个 ASCII 流程图是整个 Skill 的骨架。设计原则：
- **Phase 是连续的**，checkpoint 是**硬中断**——agent 不能自己跨过去
- 每个 Phase 下面有明确的子步骤编号
- 工作目录约定（文件树）让 agent 知道产物该放在哪

**③ 硬性自检协议 —— 质量保证机制**

```markdown
| 产出 | 自检清单出处 |
|---|---|
| `script.md` | SCRIPT-STYLE.md 三层自检（形式 / 风骨 / 念出来） |
| `outline.md` | OUTLINE-FORMAT.md 自检 |
| 单章实现完成 | CHAPTER-CRAFT.md 完工自检 |

执行方式（按能力降级）：
1. Agent Teams（最优）
2. subAgent（次优）
3. 自检（兜底）

铁律：拿到结论后先按 fail 项把产出改完，再向用户汇报。
```

这是整个 Skill 最精妙的设计之一：
- **明确的自检清单引用**——agent 知道去哪找标准
- **能力降级策略**——不同环境有不同执行方式，但标准不变
- **铁律**——修复 → 汇报，禁止"先汇报再修"

**④ 各阶段文件读取指南 —— 解决 agent 上下文遗忘**

| 阶段 | 必读（每次都看） | 一次性看完 / 按需查 |
|---|---|---|
| Phase 1.2 | SCRIPT-STYLE.md + OUTLINE-FORMAT.md + article.md | —— |
| Checkpoint Plan | —— | themes/*/theme.json |
| Phase 2.4 实现单章（×N 次） | **CHAPTER-CRAFT.md** 单一入口 + theme.json + outline段落 + article段落 | EXAMPLES/（可选） |
| Phase 3 | AUDIO.md | tts-providers/README.md |
| Phase 4 | RECORDING.md | —— |

这是**上下文窗口管理**的绝佳实践：
- 长会话里 agent 容易遗忘早期读过的原则
- 每阶段明确"必读"文件，agent 不需要一次性加载全部
- "单一入口"设计（CHAPTER-CRAFT.md 包含全部章节开发知识）减少文件跳转

**⑤ Checkpoint 设计 —— 人机协作的锚点**

每个 Checkpoint 包含：
1. **agent 预备工作**（读什么、生成什么）
2. **展示模板**（用结构化格式呈现给用户）
3. **用户可能的反馈 + agent 的响应行为**

例如 Checkpoint Plan 让用户**一次对齐 5 件事**（稿子 / outline / 主题 / 素材 / 开发模式），而不是分 5 次问——大幅减少交互轮次。

**⑥ 开发模式（A/B/C）—— 适配不同环境能力**

| 模式 | 行为 | 适用场景 |
|---|---|---|
| A · 逐章确认（默认） | 每章暂停验收 | 风险最低，用户不明确时默认 |
| B · 顺序开发 | 主线程做完统一验收 | agent 不支持并行 |
| C · 并行开发 | subagent 并行 | 最快，但有风格差异预期 |

这是**能力适配**的典范——Skill 不假设 agent 都有高级并行能力，而是提供降级路径。

---

### 2.3 manifest.json —— 元数据名片

```json
{
  "name": "web-video-presentation",
  "version": "1.2.1",
  "category": "Web Video / Presentation",
  "description": "Turn scripts, articles, lessons... into click-driven 16:9 web presentations...",
  "homepage": "https://github.com/...",
  "compat": ["claude-code", "claude-ai", "cursor", "codex-cli", "gemini-cli", "opencode"]
}
```

`compat` 字段声明了 Skill 可以在哪些 AI 编码助手上运行，这是一个**平台兼容性声明**。

---

### 2.4 references/ —— 领域方法论库

这是 Skill 的**知识核心**。每份 reference 文件都是一份**高度结构化的操作规范**，而不是泛泛的"最佳实践"文章。

#### 以 `SCRIPT-STYLE.md` 为例 —— 将隐性知识显性化

这份文件把"写出不像 AI 的口播稿"这个模糊需求，拆解成了**可执行、可检查的规则**：

**三层结构**：

1. **最高原则**（一条）：信息保留度 ≥ 60%
   - 有量化标准：`len(script) ÷ len(article) ≥ 0.6`
   - 有例外清单：允许压缩什么、禁止压缩什么
   - 有兜底策略：原文太长时主动告知用户而非偷偷压缩

2. **形式层**（8 条原则）：口语化、短句、第二人称、钩子、节奏停顿、数字翻译、不堆结构词、具体例子
   - 每条都有 ✅/❌ 对照表
   - 有判断标准（"念出来会不会觉得这人端着"）

3. **风骨层**（去 AI 味五类）：假共情、假深刻、自我标榜、万能模板、排比堆砌
   - 每类有典型句式清单
   - 有修改方案（不是只说"不要这样"）
   - 有终极测试：**张嘴念出来**

**关键设计模式**：
- **量化标准**优先于模糊判断
- **正反例对照**让 agent 有具体参考
- **自检清单**把审查变成逐项打勾的机械操作
- **分层自检**（形式 → 风骨 → 念出来）保证不遗漏

#### 以 `CHAPTER-CRAFT.md` 为例 —— 单一入口设计

这份文件是所有章节开发知识的**唯一入口**，agent 不需要在多份文件间跳转。内容覆盖：

| Part | 内容 | 作用 |
|---|---|---|
| Part 0 | 十条原则（一句话索引） | 快速回忆 |
| Part 1 | 开工 5 问（self-prompting） | 引导 agent 在写代码前想清楚 |
| Part 2 | 关系→动作决策树 | 内容驱动的动画选型 |
| Part 3 | 视觉工具箱 | 可用的技术手段 |
| Part 4 | 时长参考 | 节奏基准 |
| Part 5 | 反 AI 味反模式 | 禁止清单 |
| Part 6 | 代码硬规则 | 不能踩的红线 |
| Part 7 | 完工自检（16 项 checkbox） | 交付前强制核查 |
| Part 8 | 反馈速查 | 常见用户意见的处理策略 |

**关键洞察**：
- **"底线"表述**：用"这是底线"、"禁止"、"必须"等绝对化语言，不给 agent 留下模糊空间
- **正反例对照**：AI 味的反模式有具体视觉描述（"紫粉渐变"、"圆角彩色边框"）
- **代码约束明确**：哪些必须用 token（颜色/字体）、哪些可以硬编码（字号/间距/动画时长）
- **自检 = 必须执行的代码**，不是可选的建议

#### 以 `OUTLINE-FORMAT.md` 为例 —— 边界定义

这份文件最精彩的设计是**明确写了 "outline 不写什么"**：

| outline 必须写 | outline 不要写 |
|---|---|
| 章节切分 / step 数 / 估时 | 具体动画类型 |
| 每步屏幕内容 | CSS 实现手段 |
| 章节级信息池 | 时长数值 |
| 步级关系名前缀 | 持续微动 / 错峰量 |

这种正反边界定义**防止 agent 越界**，给下游章节开发保留了设计空间。

---

### 2.5 templates/ —— 可执行产物模板

`templates/` 目录包含的是**会被复制到用户项目中的完整代码**。设计要点：

#### 架构设计

```
templates/src/
├── App.tsx                 # 主应用：把 stepper + audioPlayer + stage 串起来
├── main.tsx                # 入口（极简）
├── registry/
│   ├── types.ts            # ChapterDef / Narration 类型 —— 这就是"接口契约"
│   └── chapters.ts         # 章节注册表 —— 加新章节只改这一个文件
├── hooks/
│   ├── useStepper.ts       # 全局 step 游标（核心状态机）
│   ├── useStageScale.ts    # 16:9 缩放
│   ├── useAudioPlayer.ts   # 音频播放 + 自动推进
│   └── useAutoMode.ts      # 三种播放模式切换
├── components/
│   ├── Stage.tsx            # 舞台（点击推进 + 三层嵌套布局）
│   ├── ProgressBar.tsx      # 隐藏进度条
│   ├── MaskReveal.tsx       # 遮罩揭示动画（复用组件）
│   └── ...
├── chapters/01-example/    # 示例章节（带 narrations.ts）
└── styles/
    ├── tokens.css           # ← 主题 token 注入点（scaffold.sh 覆盖此文件）
    ├── base.css             # 基础样式 + primitive class 默认值
    ├── animations.css       # 通用动画 keyframes
    └── fonts.css            # Google Fonts 加载
```

#### 关键架构决策

**① `narrations.ts` 作为单一真相源**

```typescript
// types.ts
export type Narration = string;  // 一个 step 的口播文本

export interface ChapterDef {
  id: string;
  title: string;
  narrations: Narration[];  // ★ 长度 = step 数
  Component: ComponentType<ChapterStepProps>;
}
```

这个设计让 step 数量、音频文本、代码逻辑**三合一**：
- `chapters.ts` 注册时就知道 step 数（`narrations.length`）
- `extract-narrations.ts` 扫所有 narrations 生成 `audio-segments.json`
- Auto 模式按 `narrations` 索引播放对应 mp3
- **永远不会漂移**

**② 全局 step 计数器 + 每步独占整屏**

```typescript
// ChapterStepProps —— 章节只需要关心 step 数字
interface ChapterStepProps {
  step: number;  // 0..(narrations.length - 1)
}

// 章节实现模式
export default function MyChapter({ step }: ChapterStepProps) {
  if (step === 0) return <Scene0 />;
  if (step === 1) return <Scene1 />;
  if (step === 2) return <Scene2 />;
  // ...
}
```

这个模式的核心优势：
- **每步是纯函数**，没有状态管理复杂性
- **没有定时器**，不会出现竞态
- **点击推进**，节奏由讲者控制

**③ 主题 token 系统 —— 关注点分离**

```css
/* 主题 tokens.css 定义颜色变量 */
:root {
  --shell: #0d0b09;
  --surface: #1a1714;
  --text: #f5f0e5;
  --accent: #ff4a2b;
  --font-display-cn: "Noto Serif SC", serif;
  --hero-num-font: var(--font-display-en);
  --hero-num-style: italic;
  /* ... */
}
```

章节代码只用 `var(--text)` / `var(--accent)` 和 primitive class（`.hero-num` / `.card` / `.rule`），**换主题 = 覆盖一个 `tokens.css` 文件**，代码一行不动。

**④ Provider-agnostic 音频流水线**

```
narrations.ts → extract-narrations.ts → audio-segments.json
                                              ↓
                                     synthesize-audio.sh
                                       ↓  source
                              tts-providers/<name>.sh
                           (三函数契约：tts_synthesize / tts_check / tts_install_help)
                                              ↓
                                   public/audio/<id>/<N>.mp3
```

这个可插拔架构的优雅之处：
- Runner 不绑定任何 TTS 后端
- 加新 provider = 写一个符合三函数契约的 `.sh` 文件
- 内置 2 个 provider (minimax + openai) + 5 个可粘贴片段
- 环境检查 (`tts_check`) 在启动时发现问题，不是合成到一半才报错

---

### 2.6 themes/ —— 可配置化资产

每个主题是一个独立目录，包含两个文件：

```
themes/midnight-press/
├── theme.json    # 元数据：名称、描述、mood、bestFor、preview色
└── tokens.css    # 约 35 个 CSS 自定义属性
```

#### `theme.json` 的设计意图

```json
{
  "id": "midnight-press",
  "nameZh": "暗色印刷",
  "descriptionZh": "暖色暗底 + 单一热橙强调色。电影感、终端气质、开发者审美。",
  "mood": ["dark", "cinematic", "terminal", "developer", "warm"],
  "bestFor": ["开发者教程", "AI / 工具评测", "极客向产品介绍", "技术 deep dive"],
  "preview": { "shell": "#0d0b09", "surface": "#1a1714", "text": "#f5f0e5", "accent": "#ff4a2b" }
}
```

- `bestFor` 字段让 agent 在 Checkpoint Plan 阶段能**智能推荐**主题（匹配用户的内容类型）
- `mood` 字段让章节 agent 能理解主题的**节奏气质**（慢主题不写快动画）
- `preview` 4 色让用户快速感知主题的视觉方向

#### tokens.css 的分层设计

```
调色板（11个）── 表面色4 + 文字4 + 线条1 + Accent3
字型家族（4个）── 中文显示 / 英文显示 / 正文 / 等宽
动效基线（3个）── base / slow / cinematic
设计签名（n个）── 圆角 / 分割线 / hero数字 / 阴影 / 装饰
```

`base.css` 为所有性格 token 提供默认值，主题只需覆盖自己想表达的部分。这是一个**约定优于配置**的典范。

---

### 2.7 scripts/ —— 自动化脚本

#### `scaffold.sh` 的设计

这个脚本做了几件聪明的事：
1. **一键创建完整项目**：`npm create vite` → 删 boilerplate → 拷模板 → 选主题 → 装依赖 → typecheck
2. **`--list-themes`**：动态扫描 `themes/` 目录，不需要硬编码主题清单
3. **输出"下一步"指引**：脚本跑完后打印一个详细的后续步骤清单
4. **`.theme` 标记文件**：记录项目从哪个主题起步的，方便追溯

---

## 3. 核心设计模式提炼

从 `web-video-presentation` 中提炼出以下可复用的设计模式：

### 模式 1：Checkpoint（硬中断点）

**问题**：AI agent 倾向于一路做到完，中间不跟人类确认，导致方向偏了要推倒重来。

**方案**：在关键决策点设置**硬性 Checkpoint**——agent 必须停、必须展示当前状态、必须等用户反馈后才能继续。

**实现**：
```markdown
## Checkpoint X —— xxx（硬节点）

### agent 此时要做的预备工作
1. 读XX文件
2. 生成XX总结

### 展示模板
```
结构化展示当前进度 + 需要用户决策的事项
```

收到反馈后：
- 情况A → agent做X
- 情况B → agent做Y
```

**本 Skill 中的三处 Checkpoint**：
- Checkpoint Plan：一次对齐稿子 / outline / 主题 / 素材 / 开发模式
- 第 1 章验收：强制 anchor，早发现问题早修
- Checkpoint Audio：是否进入音频合成

### 模式 2：Single Source of Truth（单一真相源）

**问题**：多个地方维护同一信息（如 step 数），必然会漂移。

**方案**：让一个数据源成为**唯一权威**，其他所有地方从它派生。

**实现**：`narrations.ts` 数组
- `narrations.length` = step 总数
- `narrations[i]` = 第 i 步的口播文本
- 章节代码里的 `if (step === N)` 最大 N + 1 = `narrations.length`
- `extract-narrations.ts` 扫它生成 `audio-segments.json`
- Auto 模式按它播放音频

### 模式 3：能力降级策略

**问题**：不同 AI 平台有不同的能力（有的能开 subagent，有的只能单线程），Skill 不能假设能力。

**方案**：为每个操作提供**三级降级路径**：
1. **Agent Teams**（最优但非必需）
2. **subAgent**（次优）
3. **自检**（兜底）

这个模式出现在：
- 硬性自检协议
- 开发模式选择（A 逐章 / B 顺序 / C 并行）

### 模式 4：单一入口 + 按需加载

**问题**：大 Skill 的知识分布在多份文件中，agent 要么全读（浪费上下文），要么漏读（降低质量）。

**方案**：
- **同一操作的知识合并到一个文件**（如 CHAPTER-CRAFT.md 包含 Part 0~8）
- **SKILL.md 提供"何时读什么"的速查表**
- 区分"每次都读"和"按需查"

### 模式 5：正反边界定义

**问题**：只说"做什么"不够，agent 容易越界或做多余的事。

**方案**：明确列出"必须做"和"绝对不要做"的边界。

**实例**：
- outline 必须写 step 内容 / 不写动画类型
- 颜色字体必须用 token / 字号间距可以硬编码
- 必须用 CSS 视觉演示 / 禁止整章纯文字

### 模式 6：渐进式复杂度

**问题**：一次性提供太多细节，agent 和用户都会 overwhelmed。

**方案**：
- **SKILL.md = 索引 + 骨架**（知道做什么、去哪里找细节）
- **references/ = 细节**（具体怎么做、判断标准）
- **templates/ = 最终产物**（可跑的代码）
- **examples/ = 参考但不是模板**

### 模式 7：可插拔架构

**问题**：固定的后端选择限制了用户的自由度。

**方案**：定义**最小接口契约**，让用户自由替换实现。

**实例**：TTS provider 的三函数契约
```bash
tts_synthesize <text> <out_path> [<voice>]  # 必需
tts_check                                     # 可选
tts_install_help                              # 可选
```

---

## 4. 构建你自己的 Skill：六步法

### 第 0 步：确定你的 Skill 适合什么类型

不是所有工作流都适合做成 Skill。适合的候选：

| 特征 | 说明 |
|---|---|
| **可重复** | 你做过 ≥ 3 次，每次步骤类似 |
| **有判断标准** | 你知道"做得好"和"做得差"的区别 |
| **有隐性知识** | 外人做同样的活，质量明显不如你 |
| **有可模板化的产出** | 最终产物有固定的结构/格式 |
| **需要人机协作** | 不是全自动，需要在关键节点确认 |

### 第 1 步：梳理你的工作流，画成 Phase 图

把你的工作流拆成**连续的 Phase + 中间的 Checkpoint**：

```
我来做这件事时的真实步骤是什么？

1. 先做什么？（识别输入）
2. 然后产出什么？（中间产物）
3. 在哪一步我会卡住、需要确认？（Checkpoint）
4. 确认后继续做什么？
5. 最终交付什么？
```

**原则**：
- Phase 是你**自己会一口气做完**的连续工作
- Checkpoint 是你**需要给别人看/确认**的节点
- 每个 Phase 有明确的**输入 → 处理 → 输出**

### 第 2 步：提取你的"隐性判断标准"，写成检查清单

这是最关键的一步。问问自己：

> "当我判断一个产出是'好'还是'差'时，我脑子里在检查什么？"

**方法**：
1. 找一个你之前做的**真实案例**
2. 回看你改了几次才满意
3. 每次改动的原因是什么？把它变成一条检查项
4. 把模糊的感觉（"看起来不舒服"）翻译成具体的判断（"字号小于 60px" / "纯文字超过 3 行"）

**输出**：一个**逐项可打勾**的检查清单（不是"注意质量"这种空话）。

### 第 3 步：设计"单一真相源"数据结构

找出你的工作流中**最核心的数据**，设计一个让它成为唯一权威的结构。

**方法**：
1. 列出所有"需要在多个地方保持一致"的信息
2. 选一个作为源头
3. 让其他所有地方从它派生

在 `web-video-presentation` 中，这个源头是 `narrations: string[]`。在你的 Skill 中，可能是一个配置文件、一个 schema、一个类型定义。

### 第 4 步：设计 Checkpoint 的用户界面

每个 Checkpoint 需要：

1. **前置工作**：agent 在停下来之前要准备好什么？
2. **展示内容**：用结构化格式呈现当前状态 + 需要决策的事项
3. **选项清单**：用户可能的选择有哪些？每个选择的后果是什么？
4. **响应行为**：每种选择下 agent 下一步做什么？

**原则**：一个 Checkpoint 对齐尽可能多的事（减少交互轮次），但不超出用户的认知负荷（一次 3~5 件事是合理的上限）。

### 第 5 步：准备模板、示例和可配置资产

**模板（templates/）**：
- 提取你之前做过的项目的**最小骨架**
- 删掉所有和具体项目相关的内容
- 保留结构、类型定义、核心逻辑
- 加上清晰的注释标记"在这里填你的内容"

**示例（examples/）**：
- 选 1~3 个最能展示模式的真实案例
- 标注"这是结构参考，不是抄袭模板"

**可配置资产（themes/ 或类似）**：
- 识别你的 Skill 中**可以变化但不影响核心流程**的部分
- 为它们定义接口（token / schema / config）
- 提供一组开箱即用的预设

### 第 6 步：编写 SKILL.md —— 把所有东西串起来

按这个骨架来写：

```markdown
---
name: <skill-name>
description: <一句话描述 + 适用场景>
---

# <Skill 标题>

## 适用场景
- ...

## 工作流总览
（ASCII 流程图 + 工作目录树）

## 硬性自检协议
（哪些产出 / 什么时候检查 / 怎么检查 / 铁律）

## 各阶段文件读取指南
（一张表：阶段 → 必读 → 按需查）

## Phase 1 —— ...
### 1.1 ...
### 1.2 ...

## Checkpoint A —— ...
### agent 预备工作
### 展示模板
### 收到反馈后

## Phase 2 —— ...
...

## 常见问题 / 反馈速查
```

---

## 5. 质量自检清单

写完 Skill 后，逐项核查：

### 结构完整性
- [ ] `manifest.json` 存在且包含 name / version / description / compat
- [ ] `SKILL.md` 包含完整工作流（Phase + Checkpoint）
- [ ] 每个 Phase 有明确的 输入 → 处理 → 输出
- [ ] 每个 Checkpoint 有 展示模板 + 响应行为

### 可执行性
- [ ] 每个"怎么做"都有具体的步骤（不是"你应该注意X"）
- [ ] 关键判断有量化标准（不是"质量好"而是"≥ 60%"）
- [ ] 禁止项有具体的反例描述（不是"不要做烂设计"而是"不要紫粉渐变"）
- [ ] 所有自检清单都是逐项可打勾的

### 容错性
- [ ] 有不依赖特定平台能力的降级路径
- [ ] 当用户缺少某些输入时的分支处理
- [ ] 常见错误有故障排查指南

### 人机协作
- [ ] Checkpoint 数量适中（通常 2~4 个）
- [ ] 每个 Checkpoint 对齐 3~5 件事
- [ ] 用户反馈后的 agent 行为有明确描述

### 模板质量
- [ ] 模板开箱可运行（不需要手动修 bug）
- [ ] 模板有清晰的"在这里填你的内容"标记
- [ ] 模板的接口（类型 / 注册方式）简单明确

---

## 6. 常见陷阱与反模式

### ❌ 陷阱 1：把 Skill 写成 Prompt

**症状**：SKILL.md 全是"你应该注意"、"要确保质量"这种原则性描述，没有具体步骤和判断标准。

**修正**：原则只是骨架，必须加上**可执行的步骤**和**可验证的标准**。告诉 agent **怎么做**，不只是**做什么**。

### ❌ 陷阱 2：一次性塞太多上下文

**症状**：SKILL.md 把 references/ 的内容全塞进去了，导致文件 5000+ 行，agent 打开就 overwhelmed。

**修正**：SKILL.md 只是**索引 + 骨架**。流程图 + 表格 + "何时读什么" > 大段文字。细节放到 references/，按阶段按需加载。

### ❌ 陷阱 3：Checkpoint 太多或太少

**症状**：每一步都要确认（用户烦）或从头到尾不确认（方向偏了推倒重来）。

**修正**：Checkpoint 设在**不可逆的决策点**和**高成本的执行阶段之前**。通常一个中等复杂度的 Skill 有 2~4 个 Checkpoint。

### ❌ 陷阱 4：模板太具体

**症状**：templates/ 里的代码和某个具体项目强绑定，用户要删 80% 才能用。

**修正**：模板应该是**最小骨架**——核心类型 + 核心逻辑 + 一个最简示例。其余的都是用户可以替换的。

### ❌ 陷阱 5：没有自检机制

**症状**：Skill 描述了大量"好"的标准，但没有强制 agent 在交付前检查。agent 倾向于"做完就汇报"。

**修正**：在 Skill 中明确写"**完工后必须走下面的自检清单，修复所有 fail 项后再汇报**"。把这变成流程的一部分，不是可选的建议。

### ❌ 陷阱 6：假设 agent 有特定能力

**症状**：Skill 里写了"用 subagent 并行做 X"，但用户的 agent 不支持 subagent。

**修正**：为关键操作提供**能力降级路径**。最优方案 → 次优方案 → 兜底方案。

---

## 总结

一个生产级 Skill 的构建，本质上是一次**知识工程**：

1. **将你的隐性经验显性化**为检查清单和判断标准
2. **将你的工作流结构化**为 Phase + Checkpoint
3. **将你的交付物模板化**为可复制的最小骨架
4. **将你的配置项契约化**为 theme / token / provider 接口
5. **将你的质量标准自动化**为强制自检协议

`web-video-presentation` 之所以效果出色，不是因为它代码写得多好，而是因为它的**方法论沉淀得足够深**——每一处 AI 可能走偏的地方，都有一份具体的指引在等着它。

开始构建你的第一个 Skill 时，建议从**你已经做过 10 次以上的那类任务**入手。那个任务的"肌肉记忆"，就是你的 Skill 最核心的知识资产。

---

> 本文档基于 `garden-skills/skills/web-video-presentation` v1.2.1 分析编写。
> 仓库地址：https://github.com/ConardLi/garden-skills
