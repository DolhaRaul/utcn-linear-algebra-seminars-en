# UTCN — Linear Algebra, Analytic and Differential Geometry Seminars

English-language seminar materials for the first-year Computer Science programme at the Technical University of Cluj-Napoca (UTCN). This repository preserves the LaTeX source files from the Overleaf project `Calculatoare_Algebra_Engleza_An_I`.

## Compile in Overleaf

1. On GitHub, choose **Code → Download ZIP**. In the Overleaf dashboard, choose [**New Project → Upload Project**](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project) and upload the ZIP. Keep `main.tex` and the seminar `.tex` files together in the project root.
2. In [**Settings → Compiler**](https://docs.overleaf.com/getting-started/recompiling-your-project/the-main-document), choose **pdfLaTeX** and set **Main document** to `main.tex`.
3. In [`main.tex`, lines 22–23](main.tex#L22-L23), replace the values in the final braces. The project is currently set to **Seminar 11, student edition with short answers**:

   ```latex
   \providecommand{\seminarToPrint}{11}
   \providecommand{\seminarVariant}{student_answers}
   ```

   For the teacher edition of Seminar 12, use `12` and `teacher`. For the student edition of Seminar 1, use `1` and `student`. Enter `1` through `9` without a leading zero; the selector adds it when looking up the filename.
4. Click **Recompile** and use **Download PDF** in the preview.

Compile `main.tex`; the `seminar_XX_*.tex` files are chapters included by it.

## Select an edition

| Value of `\seminarVariant` | File suffix | Contents |
| --- | --- | --- |
| `student` | `_student.tex` | The original student edition for Seminars 1 and 2: problem statements and worked solutions, without the inline **R:** answers. |
| `student_answers` | `_student_answers.tex` | The student edition with short **R:** answers and complete solutions to the Worked problems. For Proposed problems, it gives short answers where provided. |
| `teacher` | `_teacher.tex` | The instructor edition, with complete solutions to the Worked and, where included, Proposed problems. It enables `\ifshowsolutions` sections. |

`student` and `student_answers` select **different files**. Choose a variant that exists for the selected seminar.

## Seminars in the export

| Seminar | Topic | English editions |
| --- | --- | --- |
| 01 | Matrices, Determinants, and Systems of Linear Equations | `student`, `teacher` |
| 02 | Vectors in Space | `student`, `teacher` |
| 03 | Plane and Line Equations in Space | `student_answers`, `teacher` |
| 04 | Orthogonal Projections and Distances in Space | `student_answers`, `teacher` |
| 05 | Vector Spaces, Subspaces, Bases and Direct Sums | `student_answers`, `teacher` |
| 07 | Subspaces, Direct Sums and Change of Basis | `student_answers`, `teacher` |
| 08 | Inner Product Identities, Orthogonality and Orthonormal Bases | `student_answers`, `teacher` |
| 09 | Affine Subspaces, Distances and Orthogonal Projections | `student_answers`, `teacher` |
| 10 | Orthogonal Projections and Linear Maps | `student_answers`, `teacher` |
| 11 | Linear Maps and Diagonalization | `student_answers`, `teacher` |
| 12 | The Jordan Canonical Form | `student_answers`, `teacher` |

There is no Seminar 6 source in the Overleaf export. The export also contains `seminar_10_student.tex`, a Romanian Electrical Engineering chapter on affine subspaces and distances. It is preserved as exported. The combination `10` + `student` does not compile with the English preamble because it lacks `\prelimtheory`. For English Seminar 10, choose `student_answers` or `teacher`.

## Compile several seminars in one PDF

Set `\seminarToPrint` to `0`. The order and set of chapters come from the `\IncludeSeminar{...}` calls immediately after `\tableofcontents` in `main.tex`. The exported file lists Seminars 1, 2, and 3. Extend the list with, for example, `\IncludeSeminar{4}` or `\IncludeSeminar{12}`.

The same edition is used for every chapter. In this mode, `main.tex` skips a seminar if the selected edition is missing. For example, with the original list, `0` + `student_answers` prints Seminar 3 only; `0` + `teacher` prints Seminars 1–3.

## Compile locally

With pdfLaTeX and `latexmk` installed, edit the same two selectors and run this from the repository root:

```sh
latexmk -pdf -interaction=nonstopmode main.tex
```

The output is `main.pdf`.
