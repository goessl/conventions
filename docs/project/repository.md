# Repository

One project per repository, hosted on GitHub under `goessl`.

## Root files

Every repository has

| File             | Content                                                                          |
| ---------------- | -------------------------------------------------------------------------------- |
| `README.md`      | See [README](#readme)                                                            |
| `LICENSE`        | MIT, see [Licence](#licence)                                                     |
| `.gitignore`     | From [github/gitignore](https://github.com/github/gitignore) + additions, see [.gitignore](#gitignore) |
| `.gitattributes` | `* text=auto`, see [Files](../general/files.md#line-endings)                    |

plus the language specific files:
[Java](../languages/java/netbeans.md#files),
[Python](../languages/python/packaging.md#layout),
[LaTeX](../languages/latex.md#setup).

## README

````markdown
# name

One sentence description.
```python
>>> from name import foo
>>> foo(2, 3)
5
```

## Installation

```console
pip install git+https://github.com/goessl/name.git
```

## Usage

**Enjoy the [documentation webpage](https://goessl.github.io/name).**

## Roadmap

- [x] Deploy
- [ ] Production
- [x] Ballin

## License (MIT)

Copyright (c) 2026 Sebastian Gössl

Permission is hereby granted, ...
````

- The description is the same everywhere: README, `pyproject.toml`, `mkdocs.yml`, GitHub.
- A short code example right below the description shows what the project does.
- Without a documentation webpage, Usage explains the usage directly.
- Optional sections: `Building` (how to build docs & packages), `Design choices`.
- The Roadmap is a task list. The last item is always `Ballin`.
- The licence is repeated in full at the end.

## Licence

- [MIT](https://choosealicense.com/licenses/mit/) for everything.
- `Copyright (c) <first year>-<current year> Sebastian Gössl`, e.g. `2022-2026`.
- Co-authors are added with `&`: `Copyright (c) 2021 Sebastian Gössl & Co-Author`.

## .gitignore

- Start from the language template of [github/gitignore](https://github.com/github/gitignore)
  (e.g. `Python.gitignore`).
- Add `.claude/settings.local.json` (local Claude Code permissions).
- Never commit build output (`build/`, `dist/`, `site/`) or IDE-private files (`nbproject/private/`).

!!! question "Open"

    The Java projects use two different `.gitignore`s and both commit files they shouldn't.
    See [D12](../open-decisions.md#d12-java-gitignore).

## Documentation

- Projects with a public API get a documentation webpage, built with [MkDocs](../tools/mkdocs.md)
  and hosted on GitHub Pages: `https://goessl.github.io/<name>`.
- The docs sources live in `docs/`, the configuration in `mkdocs.yml`.

## Versions

- Two components: `MAJOR.MINOR` (`0.9`, `1.0`, `1.11`, `13.0`).
- New projects start at `0.9`; `1.0` is the first usable release.

!!! question "Open"

    No tags, no rule when to bump which number. See [D20](../open-decisions.md#d20-versioning).
