# Templates

Ready-to-use project setups that follow these conventions.

!!! note "Planned"

    The [goessl/templates](https://github.com/goessl/templates) repository
    will be absorbed into this one.

## Python

[Copier](https://copier.readthedocs.io/) templates:

| Template    | For                                   | Command                                  |
| ----------- | ------------------------------------- | ---------------------------------------- |
| `module`    | Single file package                   | `python -m copier copy module NAME`      |
| `package`   | Package                               | `python -m copier copy package NAME`     |
| `extension` | C extension with Python fallback      | `python -m copier copy extension NAME`   |

Run from the templates folder, then answer the questionnaire
(description, module name, author, year, MkDocs yes/no).

Every template contains `README.md`, `LICENSE`, `.gitignore`, `pyproject.toml`,
`py.typed`, a test file and optionally `mkdocs.yml`, `index.md` & `mathjax.js`.
See [Packaging](languages/python/packaging.md) for the resulting layout.

## Planned

- [ ] Java NetBeans project (application & library)
- [ ] C++ Code::Blocks project
- [ ] LaTeX report (from [labor](https://github.com/goessl/labor))
- [ ] MkDocs documentation without Python package (like this site)
