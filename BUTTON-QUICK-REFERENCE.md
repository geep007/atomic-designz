# Button Design System - Quick Reference Card

## 🎯 Essential Classes

### Base (Required)
```html
<a href="#" class="btn">Button</a>
```

---

## 🎨 Variants (Choose One)

| Class | Description | Use Case |
|-------|-------------|----------|
| `.btn-primary` | Gradient background | Main CTAs |
| `.btn-secondary` | Outline, transparent | Secondary actions |
| `.btn-outline` | Blue border | Tertiary actions |
| `.btn-ghost` | Minimal style | Low-priority |
| `.btn-link` | Link appearance | Inline actions |

---

## 📏 Sizes (Optional)

| Class | Padding | Font Size |
|-------|---------|-----------|
| `.btn-small` | 0.5rem 1.25rem | 0.875rem |
| `.btn-medium` | 0.75rem 1.5rem | 1rem (default) |
| `.btn-large` | 1rem 3rem | 1.125rem |
| `.btn-nav` | 1rem 1.5rem | 1rem |

---

## ✨ Stagger Animation (PREMIUM)

**HTML Structure:**
```html
<a href="#" class="btn btn-primary btn-large btn-animate-chars">
  <div class="btn-animate-chars__bg"></div>
  <span data-button-animate-chars="">Text</span>
</a>
```

**Requirements:**
- Add `.btn-animate-chars` to button
- Include `btn-animate-chars__bg` div
- Wrap text in `span` with `data-button-animate-chars` attribute

---

## 🔧 Modifiers (Optional)

| Class | Description |
|-------|-------------|
| `.btn-icon` | Button with icon |
| `.btn-icon-only` | Icon only, square |
| `.btn-full` | Full width |
| `.btn-full-mobile` | Full width on mobile only |
| `.btn-animate-chars` | Character stagger animation ✨ |

---

## 🎭 States

| Class/Attribute | Description |
|-----------------|-------------|
| `:hover` | Auto - scale + shadow |
| `:active` | Auto - scale down |
| `.disabled` or `:disabled` | 50% opacity, non-interactive |
| `.loading` | Animated spinner |

---

## 📦 Button Groups

**Basic:**
```html
<div class="btn-group">
  <a href="#" class="btn btn-primary">Save</a>
  <a href="#" class="btn btn-secondary">Cancel</a>
</div>
```

**Alignment:**
- `.btn-group` - Left (default)
- `.btn-group-center` - Centered
- `.btn-group-end` - Right-aligned
- `.btn-group-stretch` - Equal width

---

## 📋 Common Patterns

### Hero CTA
```html
<a href="#" class="btn btn-primary btn-large btn-animate-chars">
  <div class="btn-animate-chars__bg"></div>
  <span data-button-animate-chars="">Let's build!</span>
</a>
```

### Simple Primary
```html
<a href="#" class="btn btn-primary btn-large">Get Started</a>
```

### Secondary Action
```html
<a href="#" class="btn btn-secondary btn-medium">Learn More</a>
```

### Icon Button
```html
<a href="#" class="btn btn-outline btn-icon">
  <span>Download</span>
  <svg width="16" height="16">...</svg>
</a>
```

### Loading State
```html
<button class="btn btn-primary btn-large loading">Processing...</button>
```

---

## 🎨 Customization

**Change stagger speed** (in JavaScript):
```javascript
const offsetIncrement = 0.01; // Adjust this value
```

**Change colors** (in CSS):
```css
:root {
  --btn-primary-bg: your-gradient;
  --btn-primary-color: your-color;
}
```

---

## ♿ Accessibility

**Icon-only buttons:**
```html
<button class="btn btn-icon-only" aria-label="Close">
  <svg>×</svg>
</button>
```

**Descriptive labels for stagger:**
```html
<a href="#" aria-label="Schedule a meeting" class="btn btn-animate-chars">
  <div class="btn-animate-chars__bg"></div>
  <span data-button-animate-chars="">Book Now</span>
</a>
```

---

## 📱 Responsive Tips

- Use `.btn-full-mobile` for mobile-only full width
- Button groups automatically wrap on mobile
- Large buttons reduce padding on small screens
- Always test touch targets (min 44x44px)

---

## 🚨 Common Mistakes to Avoid

❌ **Don't:**
- Use multiple primary buttons close together
- Forget `aria-label` on icon-only buttons
- Nest interactive elements inside buttons
- Override core styles with inline CSS

✅ **Do:**
- Use semantic HTML (`<button>` for actions, `<a>` for navigation)
- Provide clear, action-oriented labels
- Use loading state for async operations
- Test keyboard navigation

---

## 🔗 Full Documentation

For complete details, see:
- [BUTTON-DESIGN-SYSTEM.md](BUTTON-DESIGN-SYSTEM.md) - Full documentation
- [button-showcase.html](button-showcase.html) - Live examples
- [IMPLEMENTATION-SUMMARY.md](IMPLEMENTATION-SUMMARY.md) - Implementation details

---

## 🎯 Class Combinations Cheat Sheet

| Scenario | Classes |
|----------|---------|
| Primary CTA | `btn btn-primary btn-large` |
| Primary CTA + Stagger | `btn btn-primary btn-large btn-animate-chars` |
| Secondary CTA | `btn btn-secondary btn-medium` |
| Tertiary Action | `btn btn-outline btn-small` |
| Minimal Action | `btn btn-ghost` |
| Text Link | `btn btn-link` |
| Loading Button | `btn btn-primary btn-large loading` |
| Disabled Button | `btn btn-primary disabled` |
| Icon Button | `btn btn-outline btn-icon` |
| Full Width Mobile | `btn btn-primary btn-full-mobile` |

---

**Quick Tip**: Start with `.btn btn-primary btn-large` and customize from there!
