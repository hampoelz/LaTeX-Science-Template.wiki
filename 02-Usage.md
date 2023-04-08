> ⚠ Work in Progress ⚠ ... further information will be available soon

**Table of contents**

* [Basics](#basics)
* [Project folder structure](#project-folder-structure)
* [Integrated computer algebra system](#integrated-computer-algebra-system) _(sagemath / sagetex)_
  * [Executing/Typesetting code](#executingtypesetting-code)
  * [Printing variables and numbers](#printing-variables-and-numbers)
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
  * Print variables
* Preconfigured packages
  * Draw circuits _(circuitikz)_
  * Print numbers _(siunitx)_

# Basics

As this template is based on the base template _([hampoelz/LaTeX-Template](https://github.com/hampoelz/LaTeX-Template))_ and adds only some commands and configurations for technical and scientific use, it is assumed that you are already familiar with the basics of the base template. On this page only the added commands and configurations are documented. The basic documentation of the base template can be found at [hampoelz/LaTeX-Template/wiki/02-Usage](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage). Knowledge about Python and SageMath is also recommended for the advanced use of the template.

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

It allows you to write Sage/Python code on the fly and easily access defined variables all over your document:

## Executing/Typesetting code

There are several environments for typesetting and/or executing blocks of Sage/Python code:

- `sageblock`: Code written in this environment will be typeset into your document and executed. You can therefore print results or other defined variables later in your document.

- `sagesilent`: This environment is like sageblock, but it does not typeset any of the code - it only executes it. This is useful if you just want to access your results without showing the code in your document.

- `sageverbatim`: This environment is the opposite of the one above. Whatever you type will be typeset, but not executed. This allows you to typeset pseudo-code, code that will fail, or take too much time to execute.

## Printing variables and numbers

- `\var`
- `\sage`
- `\sagestr`

## Inserting graphics and plots

- `\sageplot`