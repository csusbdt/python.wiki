I'm running MacOS 11.7.10 (Big Sur).

I created GitHub project [[https://github.com/csusbdt/python]] to journal my experience.

I downloaded Python 3.12.1 for the Mac from [https://www.python.org/](https://www.python.org/) and installed.

From the installation window, I noted that installation includes the following:

* A Python programming language interpreter
* A __standard library__ that allows interaction with the operating system 
* An _integrated development environment_ named __IDLE__
* A program named __pip__ to download and install third-party packages from the [Python Package Index](https://pypi.org/)
* A graphical user interface (GUI) system named [Tcl/Tk 8.6](https://www.tcl.tk/) to write programs with a user interface with standard features such as menus, buttons, text input boxes, etc.

And, by clicking on _Install Certificates_ at the end of the install, I will get a bundle of default root certificates from the [certifi package](https://pypi.org/project/certifi/) that will enable programs I write to make secure connections over the Internet.

Note: Launching IDLE may ask for permission to access files in the Documents folder, but I can still choose other locations when opening and saving files.

Apple Silicon Mac support

On Apple Silicon Macs, it is possible to run Python either with native ARM64 code or under Intel 64 emulation using Rosetta2. This option might be useful for testing or if binary wheels are not yet available with native ARM64 binaries.  To  easily force Python to run in emulation mode, invoke it from a command line shell with the python3-intel64 command instead of just python3.

Other changes

For other changes in this release, see the What's new section in the [Documentation Set](https://www.python.org/doc/) for this release and its Release Notes link at https://www.python.org/downloads/.


