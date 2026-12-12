# Prompts

## Request 0

    I want to create a documentation for all my conventions. Primarily for coding, but also software & project setup. This includes:
    
    * Coding
       * white spaces, line breaks, ...
    
    * C/C++
       * CodeBlocks
    * Java
       * Netbeans
    * Python
       * mkdocs
    * Latex
    * ...
    
    At the absolute end of this project I maybe even want to have linters for everything such that all rules can be checked and corrected automatically.
    
    Documentation now for the beginning will probably just be a mkdocs site where everything should be written down.
    
    Start going through my projects I've given you and try to analyse my style and summarise it here in the chat. Propose a good structure.
    
    First few ideas:
    
    * Java
       * always version 8
       * Netbeans
          * Project with existing sources
          * src & test folder
          * main package with project name
          * project & classes start captialised, packages lower case, methods camel case
    * C/C++
       * C++20 standard
    * Python
       * CPython
       * mkdocs
          * material
    * Markdown & Latex
    
    
    Like in my labor package at the end I also want to have ready to use snippets, or like in my templates package perfectly set up templates.
    
    Also useful software and commands. Main priority is best practise and Jellybean use.

---

## Response 0

    I'm working through your Java projects (BetterSwing and Genealogy) and measuring formatting patterns. The Python libraries, labor and challenge-question are next, then the summary.
    
    Java is done; now reading your Python templates and libraries (linalg, vector) to pin down the Python style.
    
    Almost done reading. Last checks: LaTeX example, commit message style across repos, and any linter configs.
    
    I've gone through all seven projects: about 60 Java files, 100 Python files, the copier templates, the LaTeX template and the mkdocs sites. I counted patterns rather than eyeballing them. There was no C/C++ project to look at except the C file in your Python extension template, so the C++/CodeBlocks section has nothing to go on yet. I read "Jellybean use" as "easy everyday use"; tell me if you meant something else.
    
    # Your style
    
    ## Across all languages
    These habits show up in Java, Python, C and LaTeX alike, so they belong on one shared page.
    
    - **Indentation:** 4 spaces, never tabs, UTF-8, no byte-order mark.
    - **Three blank lines between sections** (imports, constants, fields, constructors, methods; LaTeX sections too). One blank line between related functions, two between groups of functions. This is your most distinctive habit.
    - **Comments have no space after the marker:** `//comment`, `#comment`, `%comment`. They're short, mostly lowercase, and often act as headings: `#creation`, `//ListModel`, `%tables`. The few `// Comment` lines are NetBeans-generated or written by Claude.
    - **No space after control keywords:** `if(`, `for(`, `catch(`, `switch(`. That's 148 to 0 in Java, and the C template does the same. Casts are tight too: `(Graphics2D)g`.
    - **Operator spacing follows precedence:** tight inside, spaced at the top level. For example `M*(M-1)*N//2`, `height>0 && width>0`, `0<=vi<1`, but `L.ndim != 2`. PEP 8 explicitly allows this.
    - **Blank lines keep their indentation whitespace** (the NetBeans default): about 60% of blank lines in Java, about 45% in Python. Every linter flags this.
    - **Line length:** you aim for about 80 characters but often go over (longest line in Java is 222, in Python 237).
    - **Continuation lines are indented 8 spaces** in both Java and Python, e.g. `\` and then `        -> ReturnType` on the next line.
    - **Line endings are mixed** (CRLF and LF). The files Claude wrote are LF. Every repo has `.gitattributes` with `* text=auto`.
    - **Spelling and prose:** British spelling (visualisation, sanitise, parallelised), and `&` instead of "and".
    - **AI-written code is marked:** `#fully written by Claude`, `#appended by Claude`, `//thx Claude`. I've saved this so I'll mark my own code the same way.
    - **Commented-out reference code:** the readable version sits above the optimised line, e.g. `#L[i+1:, i] = A[i+1:, i] / A[i, i]`.
    - **README skeleton:** title, one-line description, code example, Installation, Usage (link to the docs site), Roadmap as a checkbox list ending in "Ballin", then the full MIT licence. The licence is always MIT with `Copyright (c) YEAR-YEAR Name`.
    
    ## Java (BetterSwing, Genealogy)
    - **Version and project type:** Java 8 (`javac.source=1.8`, OpenJDK 8.0.342). NetBeans Ant project "with existing sources" with `src/`, `test/`, and `lib/` holding JUnit 4.13.2 and Hamcrest 1.3. Your own libraries are linked as NetBeans project references.
    - **Packages:** the main package is the lowercase project name; sub-packages are grouped by feature (`collections`, `images`, `person`).
    - **`final` everywhere:** parameters, local variables, lambda parameters (`(final T row) ->`), catch parameters, for-each variables, try-with-resources.
    - **Unchecked exceptions are declared:** `throws NullPointerException, IllegalArgumentException` acts as documentation, backed by `Objects.requireNonNull`.
    - **Class order:** fields, then constructors, then static factories, then getters/setters, then behaviour, then private helpers and overrides. Each group is separated by three blank lines.
    - **Long parameter lists:** one parameter per line, 8-space indent, `)` on the last parameter line, `throws` on its own line. In long calls the closing `)` gets its own line.
    - **`this.`** only where needed to disambiguate. Immutable data classes use one-line getters.
    - **Swing GUI-builder naming:** type prefix plus purpose: `btAdd`, `cbEnabled`, `tfUrl`, `lForename`, `pControls`, `spMain`, `tMain`, `mFile`, `mbMenuBar`, `miPersonAdd`. Event handlers are `onXxx`.
    - **Tests:** `TestXxx` classes with their own `main()` that open a GUI to test by hand. JUnit is set up but hardly used.
    - **Inconsistencies to settle:**
      - the ternary `?` sometimes ends a line and sometimes starts the next one;
      - there is almost no Javadoc;
      - the two `.gitignore` files are different (one is NetBeans', the other GitHub's Java one);
      - `.claude/settings.local.json` isn't in `.gitignore`.
    
    ## Python (vector, linalg, challenge-question, templates)
    - **Python version:** CPython, `>=3.12` in the templates and `>=3.14` in linalg. You use `def f[T](...)`, `X|None` and the walrus operator.
    - **Packaging:** only `pyproject.toml`. hatchling for pure Python, setuptools with the limited API for C extensions. Versions start at 0.9; licence fields follow PEP 639; tests are in the optional `test = ["pytest"]` group; installed from GitHub with `pip install git+…`.
    - **Layout:** flat (no `src/`): `pkg/`, `tests/test_<module>.py`, `docs/`, `py.typed`. Your copier templates have three variants: module, package and extension. Extensions use a C module plus a pure-Python fallback that raises an `ImportWarning`.
    - **Module layout:** docstring, imports, then an `__all__` tuple with one function family per line, then the code, each separated by three blank lines. `__init__.py` holds the docstring with an example plus `from .x import *`.
    - **Strings:** single quotes; docstrings in `"""`, or `r"""` when they contain backslashes.
    - **Type hints:** the newer code writes `a: T`, the older code `a:T`. Never a space inside generics or unions (`dict[str,int]`, `Callable|None`). Defaults are written `n: int=1`.
    - **Docstrings:** numpy style. The summary starts with an imperative ("Return …"), followed by a `$$` LaTeX block. Custom sections: Complexity, See also (cross-reference links) and References (`- [Wikipedia - Title](url)`). Custom CSS turns them into styled boxes on the docs site. You already wrote these rules down in `vector/dense/__init__.py`; that can seed a page of the new site.
    - **Naming:** function families share a prefix: `vec`, `veci` (in-place), `vecl` (lazy), `vecs` (sparse), `ten`. Helper functions follow `<f>_sanitise/_cost/_announce`. Single capital letters for matrices are fine.
    - **mkdocs setup:**
      - material theme with auto/dark/light toggle and `navigation.footer`;
      - mkdocstrings with numpy docstrings and members in source order;
      - arithmatex with MathJax 3, admonitions, superfences, task lists;
      - deployed to `gh-pages`;
      - built with `python -m mkdocs build --clean --strict`.
    - **Linters:** none configured (linalg only has a stray `.ruff_cache`). Moving to Zensical is already on your roadmap.
    
    ## C (only the extension template)
    Close to CPython's own C style (PEP 7): return type on its own line, function brace on the next line, `if(`, `//sentinel`, designated initialisers.
    
    ## LaTeX (labor) and Markdown
    - **Preamble:** kept in a `.sty` package. Packages are grouped under `%category` comments, each with an aligned `%why, URL` comment. Three blank lines between sections.
    - **Labels:** prefixed `eq:`, `fig:`, `tab:`. Figures and tables use `[H]`, with `\caption` before `\label`.
    - **Units and numbers:** siunitx `\qty`/`\unit`/`\num` with German locale; `\SI` is deprecated. Equations use `equation`, `gather` or `align`; repeated equations use `\tag{\ref{…}}`. Math columns `L C R`.
    - **Content rules:** rounding rules, names as `Lastname, Firstname` without titles, semesters as `23WS`, SI brochure ahead of ÖNORM.
    - **Markdown:** indented `$$` blocks; `aligned` with a `&&\mid` column for the reasoning of each step; `??? note "Proof"`; snake_case file names.
    - **Git:** `main` plus `gh-pages`. Commit messages are mostly short lists of what changed; there's no convention yet.
    
    # Where your style and best practice conflict
    These are the decisions that decide which linters are possible.
    
    1. **Python formatter.** `ruff format`/black would turn `M*(M-1)*N//2` into `M * (M - 1) * N // 2` and `A[i+1:, i]` into `A[i + 1 :, i]`, which is bad for math code. **Recommendation:** use ruff as a linter only (`ruff check` with a chosen rule set), keep the precedence spacing, and don't use its formatter.
    2. **Three blank lines.** ruff (E303) and google-java-format allow at most two. clang-format (`MaxEmptyLinesToKeep: 3`) and the NetBeans formatter can keep three. **Recommendation:** keep three, and ignore E303 in ruff.
    3. **`#comment` vs `# comment`.** Every style guide asks for the space (PEP 8, Google, CPython). **Recommendation:** switch. It's the cheapest change, and ruff can fix it automatically.
    4. **Whitespace on blank lines.** **Recommendation:** drop it. One `.editorconfig` setting removes it everywhere.
    5. **Line endings.** **Recommendation:** LF everywhere, using `.editorconfig` and `* text=auto eol=lf`.
    6. **Java 8.** It rules out `var`, records, switch expressions and text blocks. **Recommendation:** keep 8 only if you need old runtimes; otherwise use the current LTS.
    7. **Ant with jars in `lib/` vs Maven.** NetBeans supports both; Maven is the standard and would let Checkstyle run in the build. Your call.
    8. **`throws` for unchecked exceptions.** The usual practice is to document them with Javadoc `@throws` instead. Minor.
    9. **Flat layout vs `src/` layout.** PyPA recommends `src/` so tests can't import the local folder by accident. Minor.
    
    # Proposed structure
    Rules, snippets, templates and linter configs live in one repo. The real config files are pulled into the docs (with `pymdownx.snippets`), so the docs and the configs can't drift apart.
    
    ```text
    conventions/
    ├── mkdocs.yml                    # same material setup as your libraries
    ├── configs/                      # the source of truth; docs include these files
    │   ├── .editorconfig  .gitattributes  .gitignore-*
    │   ├── ruff.toml  checkstyle.xml  netbeans-formatting.zip
    │   ├── .clang-format  .clang-tidy  latexindent.yaml  .markdownlint.yaml
    └── docs/
        ├── index.md                  # principles, how rules are written (rule, good/bad example, why, enforced by)
        ├── general/                  # the cross-language page above, plus:
        │   ├── formatting.md  naming.md  comments.md  documentation.md
        │   ├── files.md              # encoding, line endings, editorconfig
        │   └── ai.md                 # marking Claude code, CLAUDE.md
        ├── project/
        │   ├── repository.md         # layout, README skeleton, LICENSE, roadmap
        │   ├── git.md                # branches, commit messages, gh-pages
        │   └── versioning.md
        ├── languages/
        │   ├── java/        index.md  netbeans.md  swing.md  testing.md
        │   ├── python/      index.md  packaging.md  docstrings.md  testing.md  c-extensions.md
        │   ├── c-cpp/       index.md  codeblocks.md
        │   ├── latex/       index.md  units-and-numbers.md  figures-and-tables.md
        │   └── markdown/    index.md  math.md
        ├── tools/           mkdocs.md  software.md  commands.md
        ├── snippets/        # copy-paste blocks per language, like the labor README
        ├── templates.md     # how to use the copier templates
        └── linting.md       # status table: rule → tool → done?
    ```
    
    Two further suggestions:
    - **Extend your copier `templates` repo** with `java-netbeans`, `cpp-codeblocks` and `latex-report` instead of starting a second template system.
    - **Order of work:** general/formatting first, then Python (most material), Java, LaTeX/Markdown, and C++ once you point me at a CodeBlocks project. Linter configs come last, once the rules are fixed.
    
    Should I set up the mkdocs site with this structure and fill in the general, Python and Java pages from these findings?

---

## Request 1

    * templates will later probably be swallowed by this project.
    * yeah, first just a human readable version to get an overview, to find out rules, to structure them and basically condense my style

---

## Response 1

    General pages are written (formatting, comments, naming, writing, files). Now the project pages, then Python and Java.
    
    Most pages are written. Now the open-decisions page, where each conflict between your projects or with best practice gets my recommendation. Then a strict build to check everything.
    
    Strict build passes with no warnings. Quick visual check of a few pages in the browser pane.
    
    The site renders correctly. One last check: making sure no code block inside another code block broke on any page.
    
    I've set up the conventions site as a first readable draft. It builds with `python -m mkdocs build --clean --strict` without warnings, and a live preview is running in the browser pane at `http://localhost:8765/conventions/`.
    
    **How it's organised:**
    - **Rules:** each one is a short statement with a real example taken from your code, and nothing is enforced by a tool yet.
    - **Open decisions:** wherever your projects disagree with each other or with best practice, the page shows a box linking to [open-decisions.md](docs/open-decisions.md). That page lists 26 numbered decisions (D1–D26), each with what you do now, the usual practice, my recommendation, and a `**Decision:** open` line for you to fill in.
    - **Sections:**
      - **General:** formatting, comments, naming, writing, files.
      - **Project:** repository and README skeleton, Git.
      - **Languages:** Java (code style, NetBeans setup, Swing naming), Python (code style, packaging, docstrings), C/C++, LaTeX, Markdown.
      - **Tools:** MkDocs, software, commands.
      - **Templates:** marked as to be merged into this project, as you said.
    
    **Not done yet:**
    - The C/C++ page only has what I could see in your C extension template; C++20 and Code::Blocks setup are still TODOs.
    - The software page has TODOs for things I couldn't find: your Python editor, the NetBeans version and a local LaTeX installation.
    
    **Two things you should know about:**
    - **Genealogy can't be fully rebuilt from Git.** Its `.gitignore` excludes all `*.jar` files, so JUnit in `lib/` is missing from a fresh copy. It also has build output (`build/`, `dist/`) and NetBeans' private settings committed (D12).
    - **The README describes `\SI` as deprecated, but its own example still uses it.**
    
    The site is written in the style it documents (four spaces, `&`, British spelling, the README skeleton ending in "Ballin"). The start page notes that I wrote this draft and that it still needs your review. I also added `.claude/launch.json` so the preview can start. The folder isn't a Git repository yet.
    
    Should we go through the open decisions together, starting with the formatting ones (D1–D6)? They affect almost every other page.
