## Borders

This border module provides a full set of border utilities including width, sides, axes, and border-radius. All border-width classes default to `solid` style, but you can override using `border-style-{style}` classes.  

**Available sizes:**

| Macro | Value (rem) | Value (px) |
|-------|-------------|------------|
| sm    | 0.125rem    | 2px        |
| md    | 0.25rem     | 4px        |
| lg    | 0.5rem      | 8px        |
| xl    | 1rem        | 16px       |

---

### Border Style Classes

| Class | Result | CSS |
|-------|--------|-----|
| `border-style-solid` | solid | `border-style: solid;` |
| `border-style-dashed` | dashed | `border-style: dashed;` |
| `border-style-dotted` | dotted | `border-style: dotted;` |
| `border-style-double` | double | `border-style: double;` |
| `border-style-none` | none | `border-style: none;` |

*Note: All `border-{width}` classes default to `solid`.*

---

### Border Width Classes

| Class | Result | CSS |
|-------|--------|-----|
| `border-{width}` | all sides | `border-width: {width}px; border-style: solid;` |
| `border-x-{width}` | left + right | `border-left-width: {width}px; border-right-width: {width}px; border-style: solid;` |
| `border-y-{width}` | top + bottom | `border-top-width: {width}px; border-bottom-width: {width}px; border-style: solid;` |
| `border-t-{width}` | top only | `border-top-width: {width}px; border-style: solid;` |
| `border-b-{width}` | bottom only | `border-bottom-width: {width}px; border-style: solid;` |
| `border-l-{width}` | left only | `border-left-width: {width}px; border-style: solid;` |
| `border-r-{width}` | right only | `border-right-width: {width}px; border-style: solid;` |

**Available widths:** `0, 1, 2, 3, 4, 5, 6, 8` (px)

---

### Border Radius Classes

| Class | Result | CSS |
|-------|--------|-----|
| `rounded-{size}` | all corners | `border-radius: {value};` |
| `rounded-t-{size}` | top-left + top-right | `border-top-left-radius: {value}; border-top-right-radius: {value};` |
| `rounded-b-{size}` | bottom-left + bottom-right | `border-bottom-left-radius: {value}; border-bottom-right-radius: {value};` |
| `rounded-l-{size}` | top-left + bottom-left | `border-top-left-radius: {value}; border-bottom-left-radius: {value};` |
| `rounded-r-{size}` | top-right + bottom-right | `border-top-right-radius: {value}; border-bottom-right-radius: {value};` |