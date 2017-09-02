The latest version of macOS, Sierra, comes with Python 2.7 preinstalled. The further development of Python 2 has ended and Python 2 will retire in 2020. Enter the current production release, Python 3.

Before we install Python 3, we need to install the GNU Compiler Collection (GCC). The recommended method of doing this is to get [XCode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12) from the Mac App Store. After it finishes installing, open it and let it perform its first time setup. After it is done you can close XCode. If you perform a fresh install of XCode, you will need to add the command line tools by running `xcode-select --install` in terminal.

We will need a package manager (pip). Pip comes packaged with an install of [Homebrew](https://brew.sh/). To install Homebrew and pip, run `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`.

Now we can install Python 3 with `brew install python3`.  
Confirm the install and current version with `python3 --version`.  
Python 3 is now installed.

NOTE: When running pip commands, use `pip3` to point to Python 3, using just `pip` will point to the system Python and we don't want to mess with that.