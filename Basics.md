Installing LaTeX and Git
========================

A LaTeX environment is necessary for both building a version of the Open Logic Book and contributing to the project. While it is possible to build the book without Git, the project is currently hosted on [Github](https://github.com/OpenLogicProject/OpenLogic), and you will need Git to contribute to the project.

Linux
-----
The easiest way to get a working LaTeX environment on the majority of Linux systems is to install [TeX Live](https://www.tug.org/texlive) through the package manager. The name of the package varies (`texlive` for Debian and Ubuntu with aptitude, `texlive-most` for Arch Linux with pacman, `texlive` and `texlive-latex` for OpenSUSE with libzypp). If TeX Live is not available through your distribution's package manager or your distribution does not use a package manager (Gentoo), follow the instructions on the [website](https://www.tug.org/texlive) to download and install TeX Live. To compile a `.tex` file into a `.pdf` file, use the `pdflatex` command at the command prompt. 

Similarly, install `git` through your package manager. For an introduction to `git` specific to the Open Logic Project, see below.

Windows
-------
Download the TeX Live [installer](https://www.tug.org/texlive/acquire-netinstall.html) for windows and run the executable. The installer will guide you through the installation process. Do not be alarmed if it takes a long time for the installer to download all the required packages. After installation is complete, you should be able to double click on latex source files to open them in the editor, from where you can click the green "play" button in the upper left hand corner of the interface to compile the document.

If you only want to build a custom version of the book, you don't need to install Git on your system, it is enough to click the "Download ZIP" button on the right hand side of the Github interface on the [project page](https://github.com/OpenLogicProject/OpenLogic), and extract the contents to a convenient location. If you want to contribute to the project, the easiest way is probably to install [Github for Windows](https://windows.github.com). 

OSX
---
Install [MacTeX](https://www.tug.org/mactex/) to obtain a LaTeX environment. If you're comfortable with the command line, install [Git](http://git-scm.com/downloads). If you choose the command line most of the instructions and advice for Linux systems will apply to you also. If you prefer a GUI, install [Github for Mac](https://mac.github.com/). Ideally you will install both, allowing you to try typing the `git` commands as they appear for Linux users, with the GUI as a fallback if something isn't working for you.


Git Primer: "Fork" and Other Verbs
==================================

[Git](http://git-scm.com/) is the [*distributed version control system*](http://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) used by the Open Logic Project. It allows multiple people to work on the project at the same time, and makes creating your own version of the project and incorporating your changes into the main project easy. A collection of files managed with Git is called a *repository*. The [Open Logic Project repository](https://github.com/OpenLogicProject/OpenLogic) is hosted on [Github](https://github.com/), a hosting service for Git repositories with a nice web browser interface. Git is a somewhat complicated system, and can be intimidating for new users. The aim of this section is to help you become comfortable with what Git is and get you started using it.

To contribute to the Open Logic Book, you will probably want to [register an account](https://github.com/join) with Github. While this is not necessary if you are looking only to use the text, and not strictly necessary if you would like to contribute to the project, it will make both of these things far easier. During the account creation process you may be asked to choose a payment plan. The free one will suffice. 

Once you have a Github account, the first thing you should do is crate a copy of the the [OpenLogic](https://github.com/OpenLogicProject/OpenLogic) repository tied to your account. To do this, log in to your Github account, and click the "Fork" button on the [page](https://github.com/OpenLogicProject/OpenLogic) for the repository (In the upper right hand corner of the web interface). A copy of the repository should now be displayed on your Github profile page at `https://github.com/<yourusername>`. Any changes you make to this repository will not be reflected in the main OpenLogic repository. You can request that your changes be added to the main repository by issuing a "pull request", covered [here](https://help.github.com/articles/using-pull-requests/).

Now that you have your own copy of the project files on Github, the next step is to get those files on your computer. If you're using `git` from the command line, navigate to the directory you want the files to be in and enter

    git clone http://github.com/<yourusername>/OpenLogic

at the command prompt.

If you're using the Github GUI interface for windows (or the similar application for OSX), you need to link your Github account to the instance of the software on your computer. If you are not prompted to do this when you first start it up, you can do it by clicking the gear icon in the upper right corner of the main window of the application. Once you have linked your account, you will be able to clone your fork of the OpenLogic reposititory by clicking the plus sign icon in the upper left corner of the main window, and selecting "clone", and finally selecting your fork of the repository. You will be prompted to enter a save location, and it doesn't matter what this is as long as you remember it. Once you have done this, the copy of the files on your computer will behave much the same as for Linux and OSX users, with the difference that you will have to use the Github for Windows application instead of the command line to do the things described below.

There are three sorts of basic changes you can make to the repository, adding new files, changing old files, and removing old files. To add a new file called `file.ext` to the repository, move the file to the OpenLogic directory on your computer and type `git add file.ext`. This tells git to keep track of `file.ext`. To make changes to a file that git is already keeping track of (such as the files that were in the repository when you cloned it), simply edit the file. To remove a file called `file.ext` from the repository, type `git rm file.ext` at the command prompt. This not only tells git to stop tracking the file, but deletes it. To record changes you have made, type `git commit -m "summary of changes"` at the command prompt. If you don't want to record your changes, you can type `git reset` to restore the repository to the state it was in immediately after the last commit. Finally, to synchronize the changes you have made with the version of the repository on Github, type `git push` at the command prompt (after committing your changes). The Github for Windows application has a number of capabilities, and should come with a low-powered "shell" that will act a bit like a unix command prompt, and makes it easier to perform more complex operations should the needs arise. Please consult the [documentation](https://windows.github.com/help.html) for more information on the Github for Windows application. 

To request that your changes be reflected in the main Open Logic Project repository, submit a [*pull request*](https://help.github.com/articles/using-pull-requests/).

If you want to update your copy of the repository to include changes in the main repository that have happened since you made the copy, [read this](https://help.github.com/articles/fork-a-repo/).


Building the Open Logic Book
============================

Once you have a working LaTeX installation and a copy of the Github repository on your computer, you can compile a custom edition of the Open Logic Book. To build the complete book (all chapters included), compile the `open-logic-complete.tex` file. To make a customized version of the book, first copy the `open-logic-complete.tex` and `open-logic-config.sty` files and name the copies `myversion.tex`, `myversion-config.sty` (where "myversion" can be any string). Then, open `myversion-config.sty` in a text editor, read about the configuration options, and follow the instructions in the file to edit the default configuration to your liking. Finally, to exclude chapters from your version of the book, open the `open-logic.tex` file in a text editor and comment out the lines corresponding to the sections you don't want to appear by putting a `%` character in front of the line corresponding to the section you want to omit. For example, to omit the section of the book on incompleteness we would change

    \olimport[computability]{computability}

to

    %\olimport[computability]{computability}

in `open-logic.tex`. Note that you will have to comment or uncomment lines of `open-logic.tex` as appropriate each time before you compile different versions of the book. Finally compile your custom textbook by compiling the `myversion.tex` file.


Open Logic Project Special LaTeX Syntax 
=======================================

The Open Logic Book is configurable, you can choose which word you want the book to use for a number of technical terms, and more! To achieve this we preface configurable elements with a special syntax in the `.tex` files of book chapters. This makes writing chapters for the text a bit more complicated that it would have otherwise been, but not by too much. In addition to this section, you will have to read the `open-logic-config.tex` file in the top level of the OpenLogic repository, which contains a complete listing and explanation of the syntax.

The pattern common to all of the special syntax is that instead of typing what your normally would for a certain thing, you type something else which is specific to the Open Logic Project. When the document is compiled, this alternate sytax is replaced with text according to the configuration of that instance of the book. For example, one of the conifiguration options allows you to choose between the Greek and Latin alphabets for the symbols used to represent forumla metavariables. For this to work, when you write material for the book you have must use the syntax `!A`, `!B`, and so on for formula metavariables. Other configurable things include the symbols used for various sets of numbers (natural, real, integer, and so on), logical connectives (including quantifiers), and the syntax for relations like provability and entailment. 

"Tokens" are slightly different than the rest of the configurable syntax. The idea is that in addition to using different symbols for the same thing across book instances, we might also want to use different *words*. This is done by treating some words, like "formula" and "variable" differently, as Tokens. When you use a tokenized word in material for the Open Logic book, instead of typing it, you have to enclose it in braces and place two exclamation points in front of it. That is, instead of typing

    forumla

type

    !!{forumla}

instead. To typeset the (configurable) plural form of a token word, type

    !!{formula}s

and to typeset the token word with a (configurable) article, type

    !!a{forumla}

The complete list of tokenized words and instructions for customizing tokens can be found in the configuration file `open-logic-config.tex`



