## **Supported Operating Systems:**
- [x] [Windows](#windows)
  - [Automatic Setup](#automatic-setup-windows)
  - [Manual Setup](#manual-setup-windows)
- [x] [Linux](#linux)
  - [Manual Setup](#manual-setup-linux)

# Windows

## Automatic Setup (Windows)

This project comes with script that will install and configure all the necessary software on first run and set up your document based on this template. No administrative permissions are required.

> _**Note:** This will install SageMath v9.2 which was released in 2020. Since this is the latest, well working SageMath version, that also provides pre-built Windows binaries. If you need a specific version of SageMath, you should consider a manual installation._

_Depending on what programs you have already installed **up to ~10 GB** could be downloaded and installed._

The script can be run multiple times to set up multiple documents.

1. Navigate to the folder where you want to create a new document
3. Copy and paste the following command into the File Explorer address bar or into a console and press <kbd>Enter</kbd>:

```ps
cmd /v /c "set "NAME=LaTeXDocument" && curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Science-Template/main/scripts/install.bat -o "!NAME!.bat" && ".\!NAME!.bat""
```

Name the folder of document files directly by replacing `LaTeXDocument` at the beginning of the command with the name you want.

> _Troubleshooting:_
> - _Installation gets stuck on a Texlive package: Try to press <kbd>Enter</kbd>_
> - _Document Compilation is not possible after successful installation: Try to restart VS Code._

_See [Usage](https://github.com/hampoelz/LaTeX-Science-Template/wiki/02-Usage) section to learn more about how to use the template._

## Manual Setup (Windows)

**Required software**:

- [git](https://gitforwindows.org/)
- [vs-code](https://code.visualstudio.com/)
- [sagemath](https://www.sagemath.org/)
- a TeX distribution _([miktex](https://miktex.org/) or [texlive](https://www.tug.org/texlive/) for example)_
- [latexmk](https://ctan.org/pkg/latexmk/)
- [luatex](https://ctan.org/pkg/luatex)
- [lacheck](https://ctan.org/pkg/lacheck)

> **It is not recommended to use MikTeX!** If you still want to use MikTeX, make sure you have a [perl](https://www.perl.org/) distribution _([strawberry-perl](https://strawberryperl.com/) for example)_ installed on your system.

Note that there are some important things to keep in mind when installing SageMath manually:

- If you choose to use the [pre-built SageMath Windows binaries](https://github.com/sagemath/sage-windows/releases/tag/0.6.2-9.2), please note that the latest version that works well is SageMath v9.2 which was released in 2020. According to the SageMath documentation, it is recommended to install SageMath via WSL2.

- If you choose to install SageMath via [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install), be aware that many Linux distributions do not provide up-to-date SageMath binaries, especially Debian and Ubuntu. **According to the SageMath documentation, you should not use any version of Sage older than 9.2!** For information about the versions of SageMath packages in different distributions, visit [repology.org: sagemath](https://repology.org/project/sagemath/versions).

Regardless of the installation method you choose, you have to add a [wrapper script](https://github.com/hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat) to your PATH environment variable so that your LaTeX document will recognize the SageMath installation. It is mandatory that the script is named `sage.bat`. The script can be found at: [hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat](https://github.com/hampoelz/LaTeX-Science-Template/blob/main/scripts/sage.bat)

After everything is installed, set up your document based on this template:

1. The first thing you need to do is create a new folder where the document will come
2. Initialized a new Git repository in this folder using the `git init` command
3. Run the following command:

```ps
curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Science-Template/main/scripts/update.bat -o ..\update.bat && ..\update.bat && del ..\update.bat
```

Open the folder with vscode and you can start writing.

_See [Usage](https://github.com/hampoelz/LaTeX-Science-Template/wiki/02-Usage) section to learn more about how to use the template._

# Linux

## Manual Setup (Linux)

**Required software**:

- [git](https://git-scm.com/)
- [vs-code](https://code.visualstudio.com/)
- [texlive-full](https://www.tug.org/texlive/)
- [jq](https://stedolan.github.io/jq/) (only required on devices with ARM architecture)

If you're using a Debian-based distribution, use these commands to install everything:

> ⚠️ Warning
>
> The `texlive-full` package takes up around 6GB of disk space, you can save around 3GB by installing texlive without docs, lang packs and cjk packs. Below you will find a tutorial.

```bash
# Install git, perl and jq
sudo apt install git perl jq

# Install vs-code
# credits: https://code.visualstudio.com/docs/setup/linux
sudo apt install wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
rm -f packages.microsoft.gpg

sudo apt install apt-transport-https
sudo apt update
sudo apt install code

# Install texlive-full ...
sudo apt install texlive-full

# ... or install texlive-full without docs, lang packs and cjk packs ...
# credits: https://gist.github.com/shivams/0e62b79aaef345560c11aa1862b7029c
sudo apt install `sudo apt --assume-no install texlive-full | awk '/The following additional packages will be installed/{f=1;next} /Suggested packages/{f=0} f' | tr ' ' '\n' | grep -vP 'doc$' | grep -vP 'texlive-lang' | grep -vP 'latex-cjk' | tr '\n' ' '`

# ... and install the language packs selectively. For example:
sudo apt install texlive-lang-english texlive-lang-european texlive-lang-german
```

After everything is installed, you can now set up your document based on this template:

1. Create a folder
2. Initialized a new Git repository in this folder
3. Run the following command:

```bash
curl -s https://raw.githubusercontent.com/hampoelz/LaTeX-Science-Template/main/scripts/update.sh -o ../update.sh && bash ../update.sh && rm ../update.sh
```

Open the folder with vscode and you can start writing.

_See [Usage](https://github.com/hampoelz/LaTeX-Science-Template/wiki/02-Usage) section to learn more about how to use the template._