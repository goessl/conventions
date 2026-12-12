# Docstrings

[NumPy style](https://numpydoc.readthedocs.io/en/latest/format.html),
rendered by [mkdocstrings](https://mkdocstrings.github.io/python/) on the [documentation webpage](../../tools/mkdocs.md).

## Structure

1. Summary: one line, imperative, ends with a period: `Return the LU decomposition.`
2. Math: the result as formula (vector notation if possible, else index notation),
   with domain & codomain.
3. More information: behaviour, efficiency, caveats.
4. Sections, in this order:

| Section      | Content                                                         |
| ------------ | --------------------------------------------------------------- |
| `Parameters` | Name, type & description of each parameter                      |
| `Returns`    | Name, type & description of each return value                   |
| `Raises`     | Exceptions & when                                               |
| `Complexity` | Number of scalar operations                                     |
| `Notes`      | Derivations & design choices                                    |
| `Edge cases` | Behaviour for empty, zero or degenerate input                   |
| `See also`   | Related functions, as cross-reference list                      |
| `References` | External sources, as link list                                  |

`Complexity`, `Edge cases`, `See also` & `References` are rendered as custom admonitions,
see [MkDocs](../../tools/mkdocs.md#custom-admonitions).

## Example

```python
@visualisable(lu_announce, lu_sanitise)
def lu[T](A: NDArray[T], *, progress: Progress) \
        -> tuple[NDArray[T],NDArray[T]]:
    r"""Return the LU decomposition.
    
    $$
        L, U \qquad A=LU
    $$
    
    Transformation happens in-place.
    
    Don't use with data types that don't divide exactly.
    
    Parameters
    ----------
    A : numpy.typing.ArrayLike
        Matrix.
    progress : Iterable[str]|bool|Progress = False
        Progress visualisation specification.
    
    Returns
    -------
    L : numpy.typing.NDArray
        Lower triangular factor.
    U : numpy.typing.NDArray
        Upper triangular factor.
    
    Raises
    ------
    ZeroDivisionError
        When a zero pivot can not be permutated away.
    
    Complexity
    ----------
    With $m=\min\{M, N\}, \ n=\max\{M, N\}$ there will be
    
    - $\frac{m(m-1)n}{2}$ scalar subtractions (`sub`),
    - $\frac{m(m-1)n}{2}$ scalar multiplications (`mul`) &
    - $\frac{m(m-1)}{2}$ scalar true divisions (`truediv`).
    
    See also
    --------
    - [`lu_cost`][linalg.triangular.lu_cost]
    
    References
    ----------
    - [Wikipedia - LU decomposition](https://en.wikipedia.org/wiki/LU_decomposition)
    """
```

## Math

- Display math in `$$` blocks, contents indented by 4 spaces; inline math in `$...$`.
- Side conditions & domains separated with `\qquad`:
  `\mathbb{K}^m\times\mathbb{K}^n\to\mathbb{K}^{\max\{m, n\}}`.
- More in [Markdown](../markdown.md#math).

## Complexity

Count scalar operations by name, with the operator's dunder name in backticks:

```text
For two vectors of lengths $n$ & $m$ there will be

- $\min\{n, m\}$ scalar additions (`add`).
```

## Links

- Cross references (mkdocstrings): ``[`name`][package.module.name]``.
- External: `[Source - Title](url)`, e.g. `[Wikipedia - Hermite polynomials - Recursion relation](...)`.

## Short docstrings

Helper & companion functions get a one-line docstring and a `See also` back to the main function:

```python
def lu_announce(A: NDArray) -> dict[str,int]:
    """`lu` announcer.
    
    See also
    --------
    - [`lu`][linalg.triangular.lu]
    """
```

!!! question "Open"

    Parameter types are written in some projects and left to the annotations in others. See [D18](../../open-decisions.md#d18-docstring-parameter-types).
