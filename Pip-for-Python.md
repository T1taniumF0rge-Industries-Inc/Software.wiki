# Pip for Python

## About pip/pip3:

Pip (or Preferred Installer Program) is the [package installer](https://packaging.python.org/guides/tool-recommendations/) for Python. You can use pip to install packages (like Pillow or Pygame) from the [Python Package Index](https://pypi.org/) and other indexes. Pip3 is just pip but running on Python above version 3.0.0 and is only required if you have both Python 2 and Python 3 installed, in which case regular pip will most likely default to Python 2

## Install pip:

To install pip, you to go to [Pypa's repository](https://github.com/pypa/pip) or to [Pypa's website](https://pip.pypa.io/en/stable/installation/) and follow the instructions on how to install, use or find pip if you don't have it on your PC although most of the Python3 interpreters will install pip/pip3 automatically, usually located in the `scripts` folder (more on that later) of your Python installation so try the steps below first, might save you time eventually.

## Use pip to install modules:

After you have pip/pip3 installed, go to your computer's terminal (Mac Terminal, Windows Command Prompt, PowerShell, etc...) and type `pip install` + the module's name. *Example:* `pip install pygame`. Using `pip3 install` will also work if you have pip3. ⚠ Make sure the module is compatible with your interpreter version. If the module installed correctly, you should get a positive output. If it failed, it should prompt an error. You can either search the error up or send an email to us (Contact info in [section 10](https://github.com/T1taniumF0rge/Software/blob/Main/CODE_OF_CONDUCT.md#10-contact-info) of our Code of Conduct). We will try our best to respond and help you. For most users, you should have Python 3.8 or over as most modules won't install if your version is older.

> [!NOTE]
> If your command prompt displays an error along the lines of `command not found`, `Bad command or file name`, you may have to run pip from the directory from where it is located. To find it, find your Python installation (there are many ways to do this, such as tracing back shortcuts that run python by right-clicking on them and clicking `Open File Location`), then navigate to the `scripts` folder, where usually pip is installed. Run a terminal from there and install all the modules that you need. If you want to make this process easier next time, we recommend that you add pip to path, which can be done easily using a simple script on the internet or adding directly to terminal environment variables.

> [!TIP]
>
> To install these modules faster, download the requirements.txt file in the [`PySoft`](https://github.com/T1taniumF0rge/Software/blob/Main/PySoft/requirements.txt), then run "pip install -r requirements.txt" in the same directory where you downloaded that text file. Note that if you have to run pip from the `scripts` folder, you may have to specify the full file name path with the drive name included (for easier installation next time, you might want to consider adding Pip to PATH but it is not required)! Pip will automatically find the newest compatible versions of these modules, and this could be more convenient than manually installing every single module. However it is not recommended if you are low on hard disk space as some modules may take up a lot of space, in which case it is recommended to choose which modules to install manually to check how much disk space they will use, as pip doesn't tell you how much disk space they will take before installation.
> 