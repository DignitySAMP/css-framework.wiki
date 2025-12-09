The width module contains macros for width manipulation. You can apply width using fixed rem-based values (`xxs` => `xxxlg`)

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

Or additionally, use functional macros (`full`, `fit`, `max`, `screen`, `auto`).

| Macro  | CSS |
|--------|------|
| full   | `width: 100%;` |
| fit    | `width: fit-content;` |
| max    | `width: max-content;` |
| screen | `width: 100vw;` |
| auto | `width: auto;` |