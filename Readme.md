This project uses **XeLaTeX** and `latexmk` to compile the resume.

### Requirements
- TeX Live (with XeLaTeX)
- `latexmk`

### Build steps
Clean previous build files:
```bash
latexmk -C
````

Compile the PDF:

```bash
latexmk -xelatex -pdf resume.tex
```

Open the generated PDF:

```bash
open resume.pdf
```



