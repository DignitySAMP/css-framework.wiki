The height module contains macros for height manipulation. You can apply width using fixed rem-based values (`xxs` => `xxxlg`)

| Height  | Value (rem) | Value (px) | CSS |
|--------|-------------|------------|-----|
| xxs    | 0.5rem      | 8px        | `height: 0.5rem;` |
| xs     | 1rem        | 16px       | `height: 1rem;` |
| sm     | 1.5rem      | 24px       | `height: 1.5rem;` |
| md     | 2rem        | 32px       | `height: 2rem;` |
| lg     | 2.5rem      | 40px       | `height: 2.5rem;` |
| xlg    | 3rem        | 48px       | `height: 3rem;` |
| xxlg   | 3.5rem      | 56px       | `height: 3.5rem;` |
| xxxlg  | 4rem        | 64px       | `height: 4rem;` |

Or additionally, use functional macros (`full`, `fit`, `max`, `screen`, `auto`).

| Macro  | CSS |
|--------|------|
| full   | `height: 100%;` |
| fit    | `height: fit-content;` |
| max    | `height: max-content;` |
| screen | `height: 100vw;` |
| auto | `height: auto;` |