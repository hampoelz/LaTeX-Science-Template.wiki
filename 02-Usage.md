**Table of contents**

* [Basics](#basics)
* [Project folder structure](#project-folder-structure)
* [Integrated computer algebra system](#integrated-computer-algebra-system) _(sagemath / sagetex)_
  * [Executing inline code / Printing results](#executing-inline-code--printing-results)
  * [Executing/Typesetting code](#executingtypesetting-code)
  * [Inserting graphics and plots](#inserting-graphics-and-plots)
* [Preconfigured functions](#preconfigured-functions)
  * [Import LTSpice simulations](#import-ltspice-simulations)
  * [Measurement data analysis](#measurement-data-analysis)
    * [Tabulating](#tabulating)
    * [Plotting](#plotting)
    * [Smoothing](#smoothing)
  * [Transfer function analysis](#transfer-function-analysis)
    * [Bode plot](#bode-plot)
    * [Group delay](#group-delay)
    * [Step response](#step-response)
* [Preconfigured commands](#preconfigured-commands)
  * [Print/Format numbers, objects and variables](#printformat-numbers-objects-and-variables)
  * [Include SVGs](#include-svgs)
* [Recommended and preconfigured packages](#recommended-and-preconfigured-packages)
  * [Print numbers](#print-numbers) _(siunitx)_
  * [Create graphics](#create-graphics) _(tikz)_
  * [Draw circuits](#draw-circuits) _(circuitikz)_
  * [Draw molecules](#draw-molecules) _(chemfig)_
  * [Chemistry macros](#chemistry-macros) _(chemmacros)_

# Basics

As this template is based on the base template _([hampoelz/LaTeX-Template](https://github.com/hampoelz/LaTeX-Template))_ and adds some commands and configurations for technical and scientific use, it is assumed that you are already familiar with the basics of the base template. On this page only the added commands and configurations are documented. The basic documentation of the base template can be found at [hampoelz/LaTeX-Template/wiki/02-Usage](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage). Knowledge about Python and SageMath is also recommended for the use of the template.

To help you get started with SageMath, here is a useful overview: [doc.sagemath.org/html/en/](https://doc.sagemath.org/html/en/). You can also play around a bit, and test your code by using SageMathCell to run your Sage code online before you use it: [sagecell.sagemath.org](https://sagecell.sagemath.org/). I strongly recommend testing complex code in SageMathCell beforehand, especially for larger documents, to avoid some headaches.

# Project folder structure

The template uses a common folder structure to keep even larger documents organized. Therefore it is recommended to stick to this folder structure. However, it is not absolutely necessary. In the following overview only the folders and files are listed, which were added in this template. A listing and description of the remaining folders and files can be found in the base template: [hampoelz/LaTeX-Template/wiki/02-Usage#project-folder-structure](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#project-folder-structure).

```
LaTeX-Document/
 +-- helpers/           # folder for preconfigured sage functions
 +-- scripts/
 |   +-- sage.bat       # wrapper to execute sagemath on windows
 |   +-- ...
 +-- styles/
 |   +-- science.sty    # style file for preconfigured scientific commands
 |   +-- main.sty       # file for configurations, enable/disable predefined packages
 |   +-- ...
 +-- tests/
 +-- ...
```

# Integrated computer algebra system

The template fully integrates the free open source mathematics system SageMath. It covers many aspects of mathematics, such as algebra, combinatorics, graph theory, numerics, number theory, analysis and statistics. It is based on existing open source packages, such as NumPy, SciPy, matplotlib, Sympy, Maxima, GAP, FLINT, R and many more. You can use the combined power of these packages via a common Python-based language.

To combine the power of SageMath and LaTeX, the template uses the sagtex package. It allows you to write Sage/Python code on-the-fly and easily access defined variables inside your document. 

## Executing inline code / Printing results

There are several ways to execute sage code and print results or values of other Python variables to your document. The most preferred way is to use the preconfigured LaTeX command `\var` as it automatically chooses the best formatting for you. This ensures that your output is best possible to read and interpret.

- `\var{<Sage code>}`: Takes whatever Sage code you give it, and formats its output using LaTeX to display results simply and nicely in the document. Depending on the object, the best possible representation is chosen. When outputting objects such as vectors or matrices, make sure you use math mode, so use dollar signs or a math environment. For numbers or non-mathematical objects, this is not necessarily required. If there is no mathematical object, simple text will be printed. You can fully customize the number format and also add SI units directly to the result. For more details see the section [Print/Format numbers, objects and variables](#printformat-numbers-objects-and-variables)

- `\sage{<Sage code>}`: This command is similar to `\var`, but the output is not fine-tuned and the formatting of numbers is not configurable. This can lead to difficult readability, especially for numbers. Also make sure you always use math mode, so use dollar signs or a displayed math environment as appropriate.

_Additional notes: Unlike `\sage`, the command `\var` tries to represent the result numerically if possible. Other examples showing the differences between these two commands can be found in the test PDF [LaTeX-Science-Template.pdf](https://github.com/hampoelz/LaTeX-Science-Template/releases/download/build/LaTeX-Science-Template.pdf)._

- `\sagestr{<Sage code>}`: This command is identical to `\sage`, but it does not format the output for the code you give it using LaTeX. It simply executes the Sage code and transfers the result to your document.

**ℹ Troubleshooting:** If strange or incorrect outputs are displayed or the document refuses to be build, first try to run the the `clean` task _(see section [Preconfigured Scripts/Tasks](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#preconfigured-scriptstasks) of the base template)_ to clean up temporary files and then rebuild the document.

For example, you can write something like this:

```tex
There are $26$ choices for each letter, and $10$ choices for
each digit, for a total of $26^3 \cdot 10^3 = \var{26^3*10^3}$
license plates.
```

and it will produce:

![image](https://user-images.githubusercontent.com/28979769/230738735-d3f83a94-1041-4ff6-8649-22ba25e56a15.png)

> **Note:** Since LaTeX will do macro expansion on whatever you give to `\var`, `\sage` or `\sagestr`, you can mix LaTeX variables and Sage variables! If you have defined the Sage variable `foo` to be $12$ _(using, say, the sageblock environment)_, then you can do something like this:
>
> ```tex
> The prime factorization of the current page number plus foo is \var{factor(foo + \thepage)}.
> ```

## Executing/Typesetting code

There are also several LaTeX environments for typesetting and/or executing blocks of Sage and Python code:

- `sageblock`: Code written in this environment will be typeset into your document and executed. You can therefore print results or other defined variables later in your document.

- `sagesilent`: This environment is like sageblock, but it does not typeset any of the code - it only executes it. This is useful if you just want to access your results without showing the code in your document.

- `sageverbatim`: This environment is the opposite of the one above. Whatever you type will be typeset, but not executed. This allows you to typeset pseudo-code, code that will fail, or take too much time to execute.

**ℹ Troubleshooting:** If strange or incorrect outputs are displayed or the document refuses to be build, first try to run the the `clean` task _(see section [Preconfigured Scripts/Tasks](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#preconfigured-scriptstasks) of the base template)_ to clean up temporary files and then rebuild the document.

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

You can also include plots WITHOUT the need to manually create a plot, export it as an EPS or PDF file and insert it yourself with the correct file name. You need only worry about the logical/mathematical structure of your document ("I need a plot of the sine curve over the interval $[0, 2\pi]$ here"), while SageTeX takes care of the gritty details of producing the file and sourcing it into your document.

- `\sageplot{<graphics obj>}`: Plots the given Sage graphics object and inserts it into your document. It does not have to actually be a plot of a function, it can be any Sage graphics object.

Additional information about `\sageplot` can be found in the "Graphics and Plotting" section of the sagetex documentation: [sagetex.pdf](http://mirrors.ctan.org/macros/latex/contrib/sagetex/sagetex.pdf)

To help you get started with plotting, here is a useful overview: [doc.sagemath.org/html/en/reference/plotting/](https://doc.sagemath.org/html/en/reference/plotting/)

**ℹ Troubleshooting:** If strange or incorrect outputs are displayed or the document refuses to be build, first try to run the the `clean` task _(see section [Preconfigured Scripts/Tasks](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage#preconfigured-scriptstasks) of the base template)_ to clean up temporary files and then rebuild the document

You can insert a plot of a sine curve by writing this:

```tex
Here is a lovely graph of the sine curve:
\sageplot[width=.75\textwidth]{plot(sin(x), x, 0, 2*pi)}
```

in your document, it produces:

![image](https://user-images.githubusercontent.com/28979769/230739368-106181f6-473c-40a9-a148-d7c5bae63c8b.png)

# Preconfigured functions

The template includes some preconfigured SageMath functions to simplify common scenarios:

## Import LTSpice simulations

LTSpice is a popular tool for circuit simulation and analysis. However, it does not provide a good way to insert high-quality simulation plots into documents. Taking screenshots of them is definitely not recommended, as this often leads to inconsistent sizes and poor quality. Furthermore, the axis labels are not optimal, which makes the plots look unprofessional.

Fortunately, the template comes with functions that allow you to import simulation data directly into your LaTeX document and plot it using SageMath. You can even process the data further if you need to. This is a powerful and flexible solution for including high-quality simulation plots in your document. 

### Exporting the simulation data from LTSpice

Before you can import simulations into you document, you need to export the data from LTSpice. To do this, follow these steps:

1. **Design and run your simulation in LTSpice**
2. **Right-click on the simulation plot and select `File` > `Export data as text`**
3. **Select the location for the exported data.** Since you want to import the data into your document, it is recommended to save the file in your document folder. _For example, you could create a subdirectory `src/simulations/` and save exported data there._
4. **Select the correct waveforms you want to export.** Select multiple waveforms by holding down the <kbd>ctrl</kbd> key while clicking. You can access each waveform you selected later in your analysis.
5. **For AC simulations, select a format between Cartesian and polar coordinates.** Select the appropriate format for your needs. _This option is not available for other simulation types._
6. **Click the "Export" button to save the data to the specified file.** Finally, you can import this data into your document for further processing.

### Importing and plotting simulation data

To access your simulation data, use the `LTSpice` class, which is available in the Sage environments. The class provides the following functions to import your data based on the format:

- `LTSpice.plot_data(<file>)`: Imports time domain data. Returns a dictionary containing the simulation data for each waveform.
- `LTSpice.plot_data_polar(<file>)`: Imports frequency domain data in polar form. Returns a dictionary containing the magnitude and phase data for each waveform.
- `LTSpice.plot_data_cartesian(<file>)`: Imports frequency domain data in cartesian form. Returns a dictionary containing the magnitude and phase data for each waveform. _During the import process, the data is converted into the polar form._

The waveform data is already merged and can be plotted directly after selecting the desired waveform:

```tex
\begin{sagesilent}
    my_simulation_data = LTSpice.plot_data("src/simulations/circuit.txt")
    my_simulation_data_Vout = my_simulation_data["V(out)"]

    my_simulation_plot = list_plot(
        my_simulation_data_Vout,
        axes_labels=["Time in $\\unit{\\second}$", "$V_{out}$ in $\\unit{\\volt}$"],
        axes_labels_size=1,
        gridlines=True,
        plotjoined=True,
        frame=True
    )
\end{sagesilent}

\begin{figure}
    \centering
    \sageplot{my_simulation_plot}
    \caption{Output characteristic \textbf{$V_{out} = f(t)$} of a ltspice simulation}
\end{figure}
```

```tex
\begin{sagesilent}
    my_simulation_data = LTSpice.plot_data_polar("src/simulations/bode.txt")
    my_simulation_data_mag, my_simulation_data_pha = my_simulation_data["V(out)"]

    my_simulation_plot_mag = list_plot(
        my_simulation_data_mag,
        scale='semilogx',
        figsize=[5.5,2],
        axes_labels=["Frequency in $\\unit{\\hertz}$", "Magnitude in $\\unit{\\decibel}$"],
        axes_labels_size=1,
        gridlines=True,
        plotjoined=True,
        frame=True
    )

    my_simulation_plot_pha = list_plot(
        my_simulation_data_pha,
        scale='semilogx',
        figsize=[5.5,2],
        axes_labels=["Frequency in $\\unit{\\hertz}$", "Phase in $\\unit{\\degree}$"],
        axes_labels_size=1,
        gridlines=True,
        plotjoined=True,
        frame=True
    )
\end{sagesilent}

\begin{figure}
    \centering
    \begin{subfigure}{\textwidth}
        \centering
        \sageplot{my_simulation_plot_mag}
    \end{subfigure}
    \quad
    \begin{subfigure}{\textwidth}
        \centering
        \sageplot{my_simulation_plot_pha}
    \end{subfigure}
    \caption{Magnitude and phase response of a ltspice simulation}
\end{figure}
```

If you would like to use the simulation data for further analysis, please note that the data has been merged with `data = list(zip(x, y))` to allow direct plotting. To extract the $x$ and $y$ values back, use `x, y = list(zip(*data))`:

```python
my_simulation_data = LTSpice.plot_data("src/simulations/circuit.txt")
my_simulation_data_Vout = my_simulation_data["V(out)"]

time, volts = list(zip(*my_simulation_data_Vout))
```

## Measurement data analysis

For easy processing of measurement data, the template provides the `Measures` class:

- `Measures(<titles>, <list of values>)`: Initialise a Measures object with your column titles of the measured values and their values. With this object you can later create a measurement table and plot and/or smooth the data.

The `titles` parameter should be a list of strings describing each column of data. For example, if your data consists of three columns representing resistance, voltage and current respectively, you would specify the following titles:

```python
titles = [
    "$R$ in $\\unit{\\ohm}$",
    "$V$ in $\\unit{\\volt}$", 
    "$I$ in $\\unit{\\milli\\ampere}$"
]
```

The `values` parameter should be a list of lists, with each sub-list representing a row of measurement data. Each row should contain the corresponding values specified in the title parameter. To continue the example above, let's assume that our resistance at the first measuring point is $100\Omega$, the voltage is $3.5V$ and the current is $35mA$, then you would provide the following values:

```python
values = [
    # [R, V, I],
    [100, 3.5, 35],
    [..., ..., ...],
]
```

The complete example would look like this:

```tex
\begin{sagesilent}
    my_measured_data = Measures(
        [
            "$R$ in $\\unit{\\ohm}$",
            "$V$ in $\\unit{\\volt}$", 
            "$I$ in $\\unit{\\milli\\ampere}$"
        ],
        [
            [100, 3.5, 35],
            [..., ..., ...],
        ]
    )
\end{sagesilent}
```

If you would like to use the data for further analysis, you can use the following properties of your Measures object to conveniently access the data:

- `Measures.rows`: Returns a list of lists, where each sublist represents a row of measurement data. Each row contains the corresponding values specified in the title parameter.
- `Measures.columns`: Is similar to `rows`, but with columns.

The Measures object defined above would thereby output the following data:

```python
my_measured_data.rows
# returns:
# [ [R  , V  , I ], [..., ..., ...], ... ]
# [ [100, 3.5, 35], [..., ..., ...], ... ]

my_measured_data.columns
# returns:
# [ [R  , ...], [V  , ...], [I , ...] ]
# [ [100, ...], [3.5, ...], [35, ...] ]
```

### Tabulating

After you initialised your Measures object, just insert the property `Measures.table` of your Measures object with `\var` or `\sage` at the desired position in your document: _(The Measures object used is the one from the previous example)_

```tex
\begin{table}
    \centering
    \renewcommand{\arraystretch}{1.2}
    \sage{my_measured_data.table}
\end{table}
```

To ensure that the values in the table are printed uniformly, you can also round/expand them to a specific decimal place. To do this, you can specify the optional parameter `ndigits` when creating your Measures object:

- `Measures(<titles>, <list of values>, <ndigits>)`: Initialise a Measures object and round/expand the values in the measures table to `ndigits` decimal places.

You can specify a single number for the `ndigits` parameter to round all columns to the same number of decimal places:

```python
my_measured_data = Measures(titles, values, ndigits=2)
```

  | $R$      | $V$    | $I$     |
  |:--------:|:------:|:-------:|
  | $100.00$ | $3.50$ | $35.00$ |

Or you can specify a array of numbers to handle each column individually. The array must contain as many values as columns were specified in the `titles` and `values` parameter of your Measures object. In the example above we have defined 3 columns ($R$, $V$ and $I$), therefore the array for the `ndigits` parameter have to contain 3 values:

```python
my_measured_data = Measures(titles, values, ndigits=[0, 2, 1])
```

  | $R$   | $V$    | $I$    |
  |:-----:|:------:|:------:|
  | $100$ | $3.50$ | $35.0$ |

With some pseudo data, the table would look something like this:

![image](https://user-images.githubusercontent.com/28979769/230795261-e3d1ec97-add1-459a-91d8-a89d616227ec.png)

### Plotting

To create a plot from your measurement data, use the `plot_data` function of your Measures object. 

- `Measures.plot_data(<x_index>, <y_index>)`: Get the data for plotting from your measurement data. Use the parameters `x_index` and `y_index` to specify the columns from your data that you want to plot.

As an example, we plot the voltage as a function of the resistance. We have to determine the indexes of the required columns. In our case, the resistance is in the first column and therefore has the index $0$, the column with the voltages is in the second place and therefore has the index $1$: _(The Measures object used is the one from the previous example)_

```tex
\begin{sagesilent}
    index_R = 0
    index_U = 1
    index_I = 2

    my_measured_data_plot = list_plot(
        my_measured_data.plot_data(index_RL, index_Ua),
        figsize=[5.5,2],
        axes_labels=["$R$ in $\\unit{\\ohm}$", "$V$ in $\\unit{\\volt}$"],
        axes_labels_size=1
    )
\end{sagesilent}

\begin{figure}
    \centering
    \sageplot{my_measured_data_plot}
    \caption{Output characteristic \textbf{$V = f(R)$} with measured data}
\end{figure}
```

Using the pseudo data from the table, the plot would look something like this:

![image](https://user-images.githubusercontent.com/28979769/230794907-b1447225-22f4-4a51-929a-9e05cfed2c9e.png)

### Smoothing

To smooth your measurement data, use the `g1d_smooth` function of your Measures object. This function applies a Gaussian filter to your data and then performs spline interpolation to generate a smooth curve.

- `Measures.g1d_smooth(<x_index>, <y_index>, <sigma>, <num>, <connect>)`: Smooth data using a Gaussian 1D filter and spline interpolation. Use the parameters `x_index` and `y_index` to specify the columns from your data that you want to plot. Control the smoothing with `sigma`. Set the number of points in the smoothed curve with `num`. Enable the `connect` parameter if you want to connect the smoothed curve to the original data points.

The parameter `sigma` refers to the standard deviation of the Gaussian filter. A higher value of sigma results in a smoother curve, but potentially reducing the ability to capture small variations in the data. Conversely, a lower value of sigma results in less smoothing, but may preserve more of the small-scale features of the data. The optimal value of sigma depends on the data to be analysed and the desired degree of smoothing. The default value is $2$.

The `num` parameter specifies the number of data points to use in the smoothed output. It controls the number of points that will be used to create the smoothed curve. Increasing the num parameter will result in a smoother curve with more points, while decreasing the num parameter will result in a more jagged curve with fewer points. The default value for this parameter is $300$.

If the `connect` parameter is set to $True$, the smoothed data is connected to the first and last point of the original data to ensure that the smoothed data matches the original data at the beginning and end of the graph. This can be useful if the original data is very noisy or there are only a few data points. When set to $False$ _(the default)_, the smoothed data passes only through the data points of the Gaussian filtering and interpolation.

As an example, we can smooth and interpolate our data and plot it. Again, we have to determine the indexes of the required columns. In our case, the resistance is in the first column and therefore has the index $0$, the column with the voltages is in the second place and therefore has the index $1$: _(The Measures object used is the one from the previous example)_

```tex
\begin{sagesilent}
    index_R = 0
    index_U = 1
    index_I = 2

    my_measured_data_smooth_plot = line(
        my_measured_data.g1d_smooth(index_R, index_U, sigma=0.75, connect=True),
        figsize=[5.5,2],
        axes_labels=["$R$ in $\\unit{\\ohm}$", "$V$ in $\\unit{\\volt}$"],
        axes_labels_size=1,
        linestyle="--"
    )
\end{sagesilent}

\begin{figure}
    \centering
    \sageplot{my_measured_data_smooth_plot}
    \caption{Output characteristic \textbf{$V = f(R)$} with interpolated data}
\end{figure}
```

By smoothing the pseudo data and overlaying it with the original points, the graph would look something like this:

![image](https://user-images.githubusercontent.com/28979769/230795029-57e8bec4-06f4-4066-a033-987774abc2f8.png)

If you would like to use the smoothed and interpolated data for further analysis, please note that the data has been merged with `data = list(zip(x, y))` to allow direct plotting. To extract the $x$ and $y$ values back, use `x, y = list(zip(*data))`:

```python
my_smoothed_data = my_measured_data.g1d_smooth(index_R, index_U, sigma=0.75, connect=True),

ohms, volts = list(zip(*my_smoothed_data))
```

## Transfer function analysis

The transfer function is a mathematical tool used to analyze linear systems in electrical engineering. It measures the ratio of output-to-input in the frequency domain and provides useful insight into the behavior of a system. The analysis includes bode plot, step response and group delay construction.

For easy analysis of transfer functions, the template provides the `TransferFunction` class:

- `TransferFunction(<expr>, <freq_start>, <freq_stop>, <freq_steps>)`: Represents a linear time-invariant system _(lti)_ for analysis. Use the `expr` parameter to specify the expression of your transfer function (in terms of the Laplace variable $s$). A valid Sage expression is required. Using the parameters `freq_start`, `freq_stop` and `freq_steps` you set the start and stop frequency of your analysis in Hz as the number of steps in which the intermediate frequency is increased.

As a reminder: $j \omega$ is expressed as Laplace variable $s$ due to the Laplace transformation. Where $j$ is the imaginary unit and $\omega$ is the frequency in radians per second ($\omega = 2 \pi f$). 

As an example, we create a TransferFunction object of a simple RL high-pass filter using the following transfer function:

$$
F_{(jw)} = \frac{v_{out}}{v_{in}} = \frac{jwL}{jwL+R} = \underbrace{\frac{sL}{sL+R}}_{\textrm{use this as expr}}
$$

For the resistor, for example, choose $100\Omega$ and for the coil $530mH$. Furthermore, the filter should be analyzed in a frequency range from $1Hz$ _(`freq_start`)_ to $10kHz$ _(`freq_stop`)_, in $1Hz$ steps _(`freq_steps`)_. This results in the following code:

```tex
\begin{sagesilent}
    s = var('s')
    R = 100
    L = 0.530

    expr = (s*L)/(R+s*L)
    
    my_filter = TransferFunction(expr, freq_start=1, freq_stop=10000, freq_steps=1)
\end{sagesilent}
```

### Bode plot

The bode plot displays the transfer function in the frequency domain as two plots: One plot for magnitude and another for phase, where the magnitude is in decibels and the phase is in degrees. The template provides functions to generate data for a bode plot analysis from your TransferFunction object. You can obtain the data for frequency domain in hertz or in radians per second.

- `TransferFunction.plot_data_freq_mag_bode()`: Returns the magnitude data of the transfer function, where the frequency is in hertz and the magnitude is in decibels.

- `TransferFunction.plot_data_freq_pha_bode()`: Returns the phase data of the transfer function, where the frequency is in hertz and the phase is in degrees.

- `TransferFunction.plot_data_omeg_mag_bode()`: This command is like `plot_data_freq_mag_bode()`, but instead of the frequency in hertz the angular frequency in radians per second is used.

- `TransferFunction.plot_data_omeg_pha_bode()`: This command is like `plot_data_freq_pha_bode()`, but instead of the frequency in hertz the angular frequency in radians per second is used.

The data is already merged and can be plotted directly: _(The transfer function object used is the one from the previous example)_

```tex
\begin{sagesilent}
    my_bode_plot_mag = list_plot(
        my_filter.plot_data_freq_mag_bode(),
        scale='semilogx',
        figsize=[5.5,2],
        axes_labels=["Frequency in $\\unit{\\hertz}$", "Magnitude in $\\unit{\\decibel}$"],
        axes_labels_size=1,
        gridlines=True,
        plotjoined=True,
        frame=True
    )

    my_bode_plot_pha = list_plot(
        my_filter.plot_data_freq_pha_bode(),
        scale='semilogx',
        figsize=[5.5,2],
        axes_labels=["Frequency in $\\unit{\\hertz}$", "Phase in $\\unit{\\degree}$"],
        axes_labels_size=1,
        gridlines=True,
        plotjoined=True,
        frame=True
    )
\end{sagesilent}

\begin{figure}
    \centering
    \begin{subfigure}{\textwidth}
        \centering
        \sageplot{my_bode_plot_mag}
    \end{subfigure}
    \quad
    \begin{subfigure}{\textwidth}
        \centering
        \sageplot{my_bode_plot_pha}
    \end{subfigure}
    \caption{Magnitude and phase response of a RL high-pass filter}
\end{figure}
```

This example would result in the following bode plot:

![image](https://user-images.githubusercontent.com/28979769/230894142-c98ecf27-c088-47a3-a2f2-60e16cd36af7.png)

If you would like to use the data for further analysis, please note that the data has been merged with `data = list(zip(x, y))` to allow direct plotting. To extract the $x$ and $y$ values back, use `x, y = list(zip(*data))`:

```python
my_bode_data_mag = my_filter.plot_data_freq_mag_bode()

freq, mag = list(zip(*my_bode_data_mag))
```

### Group delay

The group delay is the time delay experienced by the various frequency components of the input signal. It provides information about the distortion of the signal due to the system. The template provides functions to generate data for a group delay analysis from your TransferFunction object. You can obtain the data for frequency domain in hertz or in radians per second. 

- `TransferFunction.get_group_delay(<w>)`: Calculates the group delay of the transfer function at the given angular frequency `w`.

- `TransferFunction.plot_data_freq_gd(<f_start>, <f_stop>)`: Returns the group delay data of the transfer function, where the frequency is in hertz and the group delay in seconds. By default, the frequency range of your TransferFunction object is used. However, you can manually specify a range using the `f_start` and `f_stop` parameters.

- `TransferFunction.plot_data_omeg_gd(<w_start>, <w_stop>)`: This command is like `plot_data_freq_gd()`, but instead of the frequency in hertz the angular frequency in radians per second is used.

The data is already merged and can be plotted directly: _(The transfer function object used is the one from the previous example)_

```tex
\begin{sagesilent}
    my_group_delay_plot = list_plot(
        my_filter.plot_data_freq_gd(f_stop=1500),
        figsize=[5.5,2],
        axes_labels=["Frequency in $\\unit{\\hertz}$", "Time in $\\unit{\\second}$"],
        axes_labels_size=1,
        gridlines=True,
        plotjoined=True,
        frame=True
    )
\end{sagesilent}

\begin{figure}
    \centering
    \sageplot{my_group_delay_plot}
    \caption{Group delay of a RL high-pass}
\end{figure}
```

This example would result in the following group delay plot:

![image](https://user-images.githubusercontent.com/28979769/230916438-de4115e7-14cf-4e40-b1b5-088197c57113.png)

If you would like to use the data for further analysis, please note that the data has been merged with `data = list(zip(x, y))` to allow direct plotting. To extract the $x$ and $y$ values back, use `x, y = list(zip(*data))`:

```python
my_group_delay_data = my_filter.plot_data_freq_gd()

freq, time = list(zip(*my_group_delay_data))
```

To calculate the group delay at a frequency of $100Hz$, you can use the following code:

```python
f = 100
w = 2*pi*f

my_group_delay_f100 = my_filter.get_group_delay(w) # returns 7.957*10^−4
```

### Step response

The step response is the output of the system if the input is a step function. It provides information about the transient response of the system. The template provides a function to generate data for a step response analysis from your TransferFunction object:

- `TransferFunction.plot_data_step()`: Returns the step response data of the transfer function, with time in seconds and the output of the system at that time.

The data is already merged and can be plotted directly: _(The transfer function object used is the one from the previous example)_

```tex
\begin{sagesilent}
    my_step_response_plot = list_plot(
        my_filter.plot_data_step(),
        figsize=[5.5,2],
        axes_labels=["Time in $\\unit{\\second}$", "Amplitude"],
        axes_labels_size=1,
        gridlines=True,
        plotjoined=True,
        frame=True
    )
\end{sagesilent}

\begin{figure}
    \centering
    \sageplot{my_step_response_plot}
    \caption{Step response of a RL high-pass}
\end{figure}
```

This example would result in the following step response plot:

![image](https://user-images.githubusercontent.com/28979769/230917968-169e200c-d700-4a5f-99c8-75bdace85db1.png)

If you would like to use the data for further analysis, please note that the data has been merged with `data = list(zip(x, y))` to allow direct plotting. To extract the $x$ and $y$ values back, use `x, y = list(zip(*data))`:

```python
my_step_response_data = my_filter.plot_data_step()

time, amp = list(zip(*my_step_response_data))
```

# Preconfigured commands

To simplify common scenarios, the template contains some preconfigured LaTeX commands:

## Print/Format numbers, objects and variables

Execute Sage code and print the result formatted using LaTeX in the document. Numbers are further formatted by the siunitx package to provide the best readability and high configurability. Optionally, also an SI unit can be attached directly.

**Usage:**
  - `\var{<Sage code>}`
  - `\var{<Sage code>, <ndigits>}`

Depending on the object, the best possible representation is chosen. Result are represented numerically, if possible. If there is no mathematical object, simple text will be printed. 

**Note:** When outputting objects such as vectors or matrices, make sure you use math mode, so use dollar signs or a displayed math environment as appropriate. For numbers or non-mathematical objects, this is not necessarily required. 

The `ndigits` parameter is used to specify the number of decimal places for the printed number. This will round your number to the desired digit if `ndigits` is less than the number of decimal places of your number, otherwise your decimal places will be supplemented with zeros. If the parameter is not specified, unnecessary zeros are trimmed automatically. In case your number contains too many decimal places, they will be rounded to an easily readable number.

You can customize the number format according to your requirements. You may want to change the decimal marker, the separator for the group of digits, or the symbol for the complex root. More advanced settings are also available, such as the range for the exponent, to print numbers in scientific form. A set of commonly used settings can be found in the file `styles/main.sty` in the section "Configurations" > "technical / scientific". To apply an appropriate configuration, uncomment it.

> For even more configurations, check out the documentation of the siunitx package: [siunitx.pdf](http://mirrors.ctan.org/macros/latex/contrib/siunitx/siunitx.pdf)

Examples showing the formatting of mathematical objects can be found in the test PDF [LaTeX-Science-Template.pdf](https://github.com/hampoelz/LaTeX-Science-Template/releases/download/build/LaTeX-Science-Template.pdf).

To append a unit to your result, use the following command:

**Usage:**
- `\SIvar{<Sage code>}{<Unit>}`
- `\SIvar{<Sage code>, <ndigits>}{<Unit>}`

The command works exactly the same as `\var`. The unit must be specified with the corresponding macro. These are entered in a method very similar to the reading of the unit name in English. For easier access, below are lists of available macros. Further information as well as abbreviations for the macros are available in the siunitx package documentation: [siunitx.pdf](http://mirrors.ctan.org/macros/latex/contrib/siunitx/siunitx.pdf)

### SI prefixes

  |Prefix|Command  |Symbol|Power  |   |Prefix|Command  |Symbol|Power  |
  |------|---------|:----:|------:|---|------|---------|:----:|------:|
  |quecto|`\quecto`|  q   |  $-30$|   |deca  |`\deca`  |  da  |    $1$|
  |ronto |`\ronto` |  r   |  $-27$|   |hecto |`\hecto` |  h   |    $2$|
  |yocto |`\yocto` |  y   |  $-24$|   |kilo  |`\kilo`  |  k   |    $3$|
  |atto  |`\atto`  |  a   |  $-18$|   |mega  |`\mega`  |  M   |    $6$|
  |zepto |`\zepto` |  Z   |  $-21$|   |giga  |`\giga`  |  G   |    $9$|
  |femto |`\femto` |  f   |  $-15$|   |tera  |`\tera`  |  T   |   $12$|
  |pico  |`\pico`  |  p   |  $-12$|   |peta  |`\peta`  |  P   |   $15$|
  |nano  |`\nano`  |  n   |   $-9$|   |exa   |`\exa`   |  E   |   $18$|
  |micro |`\micro` |  µ   |   $-6$|   |zetta |`\zetta` |  Z   |   $21$|
  |milli |`\milli` |  m   |   $-3$|   |yotta |`\yotta` |  Y   |   $24$|
  |centi |`\centi` |  C   |   $-2$|   |ronna |`\ronna` |  R   |   $27$|
  |deci  |`\deci`  |  d   |   $-1$|   |quetta|`\quetta`|  Q   |   $30$|

### SI base units

  |Unit    |Command    |Symbol|
  |--------|-----------|:----:|
  |ampere  |`\ampere`  |  A   |
  |candela |`\candela` |  cd  |
  |kelvin  |`\kelvin`  |  K   |
  |kilogram|`\kilogram`|  kg  |
  |metre   |`\metre`   |  m   |
  |mole    |`\mole`    | mol  |
  |second  |`\second`  |  S   |

### SI derived units

  |Unit          |Command         |Symbol|   |Unit     |Command     |Symbol|
  |--------------|----------------|:----:|---|---------|------------|:----:|
  |becquerel     |`\becquerel`    |  Bq  |   |newton   |`\newton`   |  N   |
  |degree Celsius|`\degreeCelsius`|  °C  |   |ohm      |`\ohm`      |  Ω   |
  |coulomb       |`\coulomb`      |  C   |   |pascal   |`\pascal`   |  Pa  |
  |farad         |`\farad`        |  F   |   |radian   |`\radian`   | rad  |
  |gray          |`\gray`         |  Gy  |   |siemens  |`\siemens`  |  S   |
  |hertz         |`\hertz`        |  Hz  |   |sievert  |`\sievert`  |  Sv  |
  |henry         |`\henry`        |  H   |   |steradian|`\steradian`|  sr  |
  |joule         |`\joule`        |  J   |   |tesla    |`\tesla`    |  T   |
  |lumen         |`\lumen`        |  lm  |   |volt     |`\volt`     |  V   |
  |katal         |`\katal`        | kat  |   |watt     |`\watt`     |  W   |
  |lux           |`\lux`          |  lx  |   |weber    |`\weber`    |  Wb  |

### Non-SI units _accepted for use with the International System of Units_

  |Unit             |Command             |Symbol|   |Unit                 |Command             |Symbol|
  |-----------------|--------------------|:----:|---|---------------------|--------------------|:----:|
  |astronomicalunit |`\astronomicalunit` |  au  |   |hour                 |`\hour`             |  h   |
  |bel              |`\bel`              |  B   |   |litre                |`\litre`            |  L   |
  |dalton           |`\dalton`           |  Da  |   |                     |`\liter`            |  L   |
  |day              |`\day`              |  d   |   |minute (plane angle) |`\arcminute`        |  ′   |
  |decibel          |`\decibel`          |  dB  |   |minute (time)        |`\minute`           | min  |
  |degree           |`\degree`           |  °   |   |second (plane angle) |`\arcsecond`        |  ′′  |
  |electronvolt     |`\electronvolt`     |  eV  |   |neper                |`\neper`            |  Np  |
  |hectare          |`\hectare`          |  ha  |   |tonne                |`\tonne`            |  t   |

### Binary prefixes

  |Prefix|Command|Symbol|Power|
  |------|-------|:----:|----:|
  |kibi  |`\kibi`|  Ki  | $10$|
  |mebi  |`\mebi`|  Mi  | $20$|
  |gibi  |`\gibi`|  Gi  | $30$|
  |tebi  |`\tebi`|  Ti  | $40$|
  |pebi  |`\pebi`|  Pi  | $50$|
  |exbi  |`\exbi`|  Ei  | $60$|
  |zebi  |`\zebi`|  Zi  | $70$|
  |yobi  |`\yobi`|  Yi  | $80$|

## Include SVGs

Embed SVG graphics into your document. This command works exactly the same as `\includegraphics`, but allows you to include svgs.

- **Usage:** `\includesvg[<Options>]{<File>}`

Inkscape is required to use this command. Note that Inkscape needs to be present in your PATH environment variable.

# Recommended and preconfigured packages

The template includes some useful packages to simplify common scenarios. A few not-so-common ones are not enabled by default. They can be activated in the file `styles/main.sty` under the "Enable or disable packages" > "technical / scientific packages" section. To activate a package, uncomment the corresponding line.

## Print numbers

The siunitx package provides a comprehensive set of tools for typesetting units and numbers in a consistent and easy-to-read manner. It allows you to easily enter numbers with units and format them according to established conventions, such as using a thin space between the value and the unit and ensuring consistent use of units and symbols in a document. The package also provides extensive support for scientific notation, complex numbers, and uncertainties in measurements. It is an essential tool for anyone working with technical or scientific text in LaTeX. Many parts of the template use functions from this package to format numbers.

This package is enabled by default as some template functions depend on it.

A set of commonly used settings can be found in the file `styles/main.sty` in the section "Configurations" > "technical / scientific". To apply an appropriate configuration, uncomment it. For more configurations, check out the documentation of the siunitx package: [siunitx.pdf](http://mirrors.ctan.org/macros/latex/contrib/siunitx/siunitx.pdf)

If you want to print Sage objects, see the section [Print/Format numbers, objects and variables](#printformat-numbers-objects-and-variables).

- `\num{<Number>}`: Automatically format the specified number.

- `\unit{<Unit>}` Typeset the symbol for a unit. Each unit and SI prefix has its corresponding macro.  These are entered in a method very similar to the reading of the unit name in English.

- `\qty{<Number>}{<Unit>}`: Combines the functionality of `\num` and `\unit`. A collection of units and prefixes can be found in section [Print/Format numbers, objects and variables](#si-prefixes).

useful links:
- using siunitx: http://mirrors.ctan.org/macros/latex/contrib/siunitx/siunitx.pdf

## Create graphics

The tikz package provides a powerful and flexible system for creating high-quality graphics and diagrams directly in LaTeX documents. With tikz, you can create complex graphics with a variety of shapes, colors, and styles, as well as advanced features such as shading, transparency, and blending. Tikz also provides support for creating animations and interactive graphics, making it a popular choice for creating technical illustrations, flowcharts, and diagrams in a variety of fields, from mathematics and physics to computer science and engineering.

This package is enabled by default.

useful links:
- tikz wiki: https://en.wikibooks.org/wiki/LaTeX/PGF/TikZ
- using tikz: http://mirrors.ctan.org/graphics/pgf/base/doc/pgfmanual.pdf

## Draw circuits

The circuitikz package provides a powerful and flexible system for creating high-quality electrical circuit diagrams directly in LaTeX documents. With circuitikz, you can create a variety of circuit components such as resistors, capacitors, transistors, and more in a simple syntax that closely resembles the natural language of circuit design. The package also includes support for creating your own circuit symbols as well as labeling and annotating schematics.

This package is enabled by default.

**Note:** You can use the `\SIvar` command within circuits to insert values directly from Sage calculations.

The template contains two commands, for more beautiful voltage and current arrows. The position of the voltage or current arrow must still be specified with the parameter $v$ or $i$ on the node.

- `\voltage{<Node>}{<Label}`: Draw an voltage arrow along the specified node
- `\current{<Node>}{<Label>}`: Draw an inline current arrow on the specified node

As an example, let's draw a simple RL circuit:

```tex
\ctikzset{american}   % american symbols
%\ctikzset{european}   % european symbols

\begin{figure}
    \centering
    \begin{circuitikz}
        \coordinate (in+) at (0,0);
        \coordinate (in-) at (0,-2);+

        \draw
        (in+) to[R=$R$,name=R1,i>^,o-] ++(4,0) coordinate (aux1)
        to[short,-o] ++(2,0) coordinate (out+)

        (aux1) to[cute inductor=$L$,*-*] (aux1 |- in-)

        (in-) to[short,o-o] (in- -| out+) coordinate (out-)

        (in+) to[open,name=inV,v] (in-)
        (out+) to[open,name=outV,v^] (out-)
        ;

        \current{R1}{$I$}
        \voltage{inV}{$V_{in}$}
        \voltage{outV}{$V_{out}$}
    \end{circuitikz}
\end{figure}
```

this will produce:

![image](https://user-images.githubusercontent.com/28979769/230973280-e07af2d3-f418-42c8-afbe-e83fd8944fb0.png)

useful links:
- using circuitikz: http://mirrors.ctan.org/graphics/pgf/contrib/circuitikz/doc/circuitikzmanual.pdf

## Draw molecules

The chemfig package provides a convenient and intuitive system for drawing chemical structures and reactions directly in LaTeX documents. With chemfig, you can easily create complex molecular diagrams using syntax that closely resembles the natural language of chemistry, such as specifying atoms and bonds with simple text-based commands. The package also supports a variety of chemical structures and reactions, including rings, chains, double bonds and more.

This package is disabled by default.

useful links:
- using chemfig: http://mirrors.ctan.org/macros/generic/chemfig/chemfig-en.pdf

## Chemistry macros

The chemmacros package is a comprehensive toolkit for chemists that provides a wide range of macros and commands for entering various chemical elements and compounds, as well as reactions and spectra. With chemmacros, you can easily create custom environments for different types of chemical reactions, as well as easily enter and format NMR and IR spectra. The package also provides support for chemical formulas, equations, and units, and includes functions for numbering and referencing chemical compounds and reactions.

This package is disabled by default.

useful links:
- using chemmacros: http://mirrors.ctan.org/macros/latex/contrib/chemmacros/chemmacros-manual.pdf