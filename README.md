# The GOTM manual up to GOTM 6

The scientific documentation of GOTM (General Ocean Turbulence Model) as it was
written for GOTM up to version 6: LaTeX chapters plus the documentation that
[protex](https://www.gmao.nasa.gov/software/protex/) extracts from the comments of the
Fortran code.

This was the `doc/` folder of the GOTM code repository; its history (from 2001 on) is
kept here. From GOTM 7 on, the scientific documentation is part of the GOTM
documentation at <https://gotm.net> (Sphinx, HTML and PDF), built from the code
repository.

## Building

The Makefile reads the Fortran sources from `../src`, so this folder has to be the
`doc/` folder of a GOTM 6 checkout:

```
git clone --branch v6.0.2 https://github.com/gotm-model/gotm.git gotm6
git clone https://github.com/gotm-model/manual-v6.git gotm6/doc-v6
cd gotm6/doc-v6
make a4_pdf        # also letter_pdf, html (latex2html)
```

(GOTM 6 still has its own `doc/` with the same content; this repository is the copy
that stays.) It needs LaTeX, BibTeX, protex and, for HTML, latex2html. See `README`
for the original notes.

## Authors

Hans Burchard, Karsten Bolding, Lars Umlauf and the other GOTM developers; see the
history and <https://gotm.net>.
