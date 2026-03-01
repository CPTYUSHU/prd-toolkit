# PRD Toolkit

> 从零散材料到可交互原型 — 两个 Claude Code Skills，覆盖 PRD 全流程

产品经理的日常：邮件、会议记录、口头需求散落各处，整理成 PRD 要 2-3 天，做成原型再加一周。这个工具包把整个流程压缩到几分钟。

```
邮件 + 会议记录 + 口头描述
        ↓
   ┌─────────┐
   │prd-sprint│  → Markdown PRD + 精美 HTML PRD
   └─────────┘
        ↓
 ┌──────────────┐
 │prd-prototype │  → 可交互 HTML 原型（浏览器双击即用）
 └──────────────┘
        ↓
   合并版（PRD + 原型 Tab 切换）
```

## 包含两个 Skill

### prd-sprint — 写 PRD

把零散输入变成完整 PRD。扫描你的材料，告诉你哪些信息够了、哪些还缺，精准追问后生成 Markdown + HTML 双格式。

```
📥 3 份原始材料（856 字）  →  📤 PRD 344 行 / 6 用户故事 / 3 流程图 / 20 验收标准
⏱️ 4 分 12 秒
```

**核心能力**：
- 材料扫描 → 信息覆盖分析（✅ 已有 / ⚠️ 模糊 / ❌ 缺失）
- 最多追问 1 轮 3 个问题，带选项降低回答成本
- 输出：10 章节 PRD + Mermaid 流程图 + 交互规格 + 验收标准
- HTML 版：左侧导航、滚动高亮、优先级彩色标签、响应式
- 编辑模式：说"改一下PRD"，只改受影响章节，自动分析对原型的影响
- 快速模式：材料完整时跳过追问直接生成

**触发词**："写PRD" / "PRD Sprint" / "生成需求文档" / "帮我整理PRD"

[详细文档 →](prd-sprint/SKILL.md)

---

### prd-prototype — 做原型

把 PRD 变成可点击的 HTML 原型。浏览器双击即用，不需要 Figma、不需要设计师。

```
📄 5 个页面说明  →  🎨 5 个可浏览页面 / 18 个可点击交互 / 11 个功能标注
保真度：高保真 · 布局：手机框架 + 管理后台
```

**核心能力**：
- 三种保真度：线框（黑白灰）/ 中保真（品牌色+图标）/ 高保真（接近最终产品）
- 根据产品类型自动匹配视觉调性（金融→Luxury / 社交→Pastel / 工具→Minimal）
- 自动适配布局：手机框架 / 管理后台 / 落地页 / 混合型
- 左侧流程导航侧边栏 + 功能标注系统（可开关）
- 真实感中文数据、SVG 图表、多状态分布
- Anti-AI-Aesthetic 设计标准：禁止紫色渐变、豆腐块布局、千篇一律

**触发词**："生成原型" / "做原型" / "prototype" / "PRD 转原型"

[详细文档 →](prd-prototype/SKILL.md)

## 安装

**前提**：已安装 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)

```bash
# 克隆仓库
git clone https://github.com/CPTYUSHU/prd-toolkit.git

# 复制两个 skill 到 Claude Code skills 目录
cp -r prd-toolkit/prd-sprint ~/.claude/skills/prd-sprint
cp -r prd-toolkit/prd-prototype ~/.claude/skills/prd-prototype

# 重启 Claude Code 即可使用
```

只想装其中一个也可以，它们能独立工作。搭配使用效果更好。

## 使用示例

### 完整流程：从零到原型

```
# Step 1: 写 PRD
帮我写个PRD。我们要给 App 加微信登录和抖音登录。
技术栈是 Java + React Native。[粘贴需求材料]

# Step 2: 生成原型（PRD 完成后 AI 会给出这条指令）
基于 /path/to/微信抖音快速登录-PRD.md 生成高保真原型

# Step 3: 修改 PRD（后续迭代）
更新PRD，加一个 Apple ID 登录
```

### 只写 PRD

```
快速写个PRD：[粘贴所有材料]
```

### 只做原型

```
基于 /path/to/existing-PRD.md 生成中保真原型
```

## 两个 Skill 的协作机制

### 视觉一致性

PRD HTML 和原型通过 CSS 变量保持外围视觉一致，切换 Tab 时零跳跃：

| CSS 变量 | 用途 | PRD 定义 → 原型读取 |
|----------|------|---------------------|
| `--color-bg` | 页面背景 | `#fafaf9` |
| `--color-surface` | 面板背景 | `#ffffff` |
| `--color-text` | 主文字色 | `#1c1917` |
| `--color-border` | 边框色 | `#e7e5e4` |
| `--color-accent` | 强调色 | `#2563eb` |

### iframe 嵌入

合并版通过 iframe 嵌入 PRD 和原型。两个页面都内置自检测逻辑，在 iframe 中自动隐藏内层 topbar，兼容 `file://` 协议。

### 编辑联动

PRD 更新后，prd-sprint 会自动检测原型文件是否存在，输出影响分析并给出重新生成原型的指令。

## 文件结构

```
prd-toolkit/
├── README.md
├── prd-sprint/
│   ├── SKILL.md                  # PRD 生成 skill
│   └── references/
│       └── prd-template.md       # PRD 模板 & 写作规范
└── prd-prototype/
    └── SKILL.md                  # 原型生成 skill
```

## FAQ

**Q: 需要什么版本的 Claude Code？**
任何支持 Skills 的版本。

**Q: 可以只装一个吗？**
可以。prd-sprint 独立生成 PRD，prd-prototype 独立生成原型（需要提供 PRD 文件）。

**Q: 生成的文件能离线用吗？**
基本能。HTML 依赖 Google Fonts 和 Mermaid/Lucide CDN（离线时 fallback 系统字体，图标可能不显示），核心功能不受影响。

**Q: 可以自定义 PRD 模板吗？**
可以，修改 `prd-sprint/references/prd-template.md`。

**Q: 原型最多支持几个页面？**
建议 8 个以内。超过 8 页时会提示分批生成。

## License

MIT
