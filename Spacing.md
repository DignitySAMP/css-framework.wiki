# Spacing Utilities

There are a handful of utilities for spacing (using padding and margin). You can easily manipulate spacing horizontally, vertically, or all around. Macros such as `-auto` allow automatic centering behavior.

---

## Padding

| Class | Result | CSS |
| - | - | - |
| `p-{value}` | padding on all sides | `padding: {value};` |
| `px-{value}` | horizontal padding | `padding-left: {value}; padding-right: {value};` |
| `py-{value}` | vertical padding | `padding-top: {value}; padding-bottom: {value};` |
| `px-auto` | automatic horizontal spacing | `padding-left: auto; padding-right: auto;` |

---

## Margin

| Class | Result | CSS |
| - | - | - |
| `m-{value}` | margin on all sides | `margin: {value};` |
| `mx-{value}` | horizontal margin | `margin-left: {value}; margin-right: {value};` |
| `my-{value}` | vertical margin | `margin-top: {value}; margin-bottom: {value};` |
| `mx-auto` | horizontal centering | `margin-left: auto; margin-right: auto;` |

---

## Values

Numeric values range from `0` to `50`, incrementing by `0.25rem` (up to 6.25rem / 100px).  

| Numeric | Value (rem) | Approx (px) | CSS |
|---------|------------|------------|-----|
| 0 | 0rem | 0px | `padding: 0;` / `margin: 0;` |
| 1 | 0.25rem | 4px | `padding: 0.25rem;` / `margin: 0.25rem;` |
| 2 | 0.5rem | 8px | `padding: 0.5rem;` / `margin: 0.5rem;` |
| 3 | 0.75rem | 12px | `padding: 0.75rem;` / `margin: 0.75rem;` |
| 4 | 1rem | 16px | `padding: 1rem;` / `margin: 1rem;` |
| 5 | 1.25rem | 20px | `padding: 1.25rem;` / `margin: 1.25rem;` |
| 6 | 1.5rem | 24px | `padding: 1.5rem;` / `margin: 1.5rem;` |
| 7 | 1.75rem | 28px | `padding: 1.75rem;` / `margin: 1.75rem;` |
| 8 | 2rem | 32px | `padding: 2rem;` / `margin: 2rem;` |
| 9 | 2.25rem | 36px | `padding: 2.25rem;` / `margin: 2.25rem;` |
| 10 | 2.5rem | 40px | `padding: 2.5rem;` / `margin: 2.5rem;` |
| 11 | 2.75rem | 44px | `padding: 2.75rem;` / `margin: 2.75rem;` |
| 12 | 3rem | 48px | `padding: 3rem;` / `margin: 3rem;` |
| 13 | 3.25rem | 52px | `padding: 3.25rem;` / `margin: 3.25rem;` |
| 14 | 3.5rem | 56px | `padding: 3.5rem;` / `margin: 3.5rem;` |
| 15 | 3.75rem | 60px | `padding: 3.75rem;` / `margin: 3.75rem;` |
| 16 | 4rem | 64px | `padding: 4rem;` / `margin: 4rem;` |
| 17 | 4.25rem | 68px | `padding: 4.25rem;` / `margin: 4.25rem;` |
| 18 | 4.5rem | 72px | `padding: 4.5rem;` / `margin: 4.5rem;` |
| 19 | 4.75rem | 76px | `padding: 4.75rem;` / `margin: 4.75rem;` |
| 20 | 5rem | 80px | `padding: 5rem;` / `margin: 5rem;` |
| 21 | 5.25rem | 84px | `padding: 5.25rem;` / `margin: 5.25rem;` |
| 22 | 5.5rem | 88px | `padding: 5.5rem;` / `margin: 5.5rem;` |
| 23 | 5.75rem | 92px | `padding: 5.75rem;` / `margin: 5.75rem;` |
| 24 | 6rem | 96px | `padding: 6rem;` / `margin: 6rem;` |
| 25 | 6.25rem | 100px | `padding: 6.25rem;` / `margin: 6.25rem;` |

> Numeric classes continue incrementally, but typically you won’t need beyond `25` (`6.25rem`) in most layouts.

---

## Macros

| Macro | Value (rem) | Approx (px) | CSS |
|-------|------------|------------|-----|
| `xs`  | 0.25rem | 4px  | `padding: 0.25rem;` / `margin: 0.25rem;` |
| `sm`  | 0.5rem  | 8px  | `padding: 0.5rem;` / `margin: 0.5rem;` |
| `md`  | 1rem    | 16px | `padding: 1rem;` / `margin: 1rem;` |
| `lg`  | 1.5rem  | 24px | `padding: 1.5rem;` / `margin: 1.5rem;` |
| `xlg` | 2rem    | 32px | `padding: 2rem;` / `margin: 2rem;` |
| `2xlg`| 2.5rem  | 40px | `padding: 2.5rem;` / `margin: 2.5rem;` |
