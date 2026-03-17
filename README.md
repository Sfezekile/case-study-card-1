# Product Card UI Component — Case Study

> A lightweight, interactive product card component built with vanilla HTML, CSS, and JavaScript — featuring a quantity counter with real-time state management.

---

## Overview

This project is a UI case study exploring how to build a **reusable product card component** for e-commerce or retail interfaces — without any frameworks or dependencies. The goal was to deliver a clean, interactive shopping card that feels native and responsive while remaining entirely self-contained.

---

## Problem Statement

E-commerce interfaces often rely on heavy component libraries for something as simple as a product card with a quantity picker. The challenge was:

- Can this be built with **zero dependencies**?
- Can the component be **accessible**, **keyboard-friendly**, and **touch-aware**?
- Can two layout variants (horizontal and vertical) share the same logic without code duplication?

---

## Component Architecture

The project consists of three files:

```
index.html   — Markup & JavaScript logic
style.css    — Component styles & layout variants
item.png     — Product image asset
```

### Layout Variants

Two card variants were designed to demonstrate layout flexibility:

| Variant | Dimensions | Direction | Use Case |
|---------|-----------|-----------|----------|
| `card-1` | 400px wide | Horizontal (row) | List / feed view |
| `card-2` | 300px wide | Vertical (column) | Grid / shelf view |

Both cards share the same inner structure: a product image, details section, price display, and quantity counter.

---

## Counter Logic — Deep Dive

The quantity counter is the core interactive element. Here's how it was engineered:

### Configuration Object

```javascript
const config = {
    minValue: 0,
    maxValue: 10,
    initialValue: 1,
    step: 1
};
```

A single `config` object drives the counter's behaviour. This makes the component trivially easy to reconfigure — changing `maxValue` or `step` requires editing one value, not hunting through event handlers.

### State Management

```javascript
let currentValue = config.initialValue;
```

A single integer holds all counter state. On every change, two functions run:

- `updateDisplay()` — re-renders the counter value and triggers a CSS transition
- `updateButtonStates()` — disables the `-` button at `minValue` and the `+` button at `maxValue`, preventing out-of-range values entirely

### Display Formatting

```javascript
counterValue.textContent = currentValue.toString().padStart(3, '0');
```

Values are zero-padded to three digits (`001`, `002`, etc.) for a clean, consistent display width — a small detail that prevents layout shift as numbers increase.

### Animation

```javascript
counterValue.classList.add('changing');
setTimeout(() => counterValue.classList.remove('changing'), 300);
```

A CSS class is toggled on value change, triggering a smooth `transition` on the counter element. The class is removed after 300ms, ready for the next interaction.

---

## ⌨️ Accessibility & Keyboard Support

The counter responds to keyboard input out of the box:

| Key | Action |
|-----|--------|
| `+` or `=` | Increment counter |
| `-` or `_` | Decrement counter |

Disabled states are handled both visually (via `opacity: 0.5` and `cursor: not-allowed`) and functionally — `button.disabled` prevents interaction at the boundaries.

---

## CSS Design Decisions

### Card Container

```css
border-radius: 25px;
box-shadow: 0 3px 2px rgba(2, 2, 2, 0.205);
```

A generous border radius and a subtle shadow give the card depth without heavy visual weight. The background is white against an `#f5f5f5` page — classic material-style layering.

### Counter Buttons

```css
.btn-1 { border-radius: 6px 0 0 6px; }
.btn-2 { border-radius: 0 6px 6px 0; }
```

The `-` and `+` buttons are styled as a connected unit — rounded on the outer edges only — so the counter reads as a single pill-shaped control rather than three separate elements.

### Active Feedback

```css
.amount button:active {
    transform: scale(0.95);
}
```

A subtle scale-down on press provides tactile feedback, reinforcing that the button registered the click.

---

## Reset Functionality

A `resetCounter()` function is exposed globally:

```javascript
window.resetCounter = resetCounter;
```

This allows the counter to be reset externally — useful in a cart context where "Remove item" should restore the quantity to its initial state without rebuilding the component.

---

## Known Limitations & Future Work

| Area | Current State | Improvement |
|------|--------------|-------------|
| Multiple cards | Each card shares one counter via IDs | Refactor to a `class`-based or Web Component model |
| Price | Static placeholder (`R00.00`) | Bind price to counter value dynamically |
| Persistence | State is lost on page refresh | Connect to `localStorage` or a cart API |
| Long press | Code exists but is commented out | Enable for mobile UX improvement |
| Accessibility | Keyboard support present | Add `aria-label` and `role` attributes to counter |

---

## Key Takeaways

1. **Config-driven logic** keeps counters flexible and easy to adjust per product.
2. **Separating display from state** (`updateDisplay` vs `currentValue`) makes the logic predictable and testable.
3. **CSS-only animation** via class toggling is more performant than JavaScript-driven style changes.
4. **Two layout variants** from one HTML pattern proves the component's adaptability without forking the codebase.

---

## How to Run

1. Clone or download the project files.
2. Place `index.html`, `style.css`, and `item.png` in the same directory.
3. Open `index.html` in any modern browser — no build step required.

---

## File Structure

```
project/
├── index.html   # Component markup and JS logic
├── style.css    # All component styles
└── item.png     # Product image
```

---

*Built with vanilla HTML · CSS · JavaScript — no frameworks, no dependencies.*
