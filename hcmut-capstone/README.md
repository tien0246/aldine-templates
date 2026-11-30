# HCMUT CSE — Academic Report

1. Edit `metadata.tex`, then write in `contents/`. Rename, add or remove chapters in `main.tex` as needed. For a Vietnamese report, set `ReportLanguage` to `vietnamese` and write chapter titles in Vietnamese. Clear cached build files when switching the language (Aldine: recompile from scratch; local: `latexmk -C`).
2. Use pdfLaTeX with Biber (`latexmk -pdf main.tex`). Aldine compiler needs the Vietnamese and CJK font packages (full TeX Live image).
3. Connect Zotero in Aldine and sync to `zotero.bib`. Add citations with `\cite{key}`. Use `references.bib` for manual entries, without duplicate keys. If Aldine requires creating the sync file, delete the empty `zotero.bib` first.
4. Write Vietnamese directly in UTF-8. For occasional Chinese use `\zhHans{计算机}` or `\zhHant{電腦}`. Common Chinese characters also work directly in the main document and bibliography. Rare glyphs and Chinese inside `lstlisting` are not guaranteed with pdfLaTeX.
5. For abbreviations, add `\DeclareAcronym{API}{short=API,long=application programming interface}` below `\input{style/report}` in `main.tex`. Use `\ac{API}` in the text.
6. Uncomment optional preliminaries, lists or appendix in `main.tex` only when used. Add images to `images/`. Shared formatting lives in `style/`.

## Common LaTeX patterns

```latex
\cite{your_zotero_key}
\label{sec:example}
\cref{sec:example}
\begin{equation}
  E = mc^2
\end{equation}

\begin{figure}[htbp]
  \centering
  \includegraphics[width=.5\linewidth]{images/hcmut.png}
  \caption{Caption.}\label{fig:example}
\end{figure}

\begin{table}[htbp]
  \centering
  \caption{Caption.}\label{tab:example}
  \begin{tabular}{lr}
    \toprule
    Item & Value \\
    \midrule
    A & 1 \\
    \bottomrule
  \end{tabular}
\end{table}

\begin{lstlisting}[language=Python,caption={Example.}]
print("Hello")
\end{lstlisting}
```

The IEEE bibliography preserves the title capitalization exported by Zotero to avoid pdfLaTeX/CJK case-conversion errors. The bibliography remains empty until references are cited; an empty bibliography warning before that is normal. Confirm faculty-specific submission requirements before finalizing.
