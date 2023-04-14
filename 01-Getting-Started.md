## **Supported Operating Systems:**
- [x] [Windows](#windows)
  - [Automatic Setup](#automatic-setup-windows)
  - [Manual Setup](#manual-setup-windows)
- [x] [Linux](#linux)
  - [Manual Setup](#manual-setup-linux)

# Windows

## Automatic Setup (Windows)

This project comes with script that will install and configure all the necessary software on first run and set up your document based on this template. No administrative permissions are required.

**Important:** In case you have already installed TeXLive before April 2023, update your installation to TeXLive 2023 or a newer version, or just uninstall the old TeXLive before running this installation script.

> _**Note:** This script will install SageMath v9.2 which was released in 2020. Since this is the latest, well working SageMath version, that also provides pre-built Windows binaries. If you need a specific version of SageMath, you should consider a manual installation._

_Depending on what programs you have already installed **up to ~10 GB** could be downloaded and installed._

The script can be run multiple times to set up multiple documents.

1. Navigate to the folder where you want to create a new document _(Note: The script will create a new subfolder there for the document files)_
3. Copy and paste the following command into the File Explorer address bar or into a console and press <kbd>Enter</kbd>:

```ps
cmd /v /c "set "NAME=LaTeXDocument" && curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Science-Template/main/scripts/install.bat -o "!NAME!.bat" && ".\!NAME!.bat""
```

Name the folder of document files directly by replacing `LaTeXDocument` at the beginning of the command with the name you want.

> _Troubleshooting:_
> - _Installation gets stuck on a Texlive package: Try to press <kbd>Enter</kbd>_
> - _Building the document is not possible after successful installation: Try to restart VS Code._

_See [Usage](https://github.com/hampoelz/LaTeX-Science-Template/wiki/02-Usage) section to learn more about how to use the template._

## Manual Setup (Windows)

**Required software**:

- [git](https://gitforwindows.org/) _≥ v2.22_
- [vs-code](https://code.visualstudio.com/)
- [sagemath](https://www.sagemath.org/) _≥ v9.2_
- a TeX distribution _([texlive](https://www.tug.org/texlive/) ≥ 2023 or [miktex](https://miktex.org/) for example)_
- [latexmk](https://ctan.org/pkg/latexmk/)
- [luatex](https://ctan.org/pkg/luatex)
- [lacheck](https://ctan.org/pkg/lacheck)

> **It is not recommended to use MikTeX!** If you still want to use MikTeX, make sure you have a [perl](https://www.perl.org/) distribution _([strawberry-perl](https://strawberryperl.com/) for example)_ installed on your system and that the packages are up-to-date.

**Important:** If you have already installed TeXLive before April 2023, update your installation to TeXLive 2023 or a newer version.

Note that there are some important things to keep in mind when installing SageMath manually:

- If you choose to use the [pre-built SageMath Windows binaries](https://github.com/sagemath/sage-windows/releases/tag/0.6.2-9.2), please note that the latest version that works well is SageMath v9.2 which was released in 2020. According to the SageMath documentation, it is recommended to install SageMath via WSL2.

- If you choose to install SageMath via [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install), be aware that many Linux distributions do not provide up-to-date SageMath binaries, especially Debian and Ubuntu. **According to the SageMath documentation, you should not use any version of Sage older than 9.2!** For information about the versions of SageMath packages in different distributions, visit [repology.org: sagemath](https://repology.org/project/sagemath/versions).

Regardless of the installation method you choose, you have to add a [wrapper script](https://github.com/hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat) to your PATH environment variable so that your LaTeX document will recognize the SageMath installation. It is mandatory that the script is named `sage.bat`. The script can be found at: [hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat](https://github.com/hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat)

You also need to make SageTeX known to your TeX distribution. To do this, see the section "Make SageTeX known to TeX" in the [SageTeX installation guide](https://doc.sagemath.org/html/en/tutorial/sagetex.html#sec-sagetex-install).

After everything is installed, set up your document based on this template:

1. The first thing you need to do is create a new folder where the document will come
2. Initialize a new Git repository in this folder using the `git init` command
3. Run the following command:

```ps
curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Science-Template/main/scripts/update.bat -o ..\update.bat && ..\update.bat && del ..\update.bat
```

Open the folder with vscode and you can start writing.

_See [Usage](https://github.com/hampoelz/LaTeX-Science-Template/wiki/02-Usage) section to learn more about how to use the template._

# Linux

## Manual Setup (Linux)

**Required software**:

- [git](https://git-scm.com/) _≥ v2.22_
- [perl](https://www.perl.org/)
- [vs-code](https://code.visualstudio.com/)
- [sagemath](https://www.sagemath.org/) _≥ v9.2_
- [sagetex](https://github.com/sagemath/sagetex)
- [texlive-full](https://www.tug.org/texlive/) _≥ 2023_
- [jq](https://stedolan.github.io/jq/) _(only required on devices with ARM architecture)_

Be aware that many Linux distributions do not provide up-to-date TeXLive and SageMath binaries, especially Debian and Ubuntu. **According to the SageMath documentation, you should not use any version of Sage older than 9.2! Furthermore, the template requires at least TexLive version 2023!** For information about the versions of SageMath packages in different distributions, visit [repology.org: sagemath](https://repology.org/project/sagemath/versions). For TeXLive packages visit [repology.org: texlive](https://repology.org/project/texlive/versions).

Therefore, it is recommended to use an ArchLinux-based distribution, as the latest packages are available there:

```bash
# Install git, perl, jq, texlive, sagemath and sagetex
sudo pacman -S git perl jq texlive-most texlive-latexextra texlive-bibtexextra biber sagemath sagetex

# Install vs-code
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/visual-studio-code-bin.git
cd visual-studio-code-bin
makepkg -si
```

> **⚠️ Warning:** If you're using a Debian-based distribution, the `texlive-full` package takes up around 6GB of disk space, you can save around 3GB by installing texlive without docs, lang packs and cjk packs. You can find a tutorial for this at https://gist.github.com/shivams/0e62b79aaef345560c11aa1862b7029c

After everything is installed, you can now set up your document based on this template:

1. Create a folder
2. Initialize a new Git repository in this folder
3. Run the following command:

```bash
curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Science-Template/main/scripts/update.sh -o ../update.sh && bash ../update.sh && rm ../update.sh
```

Open the folder with vscode and you can start writing.

_See [Usage](https://github.com/hampoelz/LaTeX-Science-Template/wiki/02-Usage) section to learn more about how to use the template._