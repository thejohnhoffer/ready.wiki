## Bash/Shell Setup

Source: [Neon Education 2017](http://neondataskills.org/setup/setup-git-bash-Python).

#### Install Bash for Windows

1. Download the Git for Windows [installer][1].
2. Run the installer and follow the steps bellow: 
    1. Click on "Next".
    2. Click on "Next".
    3. Click on "Next".
    4. Click on "Next".
    5. Click on "Next".
    6. ** Select "Use Git from the Windows Command Prompt" and click on "Next". ** If you forgot to do this programs that you need for the workshop will not work properly. If this happens rerun the installer and select the appropriate option. 
    7. Click on "Next". ** Keep "Checkout Windows-style, commit Unix-style line endings" selected. **
    8. ** Select "Use Windows' default console window" and click on "Next". **
    9. Click on "Next".
    10. Click on "Finish".

This will provide you with both Git and Bash in the Git Bash program.

#### Install Bash for Mac OS

The default shell in all versions of Mac OS X is bash, so no need to install anything. You access bash from the Terminal (found in `/Applications/Utilities`).

#### Install Bash for Linux

The default shell is usually bash. There is no need to install anything.

## Git Setup

Git is a version control system that lets you track who made changes to what when and has options for easily updating a shared or public version of your code on [GitHub][2].

#### Install Git for Windows

Git should be installed on your computer as part of your Bash install.

#### Install Git on Mac OS

Install Git on Mac by [downloading](https://git-scm.com/download/mac) and running the most recent installer.

#### Install Git on Linux

If Git is not already available on your machine you can install it via your package manager. For Debian/Ubuntu run `sudo apt-get install git` and for Fedora run `sudo yum install git`.

##  Python Setup

[Python][8] is a popular language for scientific computing and data science, as well as being a great for general-purpose programming.

####  Install Anaconda on Windows 

Download and install [Anaconda][11]. Download the default Python 3.x installer, and make sure to check **Make Anaconda the default Python**.

####  Install Anaconda on Mac OS

Download and install [Anaconda][11] from Continuum. Download the Python 3.x installer. For the graphical installer, use all of the defaults for installation. For the command-line installer open Terminal, navigate to the directory with the download then enter:

`bash Anaconda3-4.3.1-MacOSX-x86_64.sh`

####  Install Anaconda on Linux 

Download the 3.x [installer][12] that matches your operating system and save it in your home folder. 

Open a terminal window. Type

`bash Anaconda-`

and then press tab. The name of the file you just downloaded should appear.

Press enter. You will follow the text-only prompts. When there is a colon at the bottom of the screen press the down arrow to move down through the text. Type `yes` and press enter to approve the license. Press enter to approve the default location for the files. Type `yes` and press enter to set Anaconda as the default python.

[1]: https://git-for-windows.github.io/
[2]: https://github.com/
[3]: https://help.github.com/articles/supported-browsers/
[4]: http://software-carpentry.org/
[5]: https://www.youtube.com/watch?v=9LQhwETCdwY
[6]: http://sourceforge.net/projects/git-osx-installer/files/
[7]: http://stackoverflow.com/questions/32893412/command-line-tools-not-working-os-x-el-capitan
[8]: http://python.org
[9]: http://jupyter.org
[10]: http://ipython.org/ipython-doc/2/install/install.html#browser-compatibility
[11]: https://www.continuum.io/downloads
[12]: http://continuum.io/downloads.html