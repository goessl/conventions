# Commands

Python tools are always run as modules (`python -m ...`), so the right interpreter is used.

## Python packages

```console
python -m pip install git+https://github.com/goessl/name.git
python -m pip install -e ".[test]"
python -m pytest
```

## MkDocs

```console
python -m mkdocs serve
python -m mkdocs build --clean --strict
python -m mkdocs gh-deploy
```

- `serve`: live preview on `http://127.0.0.1:8000`.
- `build --clean --strict`: full rebuild, warnings are errors.
- `gh-deploy`: builds and pushes to the `gh-pages` branch.

## Templates

```console
python -m copier copy package NAME
python -m copier copy module NAME
python -m copier copy extension NAME
```

See [Templates](../templates.md).

## Java

NetBeans builds with Ant; without NetBeans, from the project folder:

```console
ant clean jar
ant test
```

## Git

```console
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/goessl/name.git
git push -u origin main
```

TODO: More commands.
