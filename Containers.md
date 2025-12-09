The container module contains a macro for declaring large width containers as well as macros for width manipulation in general.

## Containers

Containers provide fixed maximum widths for structuring page layouts. Each container size centers the content automatically and includes horizontal padding for consistent spacing.

| Container | Max Width | CSS |
|-------|-----------|------|
| `container-sm`   | 640px  | `max-width: 640px; margin-left: auto; margin-right: auto; padding-left: 1rem; padding-right: 1rem;` |
| `container-md`   | 768px  | `max-width: 768px; margin-left: auto; margin-right: auto; padding-left: 1rem; padding-right: 1rem;` |
| `container-lg`   | 1024px | `max-width: 1024px; margin-left: auto; margin-right: auto; padding-left: 1rem; padding-right: 1rem;` |
| `container-xlg`  | 1280px | `max-width: 1280px; margin-left: auto; margin-right: auto; padding-left: 1rem; padding-right: 1rem;` |
| `container-xxlg` | 1536px | `max-width: 1536px; margin-left: auto; margin-right: auto; padding-left: 1rem; padding-right: 1rem;` |


### Width

You can apply width using fixed rem-based values (`xxs` → `xxxlg`) or functional macros (`full`, `fit`, `max`, `screen`).

#### Values

| Width  | Value (rem) | Value (px) | CSS |
|--------|-------------|------------|-----|
| xxs    | 0.5rem      | 8px        | `width: 0.5rem;` |
| xs     | 1rem        | 16px       | `width: 1rem;` |
| sm     | 1.5rem      | 24px       | `width: 1.5rem;` |
| md     | 2rem        | 32px       | `width: 2rem;` |
| lg     | 2.5rem      | 40px       | `width: 2.5rem;` |
| xlg    | 3rem        | 48px       | `width: 3rem;` |
| xxlg   | 3.5rem      | 56px       | `width: 3.5rem;` |
| xxxlg  | 4rem        | 64px       | `width: 4rem;` |

#### Macros

| Macro  | CSS |
|--------|------|
| full   | `width: 100%;` |
| fit    | `width: fit-content;` |
| max    | `width: max-content;` |
| screen | `width: 100vw;` |