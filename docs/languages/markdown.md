# Markdown

Markdown is written for [MkDocs Material](../tools/mkdocs.md) and GitHub.

## Basics

- ATX headings (`#`), one `#` heading per page.
- Lists with `-`, task lists with `- [ ]` / `- [x]`.
- Fenced code blocks always with a language.
- Shell commands in `console` blocks, without prompt.

!!! question "Open"

    - Some READMEs use `bash` for commands. See [D23](../open-decisions.md#d23-shell-code-fence).
    - Line wrapping varies. See [D22](../open-decisions.md#d22-markdown-line-wrapping).

## Math

- Inline math in `$...$`.
- Display math in `$$` on their own lines, contents indented by 4 spaces.
- Side conditions separated with `\qquad`.
- Derivations in `aligned`, with the justification of each step in an extra column `&&\mid`:

```latex
$$
    \begin{aligned}
        \int_\Omega|\phi_k(x)|^2\,\mathrm{d}^dx &= \int_\Omega n(x)|u_k(x)|^2\,\mathrm{d}^dx &&\mid |u|=1 \ \Rightarrow \ |u_k|^2\leq1 \\
        &\leq \int_\Omega n(x)\,\mathrm{d}^dx \\
        &< \infty
    \end{aligned}
$$
```

- Differentials upright with a thin space: `\,\mathrm{d}x`.
- Notation is fixed per project in a `conventions.md` page.

## Admonitions

| Use        | Syntax                                     |
| ---------- | ------------------------------------------ |
| Results    | `!!! tip "Title"`                          |
| Proofs     | `??? note "Proof"` (collapsed)             |
| Notes      | `!!! note`                                 |
| Open items | `TODO: ...` as plain text                  |

## Files & navigation

- Page files in `snake_case.md`, grouped in folders by topic.
- The navigation is set explicitly in `mkdocs.yml`; page titles come from the `#` heading.
