# conventions

Conventions for code, project setup & tools, condensed from existing projects.

!!! note "Draft"

    First draft, written by Claude from an analysis of
    BetterSwing & Genealogy (Java),
    vector, linalg, templates & challenge-question (Python, MkDocs)
    and labor (LaTeX).
    
    TODO: Review.

## Principles

1. **Best practice first.**
   A personal habit stays when it carries meaning (e.g. spacing that shows operator precedence)
   and doesn't fight the tooling.
2. **Easy everyday use.**
   Every rule comes with an example; snippets & templates are ready to copy.
3. **Checkable.**
   In the end every rule should be checked, and where possible fixed, by a tool.

## How to read

- Rules are short imperative statements with an example.
  They describe what the projects already do consistently.
- Language pages only list what differs from or adds to [General](general/formatting.md).
- Boxes like this mark **open decisions**:
  inconsistencies between projects or conflicts with best practice.

!!! question "Open: example"

    All open decisions are collected, with a recommendation each,
    in [Open decisions](open-decisions.md).

## Overview

| Section                             | Content                                                                                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [General](general/formatting.md)    | Formatting, comments, naming, writing & files for all languages                                                                                                          |
| [Project](project/repository.md)    | Repository layout, README, licence & Git                                                                                                                                 |
| Languages                           | [Java](languages/java/index.md), [Python](languages/python/index.md), [C/C++](languages/c-cpp.md), [LaTeX](languages/latex.md) & [Markdown](languages/markdown.md)       |
| [Tools](tools/mkdocs.md)            | MkDocs, software & commands                                                                                                                                              |
| [Templates](templates.md)           | Ready-to-use project templates                                                                                                                                           |
| [Open decisions](open-decisions.md) | Everything still to be decided                                                                                                                                           |
