**Table of contents**

* [Basics](#basics)
* [Project folder structure](#project-folder-structure)
* Integrated computer algebra system (SageMath)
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

> ⚠ Work in Progress ⚠ ... further information will be available soon