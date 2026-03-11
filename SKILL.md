---
name: rico-ui-ux-themes
description: |
 UI/UX design optimization toolkit with 20 built-in themes and custom theme generation.
  Applies design systems with color, typography, spacing optimization for any tech stack.
  Use when user says "rico optimize", "rico 优化设计", "rico use style", "rico 用风格", 
  or asks to optimize website design/优化网站设计, apply a theme/应用主题, generate themes/生成主题.

license: MIT
metadata:
  author: RicoUI (@ricouii)
  version: 1.0.0
  user-invocable: true
---

# Triggers

This skill supports two trigger modes:

**Mode 1: Explicit Command (rico prefix)**
- rico optimize design / rico 优化设计
- rico use [theme] style / rico 用 [主题] 风格
- rico create theme: [url] / rico 制作主题：[url]
- rico list themes / rico 有哪些主题

**Mode 2: Natural Language**
- "Optimize this website's visual design"
- "Apply Airbnb style to this page"
- "Generate a theme from stripe.com"

If command ambiguous, respond with help message listing examples.

# Examples

- rico optimize this website / rico 优化这个网站
- rico use Claude style / rico 用 Claude 风格
- rico create theme: duolingo.com / rico 制作主题：duolingo.com
- rico list themes / rico 有哪些主题
- Optimize my page design / 优化我的页面设计
- create theme for this project



# Core Instructions

1. **For optimization**: Analyze provided website or UI code, apply selected theme, and output adjusted CSS/JS/React/Vue code with proper design system implementation.

2. **For theme creation**: Use visual reverse engineering via webReader tool on provided URL to analyze design patterns, extract color schemes, typography, spacing, and generate complete 14-chapter theme documentation saved to `references/styles/[theme-name].md`.

3. **For theme application**: Load theme from `references/styles/`, analyze current code against design principles, perform 6-dimension check (color, typography, spacing, border-radius, shadow, interaction), and generate optimized code with CSS variables and component styles.

4. **Natural language adjustments**: Handle requests like "make it more vibrant" by modifying color saturation, "increase rounded corners" by adjusting border-radius values, or "add more whitespace" by updating spacing system.

5. **Provide explanations**: Always explain key design decisions and "why" behind changes to help users understand the design system.

---

## Quick Start

### First Time Use

#### 1. Choose a Theme

```
rico 用 Claude 风格 / rico use Claude style
rico 看看有哪些主题 / rico list themes
```

#### 2. Optimize a Page

```
rico 帮我优化这个网站 / rico optimize this website
rico 优化我的首页 / rico optimize my homepage
```

#### 3. Generate Custom Theme

```
rico 制作主题：stripe.com / rico create theme: stripe.com
rico 参考 apple.com 做主题 / rico create theme from: apple.com
```

### Example Conversations

#### User: rico 用 Airbnb 风格优化我的首页 / rico use Airbnb style for my homepage

**AI Response:**

Understood, I'll apply these Airbnb style characteristics:

- Warm coral red primary color (#FF5A5F)
- Large rounded corners (8-12px)
- Generous whitespace, highlight images
- Restrained brand color usage (≤ 10%)

[Reading code and generating optimized code...]

#### User: rico 看看 Trust Finance 主题 / rico show Trust Finance theme

**AI Response:**

**Trust Finance Style**
- Position: Fintech, Banking, B2B
- Primary: Deep Blue #0052CC (secure & trustworthy)
- Secondary: Gold #FFAB00 (wealth & success)
- Features: Small border-radius 6-8px (professional), restrained animations, generous whitespace

Best for: Banking, payments, insurance, enterprise services

---

## Unified Prefix

All commands MUST use the `rico` prefix to trigger this skill.

### Supported Actions (Chinese / English)

**1. One-Click Optimization**
```
rico 帮我优化这个网站
rico optimize this website
rico 让页面更好看
rico improve this page design
rico 优化设计
rico optimize design
rico 优化我的页面
rico optimize my page
```

**2. Style Selection**
```
rico 用 [主题名] 风格
rico use [theme-name] style
rico 用 Claude 风格优化
rico optimize with Claude style
```

**3. Theme Generation**
```
rico 制作主题：[URL]
rico create theme: [URL]
rico 参考 [URL] 做主题
rico create theme from: [URL]
```

**4. Theme Application**
```
rico 用这个主题优化
rico apply this theme
rico 用 Minimal Blue 风格设计
rico design with Minimal Blue style
```

**5. Theme Management**
```
rico 有哪些主题
rico list themes
rico 看看 [主题名] 主题
rico show [theme-name] theme
rico 删除 [主题名] 主题
rico delete [theme-name] theme
```

---

## Built-in Themes (20 Themes)

### Developer Tools Class

| Theme Name | File | Description | Best For |
|------------|------|-------------|----------|
| **Claude** | `claude.md` | Warm white + ocher orange, rational & warm | AI products, dev tools, tech docs |
| **Minimal Blue** | `minimal-blue.md` | Dark BG + blue accent, minimal & professional | Code editors, AI assistants, dev tools |
| **Marketplace Dark** | `marketplace-dark.md` | Dark theme + code aesthetics | Dev marketplaces, tech resources, open source directories |
| **SaaS Dark** | `saas-dark.md` | Monitoring dark theme, real-time status | DevOps, monitoring, observability platforms |
| **Agent Dark** | `agent-dark.md` | Deep black + vibrant purple, artistic | AI agents, creative studios, experimental projects |

### Business & Enterprise Class

| Theme Name | File | Description | Best For |
|------------|------|-------------|----------|
| **Professional Blue** | `professional-blue.md` | Stable blue + clear hierarchy | SaaS, B2B, enterprise apps, analytics |
| **Trust Finance** | `trust-finance.md` | Deep blue + gold, secure & professional | Fintech, banking, B2B, insurance |
| **Dashboard Clean** | `dashboard-clean.md` | Clean admin, data-focused | Enterprise dashboards, admin panels, B2B platforms |

### Creative Design Class

| Theme Name | File | Description | Best For |
|------------|------|-------------|----------|
| **Retro Vibrant** | `retro-vibrant.md` | High saturation + bold visual | Coffee brands, fashion, indie music, art exhibitions |
| **Creative Gallery** | `creative-gallery.md` | Image grid + visual first | Design resources, inspiration galleries, portfolios |
| **Neo-Brutalist** | `neo-brutalist.md` | Bold borders + solid shadows | Creative agencies, fashion brands, indie games |
| **Creative Vitality** | `creative-vitality.md` | Vibrant orange + gradients, dynamic | Creative studios, art products, design agencies |

### Media & Culture Class

| Theme Name | File | Description | Best For |
|------------|------|-------------|----------|
| **Radio Static** | `radio-static.md` | B&W dominant + TV static | Community radio, podcasts, audio blogs |
| **Record Club** | `record-club.md` | Vinyl aesthetic + warm earth tones | Record stores, music platforms, vinyl communities |

### Commerce Class

| Theme Name | File | Description | Best For |
|------------|------|-------------|----------|
| **Vibrant Commerce** | `vibrant-commerce.md` | Orange-red + yellow, action-oriented | E-commerce, retail, shopping, flash sales |

### Brand Style Class

| Theme Name | File | Description | Best For |
|------------|------|-------------|----------|
| **Airbnb** | `airbnb.md` | Warm coral + generous whitespace | Travel, hospitality, sharing economy |
| **Linear** | `linear.md` | Sleek dark + refined interactions | Productivity tools, SaaS apps |
| **Notion** | `notion.md` | Clean minimal + content-focused | Knowledge management, documentation |
| **Duolingo** | `duolingo.md` | Playful bright + gamified elements | Education, language learning, gamification |
| **Spotify** | `spotify.md` | Dark theme + vibrant green accent | Music streaming, media apps |

---

## Theme Generation Workflow

```
User Input: rico 制作主题：[URL]
    ↓
┌─────────────────────────────────────────┐
│  1. Fetch target page (webReader tool)   │
│  2. Visual reverse engineering           │
│  3. Generate design system doc           │
│  4. Save to references/styles/[name].md  │
│  5. Show preview, await confirmation    │
│  6. Ask if apply to project              │
└─────────────────────────────────────────┘
```

### Generated Theme Structure (14 Chapters)

Every generated theme includes:

1. **Design Philosophy** (设计核心理念)
   - Brand concept / Design philosophy
   - Core keywords (3-5)
   - Why this design?

2. **Color System + Usage Guidelines** (颜色系统 + 使用原则)
   - Primary, background, text, accent colors
   - When to use each color
   - Usage proportion rules
   - Common mistakes

3. **Interaction Philosophy** (交互理念)
   - Animation principles
   - Feedback mechanisms
   - Transition timing

4. **Layout Principles** (布局原则)
   - Spacing strategy (grid system)
   - Whitespace principles
   - Content max-width

5. **Component Design Decisions** (组件设计决策)
   - Why this height/radius/color?
   - Design rationale

6. **Application Scenarios** (应用场景)
   - Suitable project types
   - Adjustments for different scenarios

7. **Common Mistakes** (避免的误区)
   - 5+ common errors
   - Negative checklist

Plus 7 more chapters covering typography, spacing, shadows, components, animations, and use cases.

---

## Theme Application Workflow

```
User Input: rico 用 [主题] 风格优化
    ↓
┌─────────────────────────────────────────┐
│  1. Load theme from references/styles/    │
│  2. Analyze current code                 │
│  3. 6-dimension check:                   │
│     - Color / Typography / Spacing       │
│     - Border-radius / Shadow / Interaction │
│  4. Generate optimized code              │
│  5. Explain key changes                  │
└─────────────────────────────────────────┘
```

### Analysis Dimensions (6-Dimension Check)

AI checks these design dimensions:

1. **Color** - Contrast, saturation, brand color usage
2. **Typography** - Font size, line-height, weight, font family
3. **Spacing** - Grid system, whitespace, compactness
4. **Border Radius** - Size consistency, style unity
5. **Shadow** - Weight, consistency, meaningful
6. **Interaction** - Button/link states, animations, feedback

---

## Design Reference Files

Located in `references/docs/`:

- **color.md** - Color design reference
- **component.md** - Component design reference
- **layout.md** - Layout design reference
- **motion.md** - Animation design reference
- **polish.md** - Design audit reference
- **themes-guide.md** - Theme generation prompt template
- **typography.md** - Typography design reference

---

## Theme File Structure

```
references/styles/
├── claude.md              # Built-in - Claude style
├── minimal-blue.md        # Built-in - Minimal Blue
├── marketplace-dark.md    # Built-in - Marketplace Dark
├── saas-dark.md           # Built-in - SaaS Dark
├── agent-dark.md          # Built-in - Agent Dark
├── professional-blue.md   # Built-in - Professional Blue
├── trust-finance.md       # Built-in - Trust Finance
├── dashboard-clean.md     # Built-in - Dashboard Clean
├── retro-vibrant.md       # Built-in - Retro Vibrant
├── creative-gallery.md    # Built-in - Creative Gallery
├── neo-brutalist.md       # Built-in - Neo-Brutalist
├── creative-vitality.md   # Built-in - Creative Vitality
├── radio-static.md        # Built-in - Radio Static
├── record-club.md         # Built-in - Record Club
├── vibrant-commerce.md    # Built-in - Vibrant Commerce
├── airbnb.md              # Built-in - Airbnb style
├── linear.md              # Built-in - Linear style
├── notion.md              # Built-in - Notion style
├── duolingo.md            # Built-in - Duolingo style
├── spotify.md             # Built-in - Spotify style
└── [user-generated].md    # Custom themes
```

---

## Complete Example Conversation

### Scenario: Generating and Applying a Theme

#### User: rico 制作主题：stripe.com

**AI Response:**

[Fetching stripe.com via webReader...]

Analyzing Stripe's visual design...
- Deep blue primary (#0052CC) conveying trust
- Clean gradients for depth
- 8px border-radius (professional but friendly)
- Generous whitespace for readability
- Fast animations (100-150ms)

Generating theme file...

**Preview: Trust Finance Style**
- Position: Fintech, Banking, B2B
- Primary: #0052CC (blue - secure & trustworthy)
- Secondary: #FFAB00 (gold - wealth & success)
- Border-radius: 6-8px
- Animations: 150-200ms
- Spacing: 8px grid, generous whitespace

✅ Saved to: `references/styles/trust-finance.md`

确认这个主题吗？/ Confirm this theme?

#### User: 确认

**AI Response:**

✅ Theme confirmed!

需要应用到项目吗？/ Apply to project?

#### User: 应用到我的登录页 / Apply to my login page

**AI Response:**

[Reading login page code...]

Applying Trust Finance style to your login page:

**Key Changes:**
1. Primary button color: #0052CC (deep blue)
2. Border radius: 6px (from 4px)
3. Button height: 44px (touch-friendly)
4. Box shadow: 0 2px 8px rgba(0,0,0,0.12) (subtle)
5. Typography: Inter font family
6. Animations: 150ms ease-out

[Generating optimized code...]

---

## Bilingual Support

This skill supports both Chinese and English commands seamlessly.

### Chinese Examples (中文示例)

```
rico 用 Claude 风格优化这个页面
rico 制作主题：stripe.com
rico 看看有哪些主题
rico 优化我的登录页
```

### English Examples (英文示例)

```
rico optimize this page with Claude style
rico create theme: stripe.com
rico list all themes
rico optimize my login page
```

Both language inputs will trigger the same functionality.

---

## Theme Naming Convention

All themes follow **"Style + Color/Feature"** naming:

**Developer Tools:**
- Minimal Blue（极简蓝）
- Marketplace Dark（市场深色）
- SaaS Dark（SaaS 深色）
- Agent Dark（智能体深色）

**Business & Enterprise:**
- Professional Blue（专业蓝）
- Trust Finance（信任金融）
- Dashboard Clean（清爽仪表盘）

**Creative Design:**
- Retro Vibrant（复古鲜艳）
- Creative Gallery（创意画廊）
- Neo-Brutalist（新粗野主义）
- Creative Vitality（创意活力）

**Media & Culture:**
- Radio Static（广播噪点）
- Record Club（唱片俱乐部）

**Commerce:**
- Vibrant Commerce（活力电商）

**Brand Styles:**
- Airbnb、Linear、Notion、Duolingo、Spotify

This naming convention helps users quickly understand each theme's core characteristics and applicable scenarios.

---

## Technical Stack Support

Automatically adapts to: React, Vue, Angular, Mini Programs, Pure HTML, Sass/SCSS, Tailwind, Next.js

| Tech Stack | Support | Special Handling |
|------------|---------|-----------------|
| **React** | ✅ Full | JSX, styled-components, CSS Modules |
| **Vue** | ✅ Full | Vue SFC, scoped styles |
| **Angular** | ✅ Full | Component styles, global styles |
| **Mini Programs** | ✅ Full | rpx, custom components |
| **HTML/CSS** | ✅ Full | Native CSS, CSS variables |
| **Sass/SCSS** | ✅ Full | Variables, mixins, nesting |
| **Tailwind** | ✅ Full | Theme config, custom classes |
| **Next.js** | ✅ Full | CSS Modules, Tailwind |

Auto-detects tech stack and generates appropriate code format.

---

## Best Practices

### Choosing the Right Theme

1. **Developer Tools** → Claude, Minimal Blue, Marketplace Dark, SaaS Dark
2. **AI Agents & Creative Studios** → Agent Dark, Creative Vitality
3. **Enterprise Apps** → Professional Blue, Trust Finance, Dashboard Clean
4. **Creative Brands** → Retro Vibrant, Creative Gallery, Neo-Brutalist
5. **Audio & Music** → Radio Static, Record Club, Spotify
6. **E-commerce** → Vibrant Commerce
7. **Brand Style** → Airbnb, Linear, Notion, Duolingo

### Combining Themes

Reference multiple themes' design elements:

```
rico use Minimal Blue colors + Neo-Brutalist borders
```

### Fine-tuning Themes

Adjust after generation:

```
rico create theme: example.com
User: Colors too dark
AI: Adjusting lighter...

User: Larger border-radius
AI: Increasing to 12px...
```

---

## Output Format

Optimized code includes:

1. **CSS Variables** - Complete color, spacing, typography system
2. **Component Styles** - Button, input, card, navigation styles
3. **Responsive Design** - Mobile, tablet, desktop breakpoints
4. **Accessibility** - WCAG 2.1 AA compliant
5. **Code Comments** - Explanation of key design decisions

---

## Integration with AI Tools

This skill integrates with:
- **webReader tool** - Fetch target pages for theme generation
- **Read tool** - Read existing code files
- **Write/Edit tools** - Generate optimized code
- **Bash tool** - Execute file operations

---

## File Management

### Theme Storage Location

All themes are stored in: `references/styles/[theme-name].md`

### User-Generated Themes

Custom themes are automatically saved and can be:
- Listed via: `rico list themes`
- Viewed via: `rico show [theme-name] theme`
- Applied via: `rico use [theme-name] style`
- Deleted via: `rico delete [theme-name] theme`
