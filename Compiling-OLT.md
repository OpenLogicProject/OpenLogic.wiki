To compile material from the OLT yourself, you (a) need to [[download the source files|Downloading OLT]] and (b) install [[LaTex]] on your machine. (If you do not want to do that, there are pre-compiled PDFs on the [builds site](http://builds.openlogicproject.org).)

## The source code

The material is organized into [[sections]], [[chapters]], [[parts]] in the `content/` subdirectory. You can run LaTeX on each file in `content/` or on a driver file that loads those source files (plus perhaps other material) in some order. Each section source file, as well as the source files to compile chapters and parts, do not have a separate preamble, but refer to `include/open-logic-section.tex`, `include/open-logic-chapter.tex`, and `include/open-logic-part.tex`, respectively. The main directory contains two driver files that load the entirety of the Open Logic Text, `open-logic-debug.tex` and `open-logic-complete.tex`.

Although sections, chapters, and parts can be compiled on their own, this will only really be useful for proofing them.  Note in particular that cross-references to other material will in general not work.

The files [`open-logic-debug.tex`](https://github.com/OpenLogicProject/OpenLogic/blob/master/open-logic-debug.tex) and [`open-logic-complete.tex`](https://github.com/OpenLogicProject/OpenLogic/blob/master/open-logic-complete.tex) in the main directory will produce a PDF of the entire text. The former will contain links to [[GitHub|Git]] and other "debugging" information, such as color-coded text and names of labels printed in the margins. `open-logic-complete.tex` will produce a more finished-looking text. But neither is primarily intended for study or teaching.  

## Compiling

Every file should compile on its own using `latex` or `pdflatex`. As usual, you'll need a couple of runs plus a run of `bibtex` to get cross-references and bibliography correct.

Note that to get the links produced in the debug version, you'll have to run `pdflatex` with the `-recorder` flag, e.g.,

```
pdflatex -recorder open-logic-debug
```

You can also install and use the [`latexmk`](http://www.ctan.org/pkg/latexmk/) tool, which does this automatically. In this case, use

```
latexmk -pdf open-logic-debug 
```

## Tailored driver files

To see what a more tailored driver file for a textbook produced from OLP might look like, go to [`courses/sample/`](https://github.com/OpenLogicProject/OpenLogic/tree/master/courses/sample).  That directory contains two files. [`open-logic-sample.tex`](https://github.com/OpenLogicProject/OpenLogic/blob/master/courses/sample/open-logic-sample.tex) is a driver file that, when compiled, produces a selection of material with configuration options suitable for a textbook.

To make your own driver file, perhaps the easiest thing is to copy the `courses/sample` directory to a new subdirectory of `courses/`, say `courses/myversion`. Then rename the files in there to `courses/myversion/myversion.tex` and `courses/myversion/myversion-config.sty`. That will give you something to start from.

There are other, more involved sample textbooks you could use as inspiration or as a starting point, e.g.,:

- [Sets, Logic, Computation](https://github.com/rzach/phil379)
- [Incompleteness and Computability](https://github.com/rzach/phil479)

## Changing the configuration

The configuration options are set in [`courses/sample/open-logic-sample-config.sty`](https://github.com/OpenLogicProject/OpenLogic/blob/master/courses/sample/open-logic-sample-config.sty). These commands supercede those in the master [[configuration file]], but the main configuration file is loaded first. (There is a [PDF documenting the configuration options](http://builds.openlogicproject.org/open-logic-config.pdf).)

You can define how you want metavariables for [[formulas]] to appear in here as well.

If you want the various environments (theorems, definitions, asides, etc.) to by typeset differently, copy [`open-logic-envs.sty`](https://github.com/OpenLogicProject/OpenLogic/blob/master/open-logic-envs.sty) in the main directory to `courses/myversion/myversion-envs.sty` and edit this as you see fit. (If this file is present, `open-logic-envs.sty` will *not* be loaded, so your version must contain code to typeset all the environments used in the text.

## Troubleshooting

To get photographs in the logician biographies, you also have to install the [`photos`](https://github.com/OpenLogicProject/photos) repository.

If you get the error

<code>LaTeX Error: \memendofchapterhook undefined.</code>

you have an old version of 'memoir.cls' installed.  You can get the most [[recent version from CTAN|https://www.ctan.org/tex-archive/macros/latex/contrib/memoir/?lang=en]], but you should probably just update your entire TexLive or MikTeX installation.