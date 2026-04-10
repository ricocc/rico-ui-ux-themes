# Design System Inspired by Retro Vibrant Style

## 1. Visual Theme & Atmosphere

### Brand Philosophy

**"Bold & Unapologetic"**

Retro Vibrant design philosophy creates a retro style for brands seeking personality and attitude. Through high saturation colors, bold visual elements, and strong contrast, it conveys an uncompromising, non-conformist brand attitude.

### Design Philosophy

1. **Retro Aesthetic - Nostalgia Meets Innovation**
   - 80s-90s visual language
   - TV static, glitch art effects
   - Traditional elements collide with modern design

2. **Strong Contrast - Visual Impact**
   - High saturation color clashes
   - Bold, large typography
   - Uncompromising visual intensity

3. **Repetition & Rhythm - Emphasize Memory**
   - Key information repeated
   - Strong visual rhythm
   - Reinforce brand memory

4. **Personality Expression - Rebellious Tradition**
   - Breaks conventional layouts
   - Experimental visual elements
   - Imperfect aesthetic attitude

### Core Keywords

- Bold
- Retro
- Vibrant
- Unconventional
- Energetic

---

---

Retro Vibrant style is designed for brands seeking personality and attitude, such as coffee brands, trendy fashion, indie music, and art exhibitions. Characterized by high saturation colors, bold visual elements, and retro effects, it conveys strong attitude and personality.

---

---

## 2. Color Palette & Roles

### Brand Color

```css
/* Retro Vibrant Vivid Orange-Red - Brand Primary Color */
--color-primary: #FF4500;
--color-primary-hover: #FF6347;
--color-primary-light: #FF7F50;
--color-primary-lighter: #FFF0EB;
```

#### Usage Guidelines

**When to Use:**

- CTA buttons (Buy, Book)
- Key information emphasis
- Brand identity and taglines
- Promotions and event information

**Avoid Using:**

- Large area backgrounds (too stimulating)
- Content requiring long reading
- Supporting information

**Usage Principle:** About 10-15% of page area

**Why Orange-Red?**
- Psychology: Represents vitality, passion, energy
- Visual effect: Extremely strong visual impact
- Industry characteristic: Common color for food, coffee, trendy brands
- Retro feel: Common color in 80s-90s design

### Background Colors

```css
/* Main background - Pure white or light cream */
--color-bg: #FFFFFF;
--color-bg-secondary: #FFF8F0;
--color-bg-tertiary: #FFFBF7;
--color-bg-elevated: #FFFFFF;

/* Dark mode (optional) */
--color-bg-dark: #1A1A1A;
--color-bg-secondary-dark: #2D2D2D;
```

### Text Colors

```css
/* Light background mode */
--color-text: #1A1A1A;
--color-text-secondary: #4A4A4A;
--color-text-tertiary: #7A7A7A;
--color-text-disabled: #A0A0A0;

/* Dark background mode */
--color-text-dark: #FFFFFF;
--color-text-secondary-dark: #E0E0E0;
--color-text-tertiary-dark: #B0B0B0;
```

### Border Colors

```css
/* High contrast borders */
--color-border: #1A1A1A;
--color-border-light: #4A4A4A;
--color-border-focus: #FF4500;
```

### Accent Colors

```css
/* Retro Vibrant Signature Accents */
--color-accent-yellow: #FFD700;    /* Yellow - Warning/Attention */
--color-accent-green: #32CD32;     /* Green - Success/Confirm */
--color-accent-blue: #4169E1;      /* Blue - Info/Links */
--color-accent-purple: #9400D3;    /* Purple - Creative/Special */
--color-accent-pink: #FF1493;      /* Pink - Trendy/Youth */
```

#### Functional Color Guidelines

- Success: Green #32CD32
- Warning: Yellow #FFD700
- Error: Red #FF0000
- Info: Blue #4169E1
- Special recommendation: Pink #FF1493

---

---

## 3. Typography Rules

```css
--font-size-xs: 12px;
--font-size-sm: 14px;
--font-size-base: 16px;
--font-size-md: 18px;
--font-size-lg: 20px;
--font-size-xl: 24px;
--font-size-2xl: 32px;
--font-size-3xl: 48px;
--font-size-4xl: 64px;
```

### Font Weights

```css
--font-weight-normal: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--font-weight-black: 900;
```

### Font Family

```css
/* Retro style fonts */
--font-family: 'Inter', 'Helvetica Neue', Arial, sans-serif;
--font-family-display: 'Impact', 'Arial Black', sans-serif;
--font-family-mono: 'Courier New', 'Fira Code', monospace;
```

---

---

## 4. Component Stylings

### Buttons

#### Why 40-48px Height?

- Prominent and easy to click
- Suitable for large text
- Matches retro style's bold feel

#### Why 0-2px Border Radius?

- Retro style commonly uses square corners or small radius
- More rugged, more attitude
- Distinguishes from modern products' rounded feel

#### Why High Contrast Design?

- Reinforces visual impact
- Matches retro aesthetics
- Improves recognizability

### Headings

#### Why Large Font Size?

- Retro style emphasizes visual impact
- Large headings have more attitude
- Suitable for brand display

#### Why Bold Font Weight?

- Reinforces visual intensity
- Improves readability
- Matches bold aesthetics

### Cards

#### Why Thick Borders?

- Reinforces outline feel
- Matches retro aesthetics
- Distinguishes from modern lightweight design

#### Why Strong Shadows?

- Creates depth
- Adds visual layers
- Retro poster style

---

---

### Buttons

```css
.btn {
  height: 44px;
  padding: 0 20px;
  font-size: 16px;
  font-weight: 600;
  border-radius: 2px;
  transition: all 0.1s ease-out;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.btn-primary {
  background: #FF4500;
  color: white;
  border: 2px solid #1A1A1A;
  box-shadow: 4px 4px 0 #1A1A1A;
}

.btn-primary:hover {
  background: #FF6347;
  box-shadow: 2px 2px 0 #1A1A1A;
  transform: translate(2px, 2px);
}

.btn-secondary {
  background: white;
  color: #1A1A1A;
  border: 2px solid #1A1A1A;
}

.btn-ghost {
  background: transparent;
  color: #FF4500;
  border: none;
  text-decoration: underline;
}
```

### Inputs

```css
.input {
  height: 44px;
  padding: 0 12px;
  font-size: 16px;
  border: 2px solid #1A1A1A;
  border-radius: 2px;
  background: white;
  color: #1A1A1A;
  font-weight: 500;
}

.input:focus {
  outline: none;
  border-color: #FF4500;
  box-shadow: 4px 4px 0 rgba(255, 69, 0, 0.2);
}
```

### Cards

```css
.card {
  background: white;
  border: 2px solid #1A1A1A;
  border-radius: 4px;
  padding: 24px;
  box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.1);
}

.card:hover {
  box-shadow: 8px 8px 0 rgba(0, 0, 0, 0.15);
  transform: translate(-2px, -2px);
  transition: all 0.2s ease-out;
}
```

---

### TV Static Effect

```css
.tv-static {
  position: relative;
  overflow: hidden;
}

.tv-static::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('data:image/svg+xml;utf8,%3Csvg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg"%3E%3Cfilter id="noise"%3E%3CfeTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="3" stitchTiles="stitch"/%3E%3C/filter%3E%3Crect width="100%25" height="100%25" filter="url(%23noise)" opacity="0.1"/%3E%3C/svg%3E');
  pointer-events: none;
  animation: static 0.5s steps(5) infinite;
}

@keyframes static {
  0% { transform: translate(0, 0); }
  20% { transform: translate(-2px, 2px); }
  40% { transform: translate(2px, -2px); }
  60% { transform: translate(-2px, -2px); }
  80% { transform: translate(2px, 2px); }
  100% { transform: translate(0, 0); }
}
```

### Glitch Text Effect

```css
.glitch-text {
  position: relative;
}

.glitch-text::before,
.glitch-text::after {
  content: attr(data-text);
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.glitch-text::before {
  left: 2px;
  text-shadow: -2px 0 #FF1493;
  clip: rect(24px, 550px, 90px, 0);
  animation: glitch-anim-1 2.5s infinite linear alternate-reverse;
}

.glitch-text::after {
  left: -2px;
  text-shadow: -2px 0 #4169E1;
  clip: rect(85px, 550px, 140px, 0);
  animation: glitch-anim-2 3s infinite linear alternate-reverse;
}

@keyframes glitch-anim-1 {
  0% { clip: rect(20px, 9999px, 10px, 0); }
  100% { clip: rect(80px, 9999px, 90px, 0); }
}

@keyframes glitch-anim-2 {
  0% { clip: rect(90px, 9999px, 100px, 0); }
  100% { clip: rect(10px, 9999px, 30px, 0); }
}
```

---

---

## 5. Layout Principles

### Spacing Strategy

**8px Grid System**

- All spacing is multiples of 8
- Layout relatively compact but leaves room for visual impact
- Suitable for brand display and marketing scenarios

**Common Spacing:**

- Small spacing: 8px, 16px (related elements)
- Medium spacing: 24px, 32px (inside components)
- Large spacing: 48px, 64px (between modules)

### Compact Meets Whitespace

**Balancing Information Density and Visual Impact**

Retro style needs to balance information display and visual impact:

- Button height: 40-48px (prominent)
- Spacing: 16-24px (moderate)
- Font size: 14-16px (body text)
- Line height: 1.4-1.5 (compact)

**Why This Design?**
- Retro style doesn't need minimalist whitespace
- Needs more visual elements to create atmosphere
- Maintains readability while showing personality

### Content Max Width

- Brand display area: Unlimited (full width)
- Content area: 1200px
- Mobile: 100% (full width)

---

---

```css
--space-1: 8px;
--space-2: 16px;
--space-3: 24px;
--space-4: 32px;
--space-5: 48px;
--space-6: 64px;
--space-8: 80px;
--space-10: 96px;
```

---

---

```css
--radius-none: 0;
--radius-sm: 2px;
--radius-md: 4px;
--radius-lg: 8px;
```

---

---

## 6. Depth & Elevation

```css
--shadow-sm: 0 2px 4px rgba(0, 0, 0, 0.2);
--shadow-md: 0 4px 8px rgba(0, 0, 0, 0.25);
--shadow-lg: 0 8px 16px rgba(0, 0, 0, 0.3);
--shadow-xl: 0 12px 24px rgba(0, 0, 0, 0.4);
--shadow-retro: 4px 4px 0 #1A1A1A;
```

---

---

## 7. Do's and Don'ts

### Common Errors

#### Error 1: Overusing High Saturation Colors

- Wrong: Entire page filled with vivid colors
- Correct: Restrained accents, highlight key points
- Reason: Loses focus, appears cluttered

#### Error 2: Ignoring Readability

- Wrong: Over-pursuing visual impact, ignoring text readability
- Correct: Balance visual impact and readability
- Reason: Affects information delivery

#### Error 3: Overusing Retro Elements

- Wrong: TV static, glitch art everywhere
- Correct: Selective use, serving design goals
- Reason: Loses focus, appears flashy

#### Error 4: Border Radius Too Large

- Wrong: 8px, 12px radius
- Correct: 0-4px small radius or square corners
- Reason: Loses retro rugged feel

#### Error 5: Animations Too Slow

- Wrong: 300ms, 500ms slow transitions
- Correct: 100-200ms fast response
- Reason: Loses vitality and impact

#### Error 6: Font Size Too Small

- Wrong: 14px, 16px headings
- Correct: 24px, 32px large headings
- Reason: Loses visual impact

### Negative Checklist

- Don't use small radius (> 4px), use square corners or small radius (0-4px)
- Don't use light shadows, use strong shadows (0 4px 12px)
- Don't use slow animations (> 300ms), use fast animations (100-200ms)
- Don't use small heading font sizes, use large sizes (24px+)
- Don't overuse retro elements, use selectively
- Don't ignore readability, balance visual impact and readability
- Don't use low saturation colors, use high saturation vivid colors

---

---

## 8. Responsive Behavior

### Scenario 1: Coffee Brand/F&B

**Core Applications:**

- Orange-red primary color
- Large headings, bold text
- Retro elements (noise, GIFs)
- Repeated taglines for memory

**Adjustments:**

- Maintain warm tones
- Reinforce brand attitude
- Add product display

### Scenario 2: Trendy Fashion/Retail

**Core Applications:**

- High saturation colors
- Bold typography
- Retro elements
- Fashion-forward atmosphere

**Adjustments:**

- Add fashion elements
- Reinforce product images
- Optimize mobile experience

### Scenario 3: Indie Music/Art

**Core Applications:**

- TV static effects
- Glitch art
- High contrast design
- Personality expression

**Adjustments:**

- Add music/art elements
- Reinforce visual experimentation
- Maintain rebellious attitude

### Scenario 4: Events/Exhibitions

**Core Applications:**

- Prominent event information
- Marquee effects
- Countdown for urgency
- Retro poster style

**Adjustments:**

- Reinforce time/location information
- Add ticket purchase entry
- Optimize information hierarchy

### Scenario 5: Youth-Oriented Brands/Products

**Core Applications:**

- Vivid colors
- Dynamic elements
- Social media friendly
- Viral design

**Adjustments:**

- Add social sharing features
- Optimize mobile experience
- Reinforce youth expression

---

---

## 9. Agent Prompt Guide

### Quick Prompt
Use this DESIGN.md as the source of truth. Build a page in the **Retro Vibrant Style** style.

### Implementation Priorities
1. Start from the palette and token roles in Section 2.
2. Apply typography and spacing rhythm before visual polish.
3. Keep component states (default/hover/focus/active) consistent.
4. Preserve accessibility and responsive behavior while matching style.

### Theme Identity
Retro Bold, High Contrast, Unique Personality, Rebellious Aesthetic

### Best Fit
- Coffee brands/F&B
- Trendy fashion/Retail
- Indie music/Art
- Events/Exhibitions
- Youth-oriented brands/Products
- Skateboard/Street culture
- Retro style websites
- Attitude brands/Personal IP
