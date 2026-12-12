# Python

## Version

- [CPython](https://www.python.org/), current release (3.14).
- New syntax is welcome: type parameter lists `def f[T](...)`, `X|None`, `:=`.

!!! question "Open"

    `requires-python` is `>=3.12` in the templates but `>=3.14` in linalg. See [D14](../../open-decisions.md#d14-python-version-policy).

## Module layout

Docstring, imports, `__all__`, code; separated by three blank lines.

```python
"""Triangular decompositions."""



import numpy as np
from numpy.typing import ArrayLike, NDArray
from .util import swap_rows, swap_columns



__all__ = (
    'is_perm', 'is_tril', 'is_triu',
    'lu_sanitise', 'lu_cost', 'lu_announce', 'lu'
)



def is_perm(P: ArrayLike) -> bool:
    ...
```

- Every module has a one-line docstring.
- `__all__` is a tuple; one function family per line.
- A package `__init__.py` is the package docstring (with a short example) plus star imports of its modules:

    ````python
    """Linear algebra with scalar object support & progress visualisation.
    
    ```python
    >>> from linalg import *
    >>> c = vadd(a, b, progress=True)
    ```
    """
    
    from .blas import *
    from .gauss import *
    ````

## Imports

- `from module import name1, name2` for what is used; `import numpy as np`.
- Star imports only in `__init__.py` re-exports and in tests.

!!! question "Open"

    The order of import groups varies. See [D15](../../open-decisions.md#d15-python-import-order).

## Strings

- Single quotes for strings: `'A must be two dimensional'`.
- Triple double quotes for docstrings; `r"""` when it contains backslashes (LaTeX).
- f-strings for formatting.

## Type hints

- Annotate every public function.
- Inputs as general as possible (`ArrayLike`, `Iterable`), outputs concrete (`NDArray`, `tuple`).
- Unions with `|`, generics with type parameter lists:

```python
def lu[T](A: NDArray[T], *, progress: Progress) \
        -> tuple[NDArray[T],NDArray[T]]:
```

!!! question "Open"

    Spacing varies: `a: T` / `a:T`, `dict[str,int]`, `n: int=1`. See [D16](../../open-decisions.md#d16-python-type-hint-spacing).

## Functions

- Options after `*` are keyword-only: `def lu(A, *, progress)`.
- Validate & convert arguments first, then compute:

```python
P = np.asarray(P)
if not (P.ndim==2 and P.shape[0]==P.shape[1]):
    raise ValueError('P must be two dimensional and square')

return ...
```

- Error messages start with the offending argument, no final period.
- In-place variants mutate and return their argument (`veciadd(v, w) -> v`).
- Naming: see [Naming](../../general/naming.md#function-families).

## Classes

- `__slots__` for small value classes.
- Members grouped under [section comments](../../general/comments.md#section-headers):
  class methods & constructor first, then `#container`, `#utility`, ...

## Testing

- [pytest](https://docs.pytest.org/), files `tests/test_<module>.py`, functions `test_<function>`.
- Plain `assert`s; tests grouped by section comments like the module.
- Several implementations of the same function (Python & C) are tested with one parametrised test:

```python
implementations = [
    pytest.param(foo, id='default'),
    pytest.param(py_foo, id='python'),
    pytest.param(c_foo, id='c', marks=pytest.mark.skipif(not has_c, reason='C extension not built'))
]

@pytest.mark.parametrize('func', implementations)
def test_foo(func):
    assert func(2, 3) == 5
```

- Run with `python -m pytest`.

## See also

- [Packaging](packaging.md)
- [Docstrings](docstrings.md)
