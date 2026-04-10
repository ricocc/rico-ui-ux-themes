# Rico UI/UX Themes - 网站设计优化技能

中文 | [English](README-en.md)


一键优化网站的视觉设计与交互体验。支持 20 种内置主题、自定义主题生成、从任意网站逆向工程设计系统。

---

## 这个技能能做什么？

### 核心功能

1. **智能优化网页设计** - 分析现有代码，自动优化颜色、排版、间距、圆角、阴影、交互
2. **应用设计系统** - 将成熟的设计系统应用到你的项目中，保持视觉一致性
3. **从网站生成主题** - 输入任意网站 URL，自动提取其设计特征并生成可复用的主题文档
4. **自然语言调整** - 用中文描述需求，如"颜色太深了"、"圆角大一点"

### 适用场景

- 网站视觉设计不够专业，需要快速提升
- 想要借鉴成熟产品的设计风格
- 需要为不同项目应用统一的设计系统
- 从零开始设计，需要设计参考

---

## 安装方法

### 方法一：通过 npx 一键安装（推荐）

```bash
npx skills add https://github.com/ricocc/rico-ui-ux-themes.git
```

这是最简单的安装方式，会自动将技能安装到正确的目录。

### 方法二：通过 Git 克隆

```bash
git clone https://github.com/ricocc/rico-ui-ux-themes.git ~/.claude/skills/rico-ui-ux-themes
```

### 方法三：手动安装

1. 下载本项目的 ZIP 文件或克隆到本地
2. 将 `rico-ui-ux-themes` 文件夹复制到 Claude Code 的 skills 目录：
   - **macOS/Linux**: `~/.claude/skills/`
   - **Windows**: `%USERPROFILE%\.claude\skills\`
3. 确保文件夹结构如下：
   ```
   ~/.claude/skills/rico-ui-ux-themes/
   ├── SKILL.md       # 技能定义文件
   └── README.md      # 说明文档
   ```

### 验证安装

重启 Claude Code 或重新加载 skills 后，输入：

```
rico 有哪些主题
```

如果看到 20 个主题列表，说明安装成功。

---

## 触发方式

本技能支持两种触发模式：

**模式 1：显式命令（rico 前缀）**
```
rico 优化设计
rico 用 Claude 风格
rico 制作主题：stripe.com
rico 有哪些主题
```

**模式 2：自然语言**
```
优化这个网站的视觉设计
给这个页面应用 Airbnb 风格
从 apple.com 生成一个主题
```

---

## 优化流程

### 流程一：一键优化

```
用户：rico 帮我优化这个网站
    ↓
AI 读取代码
    ↓
8 维度分析：
  • 颜色（对比度、饱和度、品牌色使用）
  • 排版（字号、行高、字重、字体）
  • 间距（栅格系统、留白、紧凑度）
  • 圆角（大小一致性、风格统一）
  • 阴影（权重、一致性、意义）
  • 交互（按钮/链接状态、动效、反馈）
  • 图标（一致性、语义用途、可访问性）
  • 渐变（品牌契合度、可读性、层级影响）
    ↓
输出优化后的代码 + 设计决策说明
```

### 流程二：应用特定风格

```
用户：rico 用 Claude 风格优化这个页面
    ↓
加载主题文件（references/design-md/claude/DESIGN.md）
    ↓
分析当前代码与主题的差异
    ↓
输出符合主题风格的优化代码
```

### 流程三：从网站生成主题

```
用户：rico 制作主题：duolingo.com
    ↓
获取目标页面内容
    ↓
视觉逆向工程：
  • 提取颜色系统
  • 分析排版规范
  • 识别间距规律
  • 解析组件设计
    ↓
    生成标准化 DESIGN.md（9 个固定章节）
    ↓
保存到 references/design-md/duolingo/DESIGN.md
    ↓
展示预览，等待确认
    ↓
用户确认后询问是否应用到项目
```

---

## 支持的技术栈

自动识别并适配：

| 技术栈 | 支持程度 | 特殊处理 |
|--------|----------|----------|
| React | ✅ 完整 | JSX、styled-components、CSS Modules |
| Vue | ✅ 完整 | Vue SFC、scoped styles |
| Angular | ✅ 完整 | 组件样式、全局样式 |
| 小程序 | ✅ 完整 | rpx、自定义组件 |
| HTML/CSS | ✅ 完整 | 原生 CSS、CSS 变量 |
| Sass/SCSS | ✅ 完整 | 变量、mixins、嵌套 |
| Tailwind | ✅ 完整 | 主题配置、自定义类 |
| Next.js | ✅ 完整 | CSS Modules、Tailwind |

---

## 内置主题（20 种）

### 按场景分类

**开发者工具** - Claude、Minimal Blue、Marketplace Dark、SaaS Dark、Agent Dark

**企业商务** - Professional Blue、Trust Finance、Dashboard Clean

**创意设计** - Retro Vibrant、Creative Gallery、Neo-Brutalist、Creative Vitality

**音频音乐** - Radio Static、Record Club、Spotify

**电商零售** - Vibrant Commerce

**知名品牌** - Airbnb、Linear、Notion、Duolingo

### 查看主题详情

```
rico 有哪些主题          # 列出所有主题
rico 看看 Claude 主题    # 查看某个主题的详细信息
```

---

## 使用示例

### 示例 1：快速优化

```
用户：rico 帮我优化这个登录页

AI：我分析了你的代码，发现以下问题：
    1. 主按钮颜色对比度不足（2.1:1，建议 4.5:1）
    2. 输入框圆角不一致（4px vs 8px）
    3. 表单间距过小，视觉拥挤
    4. 缺少 hover/focus 状态反馈

    优化方案：
    [输出优化后的代码]
```

### 示例 2：应用风格

```
用户：rico 用 Linear 风格设计这个仪表盘

AI：Linear 风格特点：
    • 深色背景 + 精致的微妙渐变
    • 小圆角（4-6px）专业感
    • 紧凑布局，信息密度高
    • 快速动效（100-150ms）

    应用这些特征到你的仪表盘：
    [输出优化后的代码]
```

### 示例 3：生成主题

```
用户：rico 制作主题：stripe.com

AI：正在分析 Stripe 的设计特征...

    提取到的设计系统：
    • 主色：#0052CC（信任蓝）
    • 圆角：8px（专业但友好）
    • 间距：8px 栅格系统
    • 动效：150-200ms ease-out

    生成主题文件：references/design-md/trust-finance/DESIGN.md

    确认这个主题吗？确认后可以应用到你的项目。
```

### 示例 4：自然语言调整

```
用户：rico 优化这个页面
AI：[输出优化代码]

用户：颜色太深了
AI：好的，我将背景色从 #0D1117 调整为 #161B22，提高可读性
    [输出调整后的代码]

用户：圆角再大一点
AI：将按钮圆角从 6px 增加到 10px，卡片圆角从 8px 增加到 12px
    [输出调整后的代码]
```

---

## 主题文件结构

内置主题以 DESIGN.md 作为唯一主题源：

- `references/design-md/<theme-name>/DESIGN.md`

每个文件固定为 9 个章节：

1. Visual Theme & Atmosphere
2. Color Palette & Roles
3. Typography Rules
4. Component Stylings
5. Layout Principles
6. Depth & Elevation
7. Do's and Don'ts
8. Responsive Behavior
9. Agent Prompt Guide

## 参考与致谢

本项目在整理 DESIGN.md 方法时，参考并借鉴了 `awesome-design-md` 的部分公开设计文档结构与表达方式（用于学习与二次整理）。

- 仓库地址：`https://github.com/VoltAgent/awesome-design-md`

---

## 文件目录

``` 
rico-ui-ux-themes/
├── SKILL.md              # 技能核心定义
├── README.md             # 本文档
├── README-en.md          # 英文文档
└── references/
    ├── design-md/        # 主题唯一来源（DESIGN.md）
    │   ├── claude/DESIGN.md
    │   └── ...
    ├── docs/             # 设计参考文档
    │   ├── color.md      # 颜色设计指南
    │   ├── typography.md # 排版设计指南
    │   └── ...

```

---

## 常见问题

### 优化后代码可以直接使用吗？

是的，输出的代码包含完整的 CSS 变量、组件样式、响应式设计和无障碍支持（WCAG 2.1 AA），可以直接应用到项目中。

### 生成的主题可以分享吗？

可以，主题文件保存在 `references/design-md/<theme>/DESIGN.md`，是标准 Markdown 文档，可以分享给团队成员或在项目中复用。

### 支持修改已有的主题吗？

支持，生成主题后可以用自然语言调整，如"颜色太深了调浅一点"、"圆角改成 12px"。

### 如何选择合适的主题？

根据你的产品类型：
- 开发者工具 → Claude、Minimal Blue、Marketplace Dark
- 企业 SaaS → Professional Blue、Trust Finance
- 创意品牌 → Retro Vibrant、Neo-Brutalist
- 音频产品 → Radio Static、Spotify

---



- **维护者**：[推特@ricouii](https://x.com/ricouii)

- **博客**：[ricoui.com](https://ricoui.com)

- **微信公众号**: Rico的设计漫想

<p align="left">
  <img src="https://ricoui.com/assets/about/wx.png" alt="WeChat QR" width="600">
</p>
