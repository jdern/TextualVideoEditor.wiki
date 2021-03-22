# Welcome to the TextualVideoEditor wiki!
Textual Video Editor is a Python program that accept some input script to manipulate video. Video can be cut, joined, modified. You can add some subtitle, some titles, some effets, add some sounds, some noise, some pictures, some animation, some logo, or generate some frames.

The language is very basic. Instructions are starting by a keyword (list below) and some parameters separated by spaces. Some parameters are mandatory (they are at the beginning of the instruction just after keyword) and some other are optional, they are at the end of the instruction. Blank lines are considered as comments. Textual comments are strating with #.
Arguments can have several types like text, time, color, boolean, position as described in the following description. For some instructions, some parameters are optional, they are in parenthesis in the following description.

# Maintainers wanted!

As there are more and more people seeking support (270 open issues as of Jan. 2021!) and all the MoviePy maintainers seem busy, we'd love to hear about developers interested in giving a hand and solving some of the issues (especially the ones that affect you) or reviewing pull requests. Open an issue or contact us directly if you are interested. Thanks!
Installation


# Installation
## Install moviepy

MoviePy depends on the Python modules NumPy, Imageio, Decorator, and Proglog, which will be automatically installed during MoviePy's installation. 

The software FFMPEG should be automatically downloaded/installed (by imageio) during your first use of MoviePy (installation will take a few seconds). If you want to use a specific version of FFMPEG, follow the instructions in config_defaults.py. In case of trouble, provide feedback.

Installation by hand: download the sources, either from PyPI or, if you want the development version, from GitHub, unzip everything into one folder, open a terminal and type:
`$ (sudo) python setup.py install`

Installation with pip: if you have pip installed, just type this in a terminal:
`$ (sudo) pip install moviepy`

If you have neither setuptools nor ez_setup installed, the command above will fail. In this case type this before installing:
`$ (sudo) pip install setuptools`

You can install moviepy with all dependencies via:
`$ (sudo) pip install moviepy[optional]`

Once you have installed ImageMagick, MoviePy will try to autodetect the path to its executable. If it fails, you can still configure it by setting environment variables (see the documentation).

You will need one or several of the following packages:

* The Python Imaging Library (PIL) or, even better, its branch Pillow: `pip install Pillow`
* Scipy: `pip install --user scipy`
* Scikit: `pip install -U scikit-image`
* OpenCV 2.4.6 or a more recent version (one that provides the package cv2): `pip install opencv-python`
* Matplotlib: `pip install -U matplotlib`
* Numpy: `pip install numpy`
* gtts: `pip install gTTS`
* Natsort: `pip install natsort`
* Cairocffi: `pip install gizeh`
* Gizeh: `pip install gizeh`

## Installation of TextualVideoEditor

Just download the zip file from Github, uncompress to a chosen directory.
Main file is TextualVideoEditor.py
In this file choose the right location of ImageMagic library by editing the following line:
os.environ["IMAGEMAGICK_BINARY"] = r"/opt/homebrew/Cellar/imagemagick/7.0.11-2/bin/convert"

For some effects, a bug in in moviepy drawing.py require a correction to a line as in the copy of drawing.py stored in MoviePyModifiedFiles.
So replace the original file by this one or just do the same correction as stated in the comment #JD

# Contribute

TextualVideoEditor is open-source software originally written by Jérôme DERN and released under the MIT licence. The project is hosted on GitHub, where everyone is welcome to contribute, ask for help or simply give feedback. 

You can also discuss the project on Reddit. These are preferred over GitHub issues for usage questions and examples.