# Open decisions

Inconsistencies between projects and conflicts with best practice.
Each has a recommendation; once decided, the rule moves to its page and the entry here is removed.

## Overview

| ID                                              | Topic                              | Recommendation                                |
| ----------------------------------------------- | ---------------------------------- | --------------------------------------------- |
| [D1](#d1-python-formatter)                      | Python formatter                   | Lint only, no auto-formatter                  |
| [D2](#d2-three-blank-lines)                     | Three blank lines                  | Keep                                          |
| [D3](#d3-comment-marker-spacing)                | `#x` vs `# x`                      | `# x`                                         |
| [D4](#d4-whitespace-on-blank-lines)             | Whitespace on blank lines          | Remove                                        |
| [D5](#d5-line-endings)                          | Line endings                       | LF everywhere                                 |
| [D6](#d6-line-length)                           | Line length                        | Soft 80, hard 120 for code                    |
| [D7](#d7-java-version)                          | Java version                       | Current LTS, unless Java 8 is needed          |
| [D8](#d8-java-build-system)                     | Ant vs. Maven                      | Keep Ant for now                              |
| [D9](#d9-unchecked-exceptions-in-throws)        | Unchecked exceptions in `throws`   | Javadoc `@throws` instead                     |
| [D10](#d10-javadoc)                             | Javadoc                            | For public API of libraries                   |
| [D11](#d11-java-tests)                          | Java tests                         | JUnit for logic, manual demos for GUIs        |
| [D12](#d12-java-gitignore)                      | Java `.gitignore`                  | One combined file, untrack committed files    |
| [D13](#d13-python-layout)                       | Flat vs. `src/` layout             | Keep flat                                     |
| [D14](#d14-python-version-policy)               | `requires-python`                  | Oldest version actually needed                |
| [D15](#d15-python-import-order)                 | Import order                       | stdlib, third-party, local                    |
| [D16](#d16-python-type-hint-spacing)            | Type hint spacing                  | PEP 8                                         |
| [D17](#d17-python-line-continuation)            | Backslash continuation             | Parentheses                                   |
| [D18](#d18-docstring-parameter-types)           | Types in docstrings                | Omit, use annotations                         |
| [D19](#d19-commented-out-code)                  | Commented-out code                 | Delete                                        |
| [D20](#d20-versioning)                          | Versioning                         | SemVer & tags                                 |
| [D21](#d21-commit-messages)                     | Commit messages                    | English, imperative summary                   |
| [D22](#d22-markdown-line-wrapping)              | Markdown line wrapping             | One sentence per line                         |
| [D23](#d23-shell-code-fence)                    | `console` vs. `bash`               | `bash`/`powershell`, no prompt                |
| [D24](#d24-image-folder-name)                   | `nudes/`                           | `images/`                                     |
| [D25](#d25-ternary-line-breaks)                 | Ternary line breaks                | Before `?` & `:`                              |
| [D26](#d26-yaml-indentation)                    | YAML indentation                   | 2 spaces                                      |

## Formatting

### D1: Python formatter

- **Now:** no formatter; [precedence spacing](general/formatting.md#operators) by hand.
- **Best practice:** an auto-formatter (`ruff format`, black).
  It would rewrite `M*(M-1)*N//2` to `M * (M - 1) * N // 2` and `A[i+1:, i]` to `A[i + 1 :, i]`.
- **Recommendation:** lint only (`ruff check`) with a chosen rule set.
  Precedence spacing is allowed by PEP 8 and reads better in math code.
- **Decision:** open

### D2: Three blank lines

- **Now:** three blank lines between sections, in all languages.
- **Best practice:** PEP 8 & most formatters allow at most two (ruff `E303`).
- **Recommendation:** keep. It structures long files well;
  ruff can ignore `E303`, clang-format keeps up to 3 (`MaxEmptyLinesToKeep: 3`).
- **Decision:** open

### D3: Comment marker spacing

- **Now:** `#comment`, `//comment`, `%comment`.
- **Best practice:** every style guide wants a space (`# comment`; ruff `E262`/`E265`).
- **Recommendation:** switch to `# comment`. Cheap, ruff fixes it automatically.
- **Decision:** open

### D4: Whitespace on blank lines

- **Now:** about half of the blank lines inside blocks keep their indentation (NetBeans default).
- **Best practice:** no trailing whitespace at all (ruff `W293`).
- **Recommendation:** remove; `trim_trailing_whitespace = true` in an `.editorconfig`.
- **Decision:** open

### D5: Line endings

- **Now:** `* text=auto`; working copies mix CRLF & LF, sometimes in one project.
- **Recommendation:** LF everywhere: `* text=auto eol=lf` in `.gitattributes` and `end_of_line = lf` in an `.editorconfig`.
- **Decision:** open

### D6: Line length

- **Now:** aim for 80; lines up to 237 characters exist.
- **Best practice:** a hard limit (PEP 8: 79, ruff: 88, Google Java: 100).
- **Recommendation:** soft 80, hard 120 for code; formulas in docstrings & Markdown exempt.
  To check: ruff's `E501` also counts docstring lines.
- **Decision:** open

### D25: Ternary line breaks

- **Now:** `?` sometimes ends a line, sometimes starts the next.
- **Recommendation:** break before `?` and `:`, like all other [operators](general/formatting.md#line-breaks).
- **Decision:** open

### D26: YAML indentation

- **Now:** `mkdocs.yml` uses 2 spaces, `copier.yml` 4.
- **Recommendation:** 2 spaces for all YAML.
- **Decision:** open

## Java

### D7: Java version

- **Now:** Java 8 (2014).
- **Best practice:** the current LTS (25): `var`, records, switch expressions, text blocks, ...
- **Recommendation:** current LTS for new projects, unless they must run on an old JRE.
- **Decision:** open

### D8: Java build system

- **Now:** NetBeans Ant projects, libraries copied into `lib/`.
- **Best practice:** Maven or Gradle with dependencies from Maven Central.
- **Recommendation:** keep Ant for now (simple, NetBeans native, matches `src/` & `test/`).
  Reconsider when adding Checkstyle.
- **Decision:** open

### D9: Unchecked exceptions in throws

- **Now:** `throws NullPointerException, IllegalArgumentException`.
- **Best practice:** document unchecked exceptions with Javadoc `@throws`, keep them out of the `throws` clause
  (Effective Java, Item 74).
- **Recommendation:** move them into Javadoc together with [D10](#d10-javadoc).
- **Decision:** open

### D10: Javadoc

- **Now:** almost none.
- **Recommendation:** Javadoc for the public API of libraries (BetterSwing): every class, every non-trivial method.
  Applications only where not obvious.
- **Decision:** open

### D11: Java tests

- **Now:** `TestXxx` classes with `main` to try components by hand; JUnit is set up but unused.
- **Recommendation:** JUnit tests for logic (models, collections, codecs),
  manual `main` demos only for visual components.
- **Decision:** open

### D12: Java gitignore

- **Now:** BetterSwing uses a NetBeans `.gitignore`, Genealogy GitHub's `Java.gitignore`.
    - BetterSwing commits `nbproject/private/`.
    - Genealogy commits `build/`, `dist/` & `nbproject/private/`,
      and its `*.jar` rule keeps `lib/` out, so a fresh clone misses JUnit.
- **Recommendation:** one combined `.gitignore` (NetBeans part + Java part without `*.jar`)
  and `git rm -r --cached build dist nbproject/private`.
- **Decision:** open

## Python

### D13: Python layout

- **Now:** flat layout.
- **Best practice:** PyPA [recommends](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/) `src/`,
  so tests can't accidentally import the local folder instead of the installed package.
- **Recommendation:** keep flat; packages are installed from Git, not built & uploaded.
- **Decision:** open

### D14: Python version policy

- **Now:** `>=3.12` in templates, `>=3.14` in linalg.
- **Recommendation:** the oldest version whose features are actually used
  (3.12 for `def f[T]`), checked with ruff's `target-version`.
- **Decision:** open

### D15: Python import order

- **Now:** varies (`numpy`, then local, then `typing`).
- **Best practice:** PEP 8 groups: standard library, third-party, local; separated by a blank line.
- **Recommendation:** PEP 8 order, sorted automatically by ruff (`I` rules).
- **Decision:** open

### D16: Python type hint spacing

- **Now:** `a: T` (new) & `a:T` (old), `dict[str,int]`, `n: int=1`, `X|None`.
- **Best practice:** PEP 8: `a: T`, `dict[str, int]`, `n: int = 1`.
- **Recommendation:** PEP 8.
- **Decision:** open

### D17: Python line continuation

- **Now:** backslashes, e.g. before a wrapped return annotation.
- **Best practice:** PEP 8 prefers implied continuation inside parentheses.
- **Recommendation:** parentheses:

    ```python
    def lu[T](
            A: NDArray[T], *, progress: Progress
    ) -> tuple[NDArray[T], NDArray[T]]:
    ```

- **Decision:** open

### D18: Docstring parameter types

- **Now:** linalg & vector write types (`A : numpy.typing.ArrayLike`), challenge-question only names.
- **Recommendation:** only names; mkdocstrings shows the annotations.
  Write a type only where it differs from the annotation (e.g. decorated functions).
- **Decision:** open

## Project

### D19: Commented-out code

- **Now:** whole methods kept in `/* ... */`.
- **Recommendation:** delete; Git keeps the history.
  Keep only [readable reference code](general/comments.md#readable-reference-code).
- **Decision:** open

### D20: Versioning

- **Now:** `MAJOR.MINOR`, no tags, no rule when to bump.
- **Best practice:** [Semantic Versioning](https://semver.org/) `MAJOR.MINOR.PATCH` and a Git tag per release.
- **Recommendation:** SemVer; tag releases `v1.2.0`, so they can be installed with `@v1.2.0`.
- **Decision:** open

### D21: Commit messages

- **Now:** comma separated topic lists, sometimes version prefixes, sometimes German or mood messages.
- **Best practice:** a short (≤ 50 characters) imperative summary, optional body after a blank line.
- **Recommendation:** English, imperative, capitalised: `Add gram_schmidt`, `Fix rank for empty matrices`.
- **Decision:** open

## Markdown & LaTeX

### D22: Markdown line wrapping

- **Now:** long lines in some files, wrapped at ~80 in others.
- **Recommendation:** one sentence per line: readable diffs, no rewrapping.
- **Decision:** open

### D23: Shell code fence

- **Now:** `console` in templates, `bash` in challenge-question.
- **Note:** the `console` lexer expects `$` prompts; without them nothing is highlighted.
- **Recommendation:** `bash` (or `powershell` for Windows only commands), without prompt.
- **Decision:** open

### D24: Image folder name

- **Now:** `nudes/`, `cover_nudes/`, `readme_nudes/`.
- **Recommendation:** `images/`. Clearer for others, and no surprises in shared or school contexts.
- **Decision:** open
