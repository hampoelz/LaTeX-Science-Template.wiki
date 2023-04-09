> ⚠ Work in Progress ⚠ ... further information will be available soon

**Table of contents**

* [Basics](#basics)
* [Project folder structure](#project-folder-structure)
* [Integrated computer algebra system](#integrated-computer-algebra-system) _(sagemath / sagetex)_
  * [Executing inline code / Printing results](#executing-inline-code--printing-results)
  * [Executing/Typesetting code](#executingtypesetting-code)
  * [Inserting graphics and plots](#inserting-graphics-and-plots)
* Preconfigured functions
  * Import LTSpice simulations
  * Measurement data analysis
    * Tabulating
    * Plotting
    * Smoothing
  * Transfer function analysis
    * Bode diagram
    * Step response
    * Group delay
* Preconfigured commands
  * Include SVGs
  * Print/Format numbers, objects and variables
* Recommended and preconfigured packages
  * Draw circuits _(circuitikz)_
  * Print numbers _(siunitx)_

# Basics

As this template is based on the base template _([hampoelz/LaTeX-Template](https://github.com/hampoelz/LaTeX-Template))_ and adds only some commands and configurations for technical and scientific use, it is assumed that you are already familiar with the basics of the base template. On this page only the added commands and configurations are documented. The basic documentation of the base template can be found at [hampoelz/LaTeX-Template/wiki/02-Usage](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage). Knowledge about Python and SageMath is also recommended for the use of the template.

To help you get started with SageMath, here is a useful overview: [doc.sagemath.org/html/en/](https://doc.sagemath.org/html/en/). You can also play around a bit, and test your code by using SageMathCell to run your Sage code online before you use it: [sagecell.sagemath.org](https://sagecell.sagemath.org/). I strongly recommend testing complex code in SageMathCell beforehand, especially for larger documents, to avoid some headaches.

# Project folder structure

The template uses a common folder structure to keep even larger documents organized. Therefore it is recommended to stick to this folder structure. However, it is not absolutely necessary. In the following overview only the folders and files are listed, which were added in this template. A listing and description of the remaining folders and files can be found in the base template: [hampoelz/LaTeX-Template/wiki/02-Usage#project-folder-structure](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#project-folder-structure).

```
LaTeX-Document/
 +-- helpers/              # 
 |   +-- __init__.tex      # 
 |   +-- format.sage       # 
 |   +-- ltspice.sage      # 
 |   +-- measures.sage     # 
 |   +-- tf_analysis.sage  # 
 +-- scripts/
 |   +-- sage.bat          # 
 |   +-- ...
 +-- styles/
 |   +-- science.sty       # 
 |   +-- ...
 +-- tests/
 +-- ...
```

# Integrated computer algebra system

The template fully integrates the free open source mathematics system SageMath. It covers many aspects of mathematics, such as algebra, combinatorics, graph theory, numerics, number theory, analysis and statistics. It is based on existing open source packages, such as NumPy, SciPy, matplotlib, Sympy, Maxima, GAP, FLINT, R and many more. You can use the combined power of these packages via a common Python-based language.

To combine the power of SageMath and LaTeX, the template uses the sagtex package. It allows you to write Sage/Python code on the fly and easily access defined variables inside your document. 

## Executing inline code / Printing results

There are several ways to execute sage code and print results or values of other Python variables to your document. The most preferred way is to use the preconfigured LaTeX command `\var` as it automatically chooses the best formatting for you. This ensures that your output is best possible to read and interpret.

- `\var{<Sage code>}`: Takes whatever Sage code you give it, and formats its output using LaTeX to display results simply and nicely in the document. Depending on the object, the best possible representation is chosen. When outputting objects such as vectors or matrices, make sure you use math mode, so use dollar signs or a math environment. For numbers or non-mathematical objects, this is not necessarily required. If there is no mathematical object, simple text will be printed. You can fully customize the number format and also add SI units directly to the result. For more details see the section [Print/Format numbers, objects and variables](#printformat-numbers-objects-and-variables)

- `\sage{<Sage code>}`: This command is similar to `\var`, but the output is not fine-tuned and the formatting of numbers is not configurable. This can lead to difficult readability, especially for numbers. Also make sure you always use math mode, so use dollar signs or a displayed math environment as appropriate.

_Additional notes: Unlike `\sage`, the command `\var` tries to represent the result numerically if possible. Other examples showing the differences between these two commands can be found in the test PDF [LaTeX-Science-Template.pdf](https://github.com/hampoelz/LaTeX-Science-Template/releases/download/build/LaTeX-Science-Template.pdf)._

- `\sagestr{<Sage code>}`: This command is identical to `\sage`, but it does not format the output for the code you give it using LaTeX. It simply executes the Sage code and transfers the result to your document.

**❗ Important:** If strange or incorrect outputs are displayed or the document refuses to be build, first try to run the the `clean` task _(see section [Preconfigured Scripts/Tasks](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#preconfigured-scriptstasks) of the base template)_ to clean up temporary files and then rebuild the document.

For example, you can write something like this:

```tex
There are $26$ choices for each letter, and $10$ choices for
each digit, for a total of $26^3 \cdot 10^3 = \var{26^3*10^3}$
license plates.
```

and it will produce:

![image](https://user-images.githubusercontent.com/28979769/230738735-d3f83a94-1041-4ff6-8649-22ba25e56a15.png)

> **Note:** Since LaTeX will do macro expansion on whatever you give to `\var`, `\sage` or `\sagestr`, you can mix LaTeX variables and Sage variables! If you have defined the Sage variable `foo` to be `12` _(using, say, the sageblock environment)_, then you can do something like this:
>
> ```tex
> The prime factorization of the current page number plus foo is \var{factor(foo + \thepage)}.
> ```

## Executing/Typesetting code

There are also several LaTeX environments for typesetting and/or executing blocks of Sage and Python code:

- `sageblock`: Code written in this environment will be typeset into your document and executed. You can therefore print results or other defined variables later in your document.

- `sagesilent`: This environment is like sageblock, but it does not typeset any of the code - it only executes it. This is useful if you just want to access your results without showing the code in your document.

- `sageverbatim`: This environment is the opposite of the one above. Whatever you type will be typeset, but not executed. This allows you to typeset pseudo-code, code that will fail, or take too much time to execute.

**❗ Important:** If strange or incorrect outputs are displayed or the document refuses to be build, first try to run the the `clean` task _(see section [Preconfigured Scripts/Tasks](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#preconfigured-scriptstasks) of the base template)_ to clean up temporary files and then rebuild the document.

This means you can do something like this:

```tex
\begin{sageblock}
  var('x')
  f(x) = sin(x) - 1
  g(x) = log(x)
  h(x) = diff(f(x) * g(x), x)
\end{sageblock}
```

and then anytime later write in your document:

```tex
We have $h(2) = \sage{h(2)} = \var{h(2)}$, where $h$ is the derivative of the product of $f$ and $g$.
```

this will produce:

![image](https://user-images.githubusercontent.com/28979769/230738679-372afefb-c666-4d18-8942-6c04d3bfcadd.png)

## Inserting graphics and plots

You can also include plots WITHOUT the need to manually create a plot, export it as an EPS or PDF file and insert it yourself with the correct file name:

- `\sageplot{<graphics obj>}`: Plots the given Sage graphics object and inserts it into your document. It does not have to actually be a plot of a function, it can be any Sage graphics object.

Additional information can be found in the "Graphics and Plotting" section of the sagetex documentation: [sagetex.pdf](http://mirrors.ctan.org/macros/latex/contrib/sagetex/sagetex.pdf)

**❗ Important:** If strange or incorrect outputs are displayed or the document refuses to be build, first try to run the the `clean` task _(see section [Preconfigured Scripts/Tasks](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#preconfigured-scriptstasks) of the base template)_ to clean up temporary files and then rebuild the document.

> You need only worry about the logical/mathematical structure of your document ("I need a plot of the sine curve over the interval [0, 2π] here"), while SageTeX takes care of the gritty details of producing the file and sourcing it into your document.

You can insert a plot of a sine curve by writing this:

```tex
Here is a lovely graph of the sine curve:
\sageplot[width=.75\textwidth]{plot(sin(x), x, 0, 2*pi)}
```

in your document, it produces:

![image](https://user-images.githubusercontent.com/28979769/230739368-106181f6-473c-40a9-a148-d7c5bae63c8b.png)

# Todo

```
% cultural style for circuits
\ctikzset{european}                % european symbols
\ctikzset{american}                % american symbols
```
