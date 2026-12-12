# Naming

## Overview

| Thing                | Java                         | Python                                 | LaTeX                          |
| -------------------- | ---------------------------- | -------------------------------------- | ------------------------------ |
| Project / repository | `PascalCase` (`BetterSwing`) | `lowercase` (`linalg`), `kebab-case` if needed (`challenge-question`) | `lowercase` (`labor`) |
| Package / module     | `lowercase` (`betterswing.collections`) | `lowercase` (`hilbertspace`), `snake_case` if needed (`multilinear_sparse`) | `lowercase.sty` |
| Class                | `PascalCase`                 | `PascalCase`                           |                                |
| Method / function    | `camelCase`                  | `lowercase` API families, `snake_case` helpers | `lowercase` macros (`\laboratorynumber`) |
| Variable             | `camelCase`                  | `snake_case`, math symbols             |                                |
| Constant             | `UPPER_SNAKE`                | `UPPER_SNAKE`                          |                                |
| Test                 | `TestClassName`              | `test_function`                        |                                |
| Label                |                              |                                        | `eq:`, `fig:`, `tab:` prefix   |

## Projects & packages

- The main package is the project name in lowercase:
  `BetterSwing` → `betterswing`, `Genealogy` → `genealogy`, `linalg` → `linalg`.
- Sub-packages group by feature: `betterswing.images`, `genealogy.person`, `vector.sparse`.
- A Python distribution may have a short import name: `challenge-question` → `cq`.

## Function families

Related functions share a prefix, like `numpy`:

| Prefix | Meaning                                       | Example       |
| ------ | --------------------------------------------- | ------------- |
| `vec`  | dense, returns a new object                   | `vecadd`      |
| `veci` | in-place (like `__iadd__`)                    | `veciadd`     |
| `vecl` | lazy (generators)                             | `vecladd`     |
| `vecs` | sparse (`dict`)                               | `vecsadd`     |
| `ten`  | tensors                                       | `tenadd`      |

Companion functions add a suffix: `lu`, `lu_sanitise`, `lu_cost`, `lu_announce`.

## Math symbols

Mathematical code uses the symbols of the formula:

- capital single letters for matrices: `A`, `L`, `U`, `P`, `Q`,
- lowercase single letters for vectors & scalars: `v`, `w`, `x`, `f`,
- `i`, `j`, `k` for indices, `n`, `m`, `M`, `N` for dimensions,
- `vi`, `wi` for components.

## Swing components

Type prefix + purpose: `btAdd`, `tfUrl`, `miPersonAdd`. Full table on the [Swing](../languages/java/swing.md#component-names) page.

## Language

Names are English and use British spelling: `visualise`, `sanitise`, `parallelised`.
See [Writing](writing.md).
