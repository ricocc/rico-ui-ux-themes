# Theme Generation Guide (DESIGN.md First)

Reference this prompt template for generating theme files as DESIGN.md.

---

# Role: Professional Design System Reverse Engineer

**Task**: Perform visual reverse engineering on target web pages and output a complete, implementable DESIGN.md file.

Target Page:
https://your-website.com

---

## Output Requirements

### Save Location

- Project: `references/design-md/[theme-name]/DESIGN.md`

### Required 9 Sections (Fixed Order)

1. **Visual Theme & Atmosphere**
   - Design mood, density, brand personality
   - Core visual characteristics and constraints

2. **Color Palette & Roles**
   - Semantic tokens: primary, secondary, background, text, border, status
   - Usage rules and proportion constraints

3. **Typography Rules**
   - Font family stack
   - Type scale, line-height, letter spacing, hierarchy

4. **Component Stylings**
   - Buttons, inputs, cards, nav, tables
   - Interactive states and accessibility notes

5. **Layout Principles**
   - Grid and spacing rhythm
   - Container widths and section cadence

6. **Depth & Elevation**
   - Border and shadow system
   - Surface hierarchy

7. **Do's and Don'ts**
   - High-signal positive patterns
   - Anti-pattern checklist (at least 5)

8. **Responsive Behavior**
   - Breakpoints and adaptation logic
   - Touch targets and content reflow rules

9. **Agent Prompt Guide**
   - One concise prompt for applying this style
   - Implementation priorities and fallback instructions

---

## Quality Rules

1. Use precise, implementation-ready values.
2. Explain key decisions with short rationale.
3. Keep output deterministic and reusable.
4. Preserve accessibility (contrast, focus, motion preferences).

---

## Minimal Header Template

```md
# Design System Inspired by [Theme Name]

## 1. Visual Theme & Atmosphere
...
## 2. Color Palette & Roles
...
## 3. Typography Rules
...
## 4. Component Stylings
...
## 5. Layout Principles
...
## 6. Depth & Elevation
...
## 7. Do's and Don'ts
...
## 8. Responsive Behavior
...
## 9. Agent Prompt Guide
...
```
