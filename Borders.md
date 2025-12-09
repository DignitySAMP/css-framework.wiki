This border module provides a full set of border utilities including **border width** and **border-radius**. All border-width classes default to `solid` style, but you can override using `border-style-{style}` classes.  

---

## border-size

All classes default to `solid` style.

| Class       | Value |
|------------|-------|
| `border-0`  | 0px   |
| `border-1`  | 1px   |
| `border-2`  | 2px   |
| `border-3`  | 3px   |
| `border-4`  | 4px   |
| `border-5`  | 5px   |
| `border-6`  | 6px   |
| `border-8`  | 8px   |
| `border-10` | 10px  |
| `border-12` | 12px  |
| `border-14` | 14px  |
| `border-16` | 16px  |

Or directionally:

| Class         | Result                        |
|---------------|-------------------------------|
| `border-x-{width}` | left + right               |
| `border-y-{width}` | top + bottom               |
| `border-t-{width}` | top only                   |
| `border-b-{width}` | bottom only                |
| `border-l-{width}` | left only                  |
| `border-r-{width}` | right only                 |

> Replace `{width}` with any value from the widths list above.

---

## border-style

| Class                   | CSS Result         |
|--------------------------|-----------------|
| `border-style-solid`     | `border-style: solid;`   |
| `border-style-dashed`    | `border-style: dashed;`  |
| `border-style-dotted`    | `border-style: dotted;`  |
| `border-style-double`    | `border-style: double;`  |
| `border-style-none`      | `border-style: none;`    |

---

## border-radius


| Class                | Result                                   |
|---------------------|------------------------------------------|
| `rounded-{size}`     | all corners                               |
| `rounded-t-{size}`  | top-left + top-right                      |
| `rounded-b-{size}`  | bottom-left + bottom-right                |
| `rounded-l-{size}`  | top-left + bottom-left                     |
| `rounded-r-{size}`  | top-right + bottom-right                   |
| `rounded-full`       | fully rounded (circle)                    |
| `rounded-none`       | no rounding                               |

### Radius sizes

| Class       | Value (rem) | Value (px) |
|------------|------------|------------|
| `2xs`      | 0.125rem   | 2px        |
| `sm`       | 0.25rem    | 4px        |
| `md`       | 0.375rem   | 6px        |
| `lg`       | 0.5rem     | 8px        |
| `xlg`       | 0.875rem   | 14px       |
| `2xlg`      | 1rem       | 16px       |
| `3xlg`      | 1.125rem   | 18px       |
| `4xlg`      | 1.25rem    | 20px       |
| `5xlg`      | 1.5rem     | 24px       |
| `6xlg`      | 1.75rem    | 28px       |
| `7xlg`      | 2rem       | 32px       |


---

**Note:** All `border-{width}` classes default to `solid`. You can override the style using `border-style-{style}` classes.
