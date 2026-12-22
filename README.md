# chemshortcut

A LaTeX package with short commands for drawing structural formulae with benzene rings and C=C double bonds, in running text and in chemical equations.

```latex
\ophenyl{COOH}{OH} + \ce{(CH3CO)2O} \ce{->} \ophenyl{COOH}{OCOCH3} + \ce{CH3COOH}
```

- Works with pdfLaTeX, LuaLaTeX, XeLaTeX, pLaTeX and upLaTeX. With pLaTeX and upLaTeX, pass the `dvipdfmx` option to the document class.
- Substituents are typeset with `\ce` of mhchem, so `CH3` gives CH₃.
- The formulae scale with the current font size and take the current colour.
- The centre of a benzene ring sits on the math axis, so formulae line up with `+` and arrows in equations.
- Each formula is one box. Next to Japanese characters, pTeX and LuaTeX-ja put `\xkanjiskip` around it.

## Commands

| Command | Draws |
|---|---|
| `\benzene`, `\benzene*` | benzene (`*`: vertical) |
| `\phenyl{X}`, `\phenyl*{X}`, `\phenyl**{X}` | monosubstituted benzene |
| `\ophenyl{X}{Y}`, `\mphenyl{X}{Y}`, `\pphenyl{X}{Y}` | ortho-, meta-, para-disubstituted benzene |
| `\substbenzene{<positions>}{X1}...{Xn}` | benzene with substituents at the given positions, e.g. `\substbenzene{135}{X}{Y}{Z}` |
| `\anydisubst{X}{Y}` | disubstituted benzene with unspecified positions |
| `\quinone{X}{Y}`, `\quinone*{X}{Y}` | quinone (`*`: vertical) |
| `\alkene{A}{B}{C}{D}` | C=C with four substituents |
| `\alkylidenel{A}{X}{B}`, `\alkylidener{A}{X}{B}` | R₂C=X and X=CR₂ |

Most ring commands have a `circ` form that draws an inner circle instead of double bonds (`\benzenecirc`, `\phenylcirc`, ...).
A `!` right after the name of a ring command puts the double bonds on the other three sides (`\benzene!`, `\phenyl!*{X}`, ...).

See `chemshortcut-manual-en.pdf` (English) or `chemshortcut-manual-ja.pdf` (Japanese) for details.

## Usage

```latex
\usepackage{chemshortcut}
```

The package loads `tikz` and `mhchem`. If mhchem is not loaded yet, it is loaded with `version=4`; the option `oldce` loads it with `version=3` instead.

## Files

| File | Contents |
|---|---|
| `chemshortcut.sty` | the package |
| `chemshortcut-manual-en.tex` / `.pdf` | manual (English) |
| `chemshortcut-manual-ja.tex` / `.pdf` | manual (Japanese) |
| `chemshortcut-sample.tex` / `.pdf` | sample document (Japanese); compiles with pdfLaTeX, LuaLaTeX, XeLaTeX, pLaTeX and upLaTeX |

The manuals are compiled with upLaTeX and dvipdfmx.

## See also

An introductory article in Japanese: https://doratex.hatenablog.jp/entry/20261218/1797535458

## License

MIT License. See `LICENSE`.

Copyright (c) 2026 Yusuke Terada (@doraTeX)
