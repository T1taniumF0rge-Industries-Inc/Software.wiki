# Pip for Python

## About pip/pip3:

Pip (or Preferred Installer Program) is the [package installer](https://packaging.python.org/guides/tool-recommendations/) for Python. You can use pip to install packages (like Pillow or Pygame) from the [Python Package Index](https://pypi.org/) and other indexes. Pip3 is just pip but running on Python above version 3.0.0.

## Install pip:

To install pip, you to go to [Pypa's repository](https://github.com/pypa/pip) or to [Pypa's website](https://pip.pypa.io/en/stable/installation/) and follow the instructions on how to install pip if you don't have it on your PC although most of the Python3 interpreters will install pip3 automatically.

## Use pip to install modules:

After you have pip/pip3 installed, go to your computer's terminal (Mac Terminal, Windows Command Prompt, PowerShell, etc...) and type `pip install` + the module's name. *Example:* `pip install pygame`. Using `pip3 install` will also work if you have pip3. ⚠ Make sure the module is compatible with your interpreter version. If the module installed correctly, you should get a positive output. If it failed, it should prompt an error. You can either search the error up or send an email to us (Contact info in [section 10](https://github.com/GamerSoft24/Software/blob/Main/CODE_OF_CONDUCT.md#10-contact-info) of our Code of Conduct). We will try our best to respond and help you.

> [!TIP]
>
> To install these modules faster, download the requirements.txt file in the `PySoft` folder, then run `pip install -r requirements.txt` in the same directory where you downloaded that text file. Note that if you have to run pip from the scripts folder, you may have to specify the full file name path with the drive name included! Pip will automatically find the newest compatible versions of these modules, and this could be more convenient than manually installing every single module. However it is not recommended if you are low on hard disk space.