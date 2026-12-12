# LaTeX

Condensed from the [labor](https://github.com/goessl/labor) template for lab reports.

## Setup

```text
name/
│   main.tex                document
│   labor.sty               preamble as package
│   cover.tex               generated title page
│   bibliography.bib
│
├───nudes/                  images
└───cover_nudes/            logos for the title page
```

- `main.tex` only contains the document; the preamble is a separate package:

    ```latex
    \documentclass[12pt,a4paper,twoside]{article}
    
    \usepackage{labor}
    ```

- Values for the title page & header are macros, defined before `\input{cover}`:

    ```latex
    \newcommand\laboratorynumber{10}
    \title{Oszillograph}
    \newcommand\semester{23WS}
    \date{2023-03-02}
    ```

## Source formatting

- Three blank lines between sections (`\section`) and around `\begin{document}`/`\end{document}`.
- Environment contents indented by 4 spaces.
- Preamble: one package per line, grouped under `%category` comments,
  each with an aligned comment saying why & where it is documented:

    ```latex
    %tables
    \usepackage{multirow}                               %multi row cells, https://www.overleaf.com/learn/latex/Tables#Combining_rows_and_columns
    \usepackage{float}                                  %positioning, https://www.overleaf.com/learn/latex/Positioning_of_Figures
    ```

- Package settings directly below the package, indented by 4 spaces:

    ```latex
    \usepackage{hyperref}                               %links
        \hypersetup{colorlinks=true,linkcolor=black,urlcolor=blue}
    ```

## Labels & references

- Prefixes: `eq:`, `fig:`, `tab:`.
- Only label what is referenced.
- Referenced as `Glg. \ref{eq:ohm}`, `Abb. \ref{fig:setup}`, `Tab. \ref{tab:values}`.

## Math

- Inline math in `$...$`.
- One line: `equation`; several lines: `gather`, or `align` when aligned (or `gather` with `aligned` inside).
- Number only equations that are used later.
- A repeated equation gets the original number: `\tag{\ref{eq:label}}`.
- Text in math mode with `\text{}`.
- Operators with `\DeclareMathOperator`; `labor.sty` already has
  `arsinh`, `atan2`, `grad`, `div`, `rot`, `dom`, `ran`, `Avg`, `Var`, `StD`, `sgn`, `tr`, ...
- Number sets: `\N`, `\Q`, `\R`, `\C`.
- Theorem environments: `definition`, `proposition`, `lemma`, `satz`, `theorem`, ...

## Values & units

- [siunitx](https://ctan.org/pkg/siunitx): `\qty{2,0+-0,4}{\m}`, `\unit{\m}`, `\num{42}`.
  `\SI` & `\si` are deprecated.
- Decimal comma (`locale=DE`), uncertainties absolute with `+-`.
- Rounding: the uncertainty is rounded up to 2 digits with a leading 1 or 2, else to 1 digit;
  the value is rounded to the same position:

    ```text
    12,345678 +- 0,23456
    12,34 +- 0,24
    ```

- Calculate with unrounded values, round only for display.
- Default uncertainty propagation: maximum uncertainty (Größtunsicherheitsmethode).

## Figures

```latex
\begin{figure}[H]
    \centering
    \includegraphics[width=\linewidth]{filename_without_extension}
    \caption{Description, understandable without the text.}
    \label{fig:label}
\end{figure}
```

- Several images side by side: `subfigure`s in one `figure`.
- Move floats only at the end, to make the document compact.

## Tables

```latex
\begin{table}[H]
    \centering
    \caption{Measured values. \\
    $I$ \dots coil current acc. to multimeter}
    \label{tab:coil}
    \begin{tabular}{| S[table-format=3.0] | S[table-format=1.2] @{ $\pm$ } S[table-format=1.2] |}
        \hline
        {$I \ / \ \si{\mA}$} & \multicolumn{2}{c|}{$B \ / \ \si{\milli\tesla}$} \\
        \hline
        142 & 0,60 & 0,05 \\
        \hline
    \end{tabular}
\end{table}
```

- Caption above the table, with the sources of the values.
- Headers as `quantity / unit`.
- Number columns `S[table-format=N.M]`; math columns `L`, `C`, `R` (defined in `labor.sty`).

## Bibliography

- `biblatex` (`style=numeric`), `\cite[Tab 23.11]{boege}`.
- `\printbibliography[heading=bibintoc]` at the end.

## TODOs

- `\td{...}` for inline todo notes.
