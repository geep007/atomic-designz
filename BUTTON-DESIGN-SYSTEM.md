# Button Design System

A comprehensive, scalable button design system for Atomic Designz website.

## Overview

This design system provides a robust, maintainable approach to buttons with:
- **Consistency**: All buttons follow the same base styles
- **Flexibility**: Multiple variants, sizes, and states
- **Accessibility**: Built-in focus states and reduced motion support
- **Maintainability**: CSS custom properties for easy theming
- **Performance**: Optimized animations and transitions

## Design Principles

1. **Composable**: Mix and match classes to create the button you need
2. **Predictable**: Consistent naming conventions (BEM-inspired)
3. **Scalable**: Easy to add new variants without breaking existing buttons
4. **Accessible**: WCAG 2.1 compliant with proper focus indicators
5. **Responsive**: Mobile-first design with breakpoint adjustments

## Quick Start

### Basic Usage

```html
<!-- Primary button (default) -->
<a href="#" class="btn btn-primary btn-large">Let's build!</a>

<!-- Secondary button -->
<a href="#" class="btn btn-secondary btn-medium">Learn More</a>
```

## Button Variants

### Primary Button
Use for the main call-to-action on a page.

```html
<a href="#" class="btn btn-primary btn-large">Get Started</a>
```

**Visual**: Gradient background (purple to dark purple), white text, shadow

**Use cases**:
- Primary CTAs
- Form submissions
- Main navigation actions

---

### Secondary Button
Use for secondary actions that are still important.

```html
<a href="#" class="btn btn-secondary btn-medium">Learn More</a>
```

**Visual**: Transparent background, white border, light text

**Use cases**:
- Secondary CTAs
- Alternative actions
- Cancel buttons in light contexts

---

### Outline Button
Use for tertiary actions or in content areas.

```html
<a href="#" class="btn btn-outline">View Details</a>
```

**Visual**: Transparent background, blue border, blue text

**Use cases**:
- Tertiary actions
- Inline content buttons
- Card actions

---

### Ghost Button
Use for subtle actions that shouldn't draw much attention.

```html
<a href="#" class="btn btn-ghost">Skip</a>
```

**Visual**: Transparent background, no border, subtle hover

**Use cases**:
- Dismissal actions
- Navigation within content
- Low-priority actions

---

### Link Button
Use when you need a button that looks like a link.

```html
<a href="#" class="btn btn-link">Read more →</a>
```

**Visual**: No background, no border, underline on hover

**Use cases**:
- Inline text actions
- Navigation links in button context
- "Learn more" type actions

## Button Sizes

### Small
```html
<a href="#" class="btn btn-primary btn-small">Small Button</a>
```
- Padding: 0.5rem 1.25rem
- Font size: 0.875rem

### Medium (Default)
```html
<a href="#" class="btn btn-primary btn-medium">Medium Button</a>
<!-- Or simply -->
<a href="#" class="btn btn-primary">Medium Button</a>
```
- Padding: 0.75rem 1.5rem
- Font size: 1rem

### Large
```html
<a href="#" class="btn btn-primary btn-large">Large Button</a>
```
- Padding: 1rem 3rem
- Font size: 1.125rem
- Font weight: 600 (bolder)

### Nav
```html
<a href="#" class="btn btn-primary btn-nav">Nav Button</a>
```
- Padding: 1rem 1.5rem
- Optimized for navigation bars

## Button States

### Disabled
```html
<!-- Using disabled attribute -->
<button class="btn btn-primary" disabled>Disabled Button</button>

<!-- Using disabled class -->
<a href="#" class="btn btn-primary disabled">Disabled Link</a>
```
**Visual**: 50% opacity, not clickable

### Loading
```html
<button class="btn btn-primary btn-large loading">Processing...</button>
```
**Visual**: Animated spinner, text hidden, not clickable

### Hover
Automatically applied on mouse hover. Includes:
- Scale transform (1.02x)
- Enhanced shadow
- Color shift

### Active
Automatically applied when clicked:
- Scale transform (0.98x)
- Provides tactile feedback

## Button Modifiers

### Staggering Character Animation ✨
Add a premium character-by-character stagger animation on hover. This creates a delightful micro-interaction where each character slides up sequentially, revealing the text from below.

**Features:**
- Character-by-character animation with customizable delay
- Background inset animation on hover
- Respects `prefers-reduced-motion`
- Works with any button variant
- GSAP-free (pure CSS + vanilla JS)

```html
<a href="#" aria-label="Staggering button" class="btn btn-primary btn-large btn-animate-chars">
  <div class="btn-animate-chars__bg"></div>
  <span data-button-animate-chars="" class="btn-animate-chars__text">Let's build!</span>
</a>
```

**Customization:**
To adjust the stagger speed, modify the `offsetIncrement` variable in the JavaScript (default: 0.01 seconds):

```javascript
const offsetIncrement = 0.01; // Increase for slower, decrease for faster
```

**Examples:**

Primary with Stagger:
```html
<a href="https://cal.com/geet-parmar"
   target="_blank"
   aria-label="Let's build together"
   class="button is-large btn-animate-chars w-button">
  <div class="btn-animate-chars__bg"></div>
  <span data-button-animate-chars="" class="btn-animate-chars__text">Let's build!</span>
</a>
```

Secondary with Stagger:
```html
<a href="#"
   aria-label="Learn more about our services"
   class="btn btn-secondary btn-medium btn-animate-chars">
  <div class="btn-animate-chars__bg"></div>
  <span data-button-animate-chars="" class="btn-animate-chars__text">Learn More</span>
</a>
```

### Icon Button
Add an icon alongside text:

```html
<a href="#" class="btn btn-primary btn-icon">
  <span>Download</span>
  <svg width="16" height="16">...</svg>
</a>
```

### Icon-Only Button
For buttons with just an icon:

```html
<button class="btn btn-primary btn-icon-only" aria-label="Close">
  <svg width="16" height="16">...</svg>
</button>
```

### Full Width
Stretch button to full width:

```html
<a href="#" class="btn btn-primary btn-full">Full Width Button</a>

<!-- Full width only on mobile -->
<a href="#" class="btn btn-primary btn-full-mobile">Responsive Button</a>
```

## Button Groups

Group multiple buttons together with consistent spacing:

### Basic Group
```html
<div class="btn-group">
  <a href="#" class="btn btn-primary">Save</a>
  <a href="#" class="btn btn-secondary">Cancel</a>
</div>
```

### Centered Group
```html
<div class="btn-group btn-group-center">
  <a href="#" class="btn btn-primary btn-large">Primary Action</a>
  <a href="#" class="btn btn-secondary btn-large">Secondary Action</a>
</div>
```

### Right-Aligned Group
```html
<div class="btn-group btn-group-end">
  <a href="#" class="btn btn-secondary">Back</a>
  <a href="#" class="btn btn-primary">Next</a>
</div>
```

### Stretch Group
Buttons fill available space equally:

```html
<div class="btn-group btn-group-stretch">
  <a href="#" class="btn btn-primary">Option A</a>
  <a href="#" class="btn btn-primary">Option B</a>
  <a href="#" class="btn btn-primary">Option C</a>
</div>
```

## Common Patterns

### Hero Section CTA
```html
<div class="btn-group btn-group-center">
  <a href="https://cal.com/geet-parmar" target="_blank" class="btn btn-primary btn-large">
    Let's build!
  </a>
</div>
```

### Audit Section CTA
```html
<div class="btn-group btn-group-center">
  <a href="https://cal.com/geet-parmar" target="_blank" class="btn btn-primary btn-large">
    Book a free audit now!
  </a>
</div>
```

### Navigation CTA
```html
<a href="https://cal.com/geet-parmar" target="_blank" class="btn btn-primary btn-nav">
  Get in touch
</a>
```

### Card Actions
```html
<div class="btn-group">
  <a href="#" class="btn btn-secondary btn-small">Learn More</a>
  <a href="#" class="btn btn-link btn-icon">
    <span>View Project</span>
    <svg>→</svg>
  </a>
</div>
```

## Customization

### Changing Colors
All colors are defined using CSS custom properties in the `:root` selector. To customize:

```css
:root {
  /* Primary button colors */
  --btn-primary-bg: linear-gradient(149deg, #your-color-1, #your-color-2);
  --btn-primary-color: #ffffff;

  /* Secondary button colors */
  --btn-secondary-border: 1px solid #your-border-color;
  --btn-secondary-color: #your-text-color;
}
```

### Adding New Variants
Create a new variant by following the pattern:

```css
.btn-custom {
  background: your-background;
  color: your-color;
  border: your-border;
}

.btn-custom:hover {
  background: your-hover-background;
  transform: var(--btn-transform-hover);
}
```

## Accessibility

### Focus States
All buttons have visible focus indicators:
- 3px solid outline
- Purple color with 50% opacity
- 2px offset from button

### Keyboard Navigation
- All buttons are keyboard accessible
- Tab to focus, Enter/Space to activate
- Clear visual feedback

### Screen Readers
For icon-only buttons, always include `aria-label`:

```html
<button class="btn btn-primary btn-icon-only" aria-label="Close dialog">
  <svg>×</svg>
</button>
```

### Reduced Motion
Respects user's motion preferences:

```css
@media (prefers-reduced-motion: reduce) {
  .btn {
    transition: none;
  }
}
```

## Responsive Behavior

### Mobile (max-width: 479px)
- Slightly smaller font sizes
- Reduced padding on large buttons
- `btn-full-mobile` makes buttons full width

### Tablet (max-width: 767px)
- Adjusted large button sizing
- Button groups use less gap spacing

## Migration Guide

### From Old System
The design system maintains backward compatibility with old button classes:

**Old:**
```html
<a href="#" class="button is-large w-button">Click me</a>
<a href="#" class="button-2 is-secondary">Click me</a>
```

**New (recommended):**
```html
<a href="#" class="btn btn-primary btn-large">Click me</a>
<a href="#" class="btn btn-secondary btn-medium">Click me</a>
```

### Migration Steps
1. Keep existing classes working (already done via legacy compatibility)
2. Gradually replace old classes with new ones
3. Test thoroughly on each page
4. Remove legacy compatibility CSS once migration is complete

## Best Practices

### Do's ✅
- Use semantic HTML (`<button>` for actions, `<a>` for navigation)
- Provide clear, action-oriented labels
- Use loading state for async operations
- Limit to one primary button per section
- Include aria-label for icon-only buttons
- Use button groups for related actions

### Don'ts ❌
- Don't use multiple primary buttons in close proximity
- Don't make buttons too small (minimum 44x44px for touch)
- Don't rely solely on color to convey meaning
- Don't nest interactive elements inside buttons
- Don't override core button styles inline
- Don't use disabled buttons without explanation

## Examples in Context

See the implementation in `index.html`:
- Navigation bar: [Line 431](index.html#L431)
- Hero section: [Line 454](index.html#L454)
- Audit section: [Line 751](index.html#L751)

## Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- iOS Safari: Latest 2 versions
- Android Chrome: Latest 2 versions

## Performance

- CSS-only animations (no JavaScript required)
- GPU-accelerated transforms
- Optimized selectors
- Minimal repaints/reflows

## Implementation Notes

### Stagger Animation Technical Details

The staggering character animation is implemented using:

1. **JavaScript Character Splitting**: The script automatically splits button text into individual `<span>` elements
2. **CSS Text-Shadow Technique**: Each character uses `text-shadow` to create a duplicate below
3. **Transform Animation**: On hover, characters translate upward, revealing the shadow text
4. **Staggered Delays**: Each character has an incremental `transition-delay` for the wave effect

**Performance Considerations:**
- Uses CSS transforms (GPU-accelerated)
- Minimal JavaScript execution (only on page load)
- Respects `prefers-reduced-motion` for accessibility
- No external dependencies (GSAP-free)

**Browser Compatibility:**
- All modern browsers (Chrome, Firefox, Safari, Edge)
- Gracefully degrades on older browsers
- MutationObserver for dynamic content support

### Current Implementation (Live on Site)

The following buttons currently use the stagger animation:

1. **Hero Section CTA** ([index.html:814](index.html#L814))
   ```html
   <a href="https://cal.com/geet-parmar" target="_blank"
      aria-label="Let's build together"
      class="button is-large btn-animate-chars w-button">
     <div class="btn-animate-chars__bg"></div>
     <span data-button-animate-chars="" class="btn-animate-chars__text">Let's build!</span>
   </a>
   ```

2. **Navigation CTA** ([index.html:791](index.html#L791))
   - Same structure as hero section
   - Additional `.is-nav` class for sizing

3. **Audit Section CTA** ([index.html:1117](index.html#L1117))
   - Longer text: "Book a free audit now!"
   - Demonstrates stagger effect with more characters

## Future Enhancements

Potential additions to consider:
- [ ] Button with dropdown menu
- [ ] Split button variant
- [ ] Toggle button state
- [ ] Button with badge/notification dot
- [ ] Gradient animation on hover
- [ ] Ripple effect on click
- [x] **Character stagger animation** ✅ (Implemented!)

## Quick Reference

### All Button Classes Summary

**Base:**
- `.btn` - Base class (required for new system)

**Variants:**
- `.btn-primary` - Gradient background (default)
- `.btn-secondary` - Outline style, transparent
- `.btn-outline` - Blue border
- `.btn-ghost` - Minimal, no border
- `.btn-link` - Link appearance

**Sizes:**
- `.btn-small` - Compact
- `.btn-medium` - Default
- `.btn-large` - Prominent
- `.btn-nav` - Navigation bar

**Modifiers:**
- `.btn-icon` - With icon
- `.btn-icon-only` - Icon only
- `.btn-full` - Full width
- `.btn-full-mobile` - Full width on mobile
- `.btn-animate-chars` ✨ - Character stagger animation

**States:**
- `.disabled` / `:disabled` - Non-interactive
- `.loading` - Processing state

**Groups:**
- `.btn-group` - Container
- `.btn-group-center` - Centered
- `.btn-group-end` - Right-aligned
- `.btn-group-stretch` - Equal width
