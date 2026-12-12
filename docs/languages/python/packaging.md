# Packaging

## Layout

```text
name/
│   .gitattributes
│   .gitignore              github/gitignore Python.gitignore
│   LICENSE
│   README.md
│   pyproject.toml
│   mkdocs.yml              optional, see MkDocs
│
├───name/
│       __init__.py         package docstring & star imports
│       module.py
│       py.typed            marks the package as typed
│
├───tests/
│       test_module.py
│
└───docs/
        index.md
        module.md
        mathjax.js
```

- Flat layout: the package folder sits next to `pyproject.toml`.
- A single-module project puts `name.py` & `test_name.py` directly into the root.

!!! question "Open"

    PyPA recommends a `src/` layout. See [D13](../../open-decisions.md#d13-python-layout).

## pyproject.toml

Only `pyproject.toml`; no `setup.py`, `setup.cfg` or `requirements.txt`.

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "name"
version = "0.9"
description = "One sentence description."
readme = "README.md"
requires-python = ">=3.12"
license = "MIT"
license-files = ["LICEN[CS]E*"]
authors = [
  {name="Sebastian Gössl", email="..."}
]
dependencies = [
  "numpy"
]

[project.urls]
Homepage = "https://github.com/goessl/name"
Documentation = "https://goessl.github.io/name"
Repository = "https://github.com/goessl/name.git"

[project.optional-dependencies]
test = ["pytest"]
```

- Build backend: [hatchling](https://hatch.pypa.io/) for pure Python, [setuptools](https://setuptools.pypa.io/) for C extensions.
- Licence acc. to [PEP 639](https://peps.python.org/pep-0639/): `license` expression & `license-files`.
- Test dependencies in the optional `test` group.
- Order of the tables acc. to the [pyproject.toml specification](https://packaging.python.org/en/latest/specifications/pyproject-toml/).

## Dependencies

- Own packages are not on PyPI; they are installed from GitHub:

    ```toml
    [tool.hatch.metadata]
    allow-direct-references = true
    
    [project]
    dependencies = [
      "iteration @ git+https://github.com/goessl/iteration.git"
    ]
    ```

- No upper version bounds.

## C extensions

A C implementation with a pure Python fallback:

```text
name/
    __init__.py             imports _name, falls back to _pyname
    _name.pyi               typing stub of the C module
    _namemodule.c           C implementation
    _pyname.py              Python implementation
    py.typed
```

```python
try:
    from ._name import *
    _C_EXTENSION = True
except ModuleNotFoundError as e:
    import warnings
    warnings.warn(
        "C extension _name not available. Falling back to pure Python implementation _pyname (slower): " + str(e),
        ImportWarning,
        stacklevel = 1
    )
    from ._pyname import *
    _C_EXTENSION = False
```

```toml
[[tool.setuptools.ext-modules]]
name = "name._name"
sources = ["name/_namemodule.c"]
py-limited-api = true
```

- Built against the [limited API](https://docs.python.org/3/c-api/stable.html).
- Both implementations are tested with the same tests, see [Testing](index.md#testing).
- C style: see [C/C++](../c-cpp.md).

## Installation

```console
pip install git+https://github.com/goessl/name.git
```

For development, from the repository root:

```console
python -m pip install -e ".[test]"
```

## Templates

New projects are created from the [templates](../../templates.md).
