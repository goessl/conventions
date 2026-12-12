# MkDocs

Documentation webpages are built with [MkDocs](https://www.mkdocs.org/),
the [Material](https://squidfunk.github.io/mkdocs-material/) theme and,
for Python API docs, [mkdocstrings](https://mkdocstrings.github.io/).

!!! question "Planned"

    Switch to [Zensical](https://zensical.org/), see
    [The Slow Collapse of MkDocs](https://fpgmaas.com/blog/collapse-of-mkdocs/).

## Layout

```text
mkdocs.yml
docs/
    index.md                landing page (README content + overview)
    module.md               one page per module
    mathjax.js
    stylesheets/            custom admonitions
```

A module page only contains the mkdocstrings directive:

```markdown
# triangular

::: linalg.triangular
```

## mkdocs.yml

Filtered version of [squidfunk/mkdocs-material - mkdocs.yml](https://github.com/squidfunk/mkdocs-material/blob/master/mkdocs.yml).

```yaml
site_name: name
site_url: https://goessl.github.io/name/
site_author: Sebastian Gössl
site_description: One sentence description.

repo_name: goessl/name
repo_url: https://github.com/goessl/name

copyright: Copyright &copy; 2026 Sebastian Gössl

theme:
  name: material
  features:
    - navigation.footer
  palette:
    - media: "(prefers-color-scheme)"
      toggle:
        icon: material/brightness-auto
        name: Switch to dark mode
    - media: "(prefers-color-scheme: dark)"
      scheme: slate
      toggle:
        icon: material/brightness-4
        name: Switch to light mode
    - media: "(prefers-color-scheme: light)"
      scheme: default
      toggle:
        icon: material/brightness-7
        name: Switch to system preference

plugins:
  - search
  - mkdocstrings:
      default_handler: python
      handlers:
        python:
          options:
            show_root_toc_entry: false
            show_symbol_type_heading: true
            members_order: source
            group_by_category: false
            docstring_style: numpy
            show_signature_annotations: true

extra:
  social:
    - icon: fontawesome/brands/github
      link: https://github.com/goessl/
      name: goessl on Github
    - icon: fontawesome/brands/instagram
      link: https://instagram.com/lordgoessl/
      name: lordgoessl on Instagram

markdown_extensions:
  - admonition
  - pymdownx.arithmatex:
      generic: true
  - pymdownx.details
  - pymdownx.highlight
  - pymdownx.inlinehilite
  - pymdownx.superfences
  - pymdownx.tasklist:
      custom_checkbox: true

extra_css:
  - stylesheets/complexity.css

extra_javascript:
  - mathjax.js
  - https://unpkg.com/mathjax@3/es5/tex-mml-chtml.js

nav:
  - Home: index.md
  - module.md
```

- Automatic, dark & light mode.
- Math with [MathJax](https://squidfunk.github.io/mkdocs-material/reference/math/#mathjax) (`mathjax.js` & `arithmatex`).
- Code highlighting, task lists & admonitions (`details` for collapsible ones).

## Custom admonitions

Unknown numpy docstring sections (`Complexity`, `Edge cases`, `See also`, `References`)
are rendered as admonitions of the same name.
Each gets a stylesheet with its own colour & icon, after
[Material - Custom admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/#custom-admonitions):

| Section      | Stylesheet       |
| ------------ | ---------------- |
| `Complexity` | `complexity.css` |
| `Edge cases` | `edge-cases.css` |
| `See also`   | `see-also.css`   |
| `References` | `references.css` |

## Commands

See [Commands](commands.md#mkdocs).
