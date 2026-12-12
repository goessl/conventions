# Git

## Branches

| Branch     | Use                                                              |
| ---------- | ---------------------------------------------------------------- |
| `main`     | Default branch; work is committed here directly                  |
| `gh-pages` | Built documentation webpage, written by `mkdocs gh-deploy` only  |
| others     | Short lived experiments (`gen`, `claude/...`); delete when merged |

## Commits

- One commit per finished topic.
- The message lists what changed, comma separated, `&` before the last item:

    ```text
    rank, ref_gauss, zero/one parameter, edge cases
    gauss, sanitiser, progress checks everything, documentation
    Removed C extension. Split operationcounter/iteration
    ```

- A version bump may be the prefix: `13.0: Coarse Typing`.

!!! question "Open"

    Messages vary in form, language & tense. See [D21](../open-decisions.md#d21-commit-messages).

## Never commit

- Build output, IDE-private files & local settings, see [.gitignore](repository.md#gitignore).
- Secrets.
