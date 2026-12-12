# Formatting

Rules for all languages.
Language pages only list deviations and additions.

## Indentation

- Indent with **4 spaces**, never tabs.
- Configuration & web files (YAML, JSON, TOML arrays, JavaScript, CSS) use **2 spaces**.
- Continuation lines get a **double indent** (8 spaces).

```java
public Column(
        final String name,
        final Class<V> type)
        throws NullPointerException {
```

```python
def lu[T](A: NDArray[T], *, progress: Progress) \
        -> tuple[NDArray[T],NDArray[T]]:
```

!!! question "Open"

    `copier.yml` files use 4 spaces. See [D26](../open-decisions.md#d26-yaml-indentation).

## Blank lines

| Where                                                                              | Blank lines |
| ---------------------------------------------------------------------------------- | ----------- |
| Between top-level sections (docstring, imports, constants, fields, constructors, methods, ...) | 3 |
| Between groups of related functions or methods                                     | 2           |
| Between functions or methods of one group                                          | 1           |
| Inside a function, between logical steps (checks, computation, return)             | 1           |

```python
"""Triangular decompositions."""



import numpy as np



__all__ = ('is_tril', 'is_triu', 'lu_cost', 'lu')



def is_tril(L):
    ...

def is_triu(U):
    ...


def lu_cost(M, N):
    ...

def lu(A):
    ...
```

- No blank line directly after an opening brace or signature,
  except after a wrapped signature (see [Java](../languages/java/index.md#wrapping)).
- Files end with exactly one newline.

!!! question "Open"

    - Three blank lines exceed what most formatters allow. See [D2](../open-decisions.md#d2-three-blank-lines).
    - Blank lines inside blocks currently keep their indentation whitespace (editor default). See [D4](../open-decisions.md#d4-whitespace-on-blank-lines).

## Line length

- Aim for **80 characters**.
- Longer lines are accepted where breaking would hurt readability: formulas, URLs, tables, signatures with long type hints.

!!! question "Open"

    No hard limit yet. See [D6](../open-decisions.md#d6-line-length).

## Operators

Spacing shows precedence:
the operators that split an expression at the top level get spaces,
the sub-expressions are written tight.

```python
return M*(M-1)*N//2
assert vecitrim(v)==v and v==[]
L[i+1:, i] = vtruediv(A[i+1:, i], A[i, i], progress=progress)
factors = np.sqrt(2**j * spyfactorial(j) * np.sqrt(np.pi))
```

```java
return height>0 && width>0 ? new Dimension(height, width) : null;
list.add(-(index+1), entry);
final double scale = Math.min((double)panelHeight/imageHeight, (double)panelWidth/imageWidth);
```

- Assignments (`=`, `+=`, `:=`, ...) are always spaced.
- A lone comparison is spaced: `if(index < 0)`, `if L.ndim != 2:`.
- Keyword arguments & defaults are tight: `f(x, progress=progress)`, `n: int=1`.
- Unary operators are tight: `-x`, `!flag`.
- Casts are tight: `(int)key`, `(Graphics2D)g.create()`.
- A comma is followed by one space, never preceded by one.

This matches [PEP 8](https://peps.python.org/pep-0008/#other-recommendations):
"consider adding whitespace around the operators with the lowest priority(ies)".

!!! question "Open"

    No formatter can apply this rule; it rules out auto-formatters. See [D1](../open-decisions.md#d1-python-formatter).

## Keywords, parentheses & braces

Java, C & C++:

- No space between a control keyword and its parenthesis: `if(`, `for(`, `while(`, `switch(`, `catch(`, `try(`.
- Opening brace on the same line, one space before it.
- `} else {` and `} catch(...) {` on one line.
- Always use braces, also for single statements.

```java
if(index < 0) {
    list.add(-(index+1), entry);
    return null;
} else {
    return list.set(index, entry).getValue();
}
```

Exception: C function definitions, see [C/C++](../languages/c-cpp.md).

## Line breaks

- Break **before** a binary operator; the operator starts the continuation line.

    ```java
    final NullableLocalDateFormatter formatter
            = new NullableLocalDateFormatter();
    ```
    
    ```python
    return np.all(P.sum(axis=0) == 1) and np.all(P.sum(axis=1) == 1) \
            and np.all((P == 1) | (P == 0))
    ```

- Long argument lists: arguments on the following lines with double indent,
  the closing parenthesis on its own line at the indentation of the statement.

    ```java
    JOptionPane.showMessageDialog(
            this, ex.getMessage(),
            "IOException", JOptionPane.ERROR_MESSAGE
    );
    ```

- Nested calls may be aligned with the opening parenthesis instead.

    ```python
    A[i+1:, :] = vsub(A[i+1:, :],
                      vmul(L[i+1:, i][:, np.newaxis],
                           A[i, :],
                           progress=progress),
                      progress=progress)
    ```

!!! question "Open"

    - Ternary operators are broken both before and after `?`. See [D25](../open-decisions.md#d25-ternary-line-breaks).
    - Python continues lines with backslashes. See [D17](../open-decisions.md#d17-python-line-continuation).
