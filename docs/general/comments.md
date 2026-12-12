# Comments

## Style

- No space after the comment marker: `//comment`, `#comment`, `%comment`.
- Short, lowercase start, no final period.
- Inline comments: one space before the marker.

```java
if(input == null) { //aborted
```

```python
A = A if (T:=A.shape[0]<=A.shape[1]) else A.T #more size efficient
```

!!! question "Open"

    Every style guide (PEP 8, Google Java, CPython) wants `# comment`. See [D3](../open-decisions.md#d3-comment-marker-spacing).

## Section headers

A comment on its own line names the following group of members.
Preceded by the blank lines of a group or section ([Formatting](formatting.md#blank-lines)).

```python
#container
def __bool__(self):
    ...


#utility
def __len__(self):
    ...
```

For implemented interfaces in Java, the header is the interface name:

```java
//ListModel
@Override
public int getSize() {
```

In LaTeX preambles, categories: `%language`, `%math, physics`, `%tables`.

## Sources

When code follows an external source, link it in a comment directly above.

```python
#https://stackoverflow.com/a/28896366
return np.all(P.sum(axis=0) == 1) and ...
```

```latex
%math columns, https://tex.stackexchange.com/q/257128
\newcolumntype{L}{>{$}l<{$}}
```

## Readable reference code

When code is optimised or instrumented, keep the plain version as a comment directly above it.

```python
#L[i+1:, i] = A[i+1:, i] / A[i, i]
L[i+1:, i] = vtruediv(A[i+1:, i], A[i, i], progress=progress)
```

## TODOs

- Code & docstrings: `TODO: ...`.
- LaTeX: `\td{...}` (inline todo note, defined in `labor.sty`).

## Disabled code

Some files keep whole blocks commented out (`/* ... */`).

!!! question "Open"

    Delete (git keeps the history) or keep with a reason? See [D19](../open-decisions.md#d19-commented-out-code).

## AI-written code

Mark code not written by myself, so it can be reviewed later.

| Situation                       | Marker                                                    |
| ------------------------------- | --------------------------------------------------------- |
| Whole file                      | `#fully written by Claude` (after the imports)            |
| Appended block                  | `#appended by Claude - <why>`                             |
| Block of tests                  | `#- - - Claude tests below - - -`                         |
| Unreviewed function             | `TODO: Review. Currently written by Claude.` in docstring |
| Help acknowledged               | `//thx Claude`                                            |
