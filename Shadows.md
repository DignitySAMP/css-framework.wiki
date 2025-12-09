This module provides a full set of **box-shadow utilities** inspired by Tailwind. You can control the **size** and **direction** of shadows.  

---

To add a shadow to an element, use the following macros:

> ⚠️ Currently, only the default color `shadow-black` is supported. Color variants will be added later (e.g., `shadow-red`, `shadow-blue`, etc.).  

## Sizes

| Class         | CSS Result                  |
|---------------|-----------------------------|
| `shadow-xs`    | `box-shadow: 0 1px 2px 0 black;`       |
| `shadow-sm`    | `box-shadow: 0 1px 3px 0 black;`       |
| `shadow-md`    | `box-shadow: 0 4px 6px -1px black;`    |
| `shadow-lg`    | `box-shadow: 0 10px 15px -3px black;`  |
| `shadow-xlg`   | `box-shadow: 0 20px 25px -5px black;`  |
| `shadow-2xlg`  | `box-shadow: 0 25px 50px -12px black;` |
| `shadow-3xlg`  | `box-shadow: 0 35px 60px -15px black;` |

---

Directional shadows allow you to apply **horizontal or vertical-only shadows**.  

### Horizontal Shadows (X-axis)

| Class           | CSS Result                   |
|-----------------|-----------------------------|
| `shadow-x-xs`    | `box-shadow: 0 0 2px 0 black;`       |
| `shadow-x-sm`    | `box-shadow: 1px 0 3px 0 black;`     |
| `shadow-x-md`    | `box-shadow: 4px 0 6px -1px black;`  |
| `shadow-x-lg`    | `box-shadow: 10px 0 15px -3px black;`|
| `shadow-x-xlg`   | `box-shadow: 20px 0 25px -5px black;`|
| `shadow-x-2xlg`  | `box-shadow: 25px 0 50px -12px black;`|
| `shadow-x-3xlg`  | `box-shadow: 35px 0 60px -15px black;`|

### Vertical

| Class           | CSS Result                   |
|-----------------|-----------------------------|
| `shadow-y-xs`    | `box-shadow: 0 1px 0 0 black;`       |
| `shadow-y-sm`    | `box-shadow: 0 1px 0 0 black;`       |
| `shadow-y-md`    | `box-shadow: 0 4px 6px -1px black;`  |
| `shadow-y-lg`    | `box-shadow: 0 10px 15px -3px black;`|
| `shadow-y-xlg`   | `box-shadow: 0 20px 25px -5px black;`|
| `shadow-y-2xlg`  | `box-shadow: 0 25px 50px -12px black;`|
| `shadow-y-3xlg`  | `box-shadow: 0 35px 60px -15px black;`|
