# Files

## Encoding

- UTF-8, without byte order mark.
- Umlauts are fine in text (`Gössl`, `Schrödinger`), not in file names.

## Line endings

- Every repository has a `.gitattributes`:

    ```text
    # Auto detect text files and perform LF normalization
    * text=auto
    ```

- Git stores LF; working copies currently mix CRLF & LF.

!!! question "Open"

    Force LF everywhere? See [D5](../open-decisions.md#d5-line-endings).

## Trailing whitespace

- No trailing whitespace after code.

!!! question "Open"

    Blank lines keep their indentation. See [D4](../open-decisions.md#d4-whitespace-on-blank-lines).

## File names

| Kind                | Convention                       | Example                                 |
| ------------------- | -------------------------------- | --------------------------------------- |
| Java source         | class name                       | `FittedImagePanel.java`                 |
| Python module       | `lowercase` / `snake_case`       | `hilbertspace.py`, `test_gauss.py`      |
| Markdown page       | `snake_case`                     | `immediate_deductions.md`               |
| LaTeX               | `lowercase`                      | `main.tex`, `cover.tex`, `labor.sty`    |
| Folders             | `lowercase` / `snake_case`       | `docs/`, `tests/`, `density_and_orthonormality/` |
| Standard files      | upper case without extension     | `LICENSE`, `README.md`                  |

## Images

LaTeX projects keep images in `nudes/` (also `cover_nudes/`, `readme_nudes/`).

!!! question "Open"

    See [D24](../open-decisions.md#d24-image-folder-name).
