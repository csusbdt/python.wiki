I'm running MacOS 11.7.10 (Big Sur).

I created GitHub project [[https://github.com/csusbdt/python]] to journal my experience.

I downloaded Python 3.12.1 for the Mac from [https://www.python.org/](https://www.python.org/) and installed.

From the installation window, I noted that installation includes the following:

* A Python programming language interpreter
* A __standard library__ to _allow easy access to macOS features_ 
* An _integrated development environment_ named __IDLE__
* A program named __pip__ to download and install third-party packages from the [Python Package Index](https://pypi.org/), which is Python code that I can use in programs I write.

And, by clicking on _Install Certificates_ at the end of the install, I will get a bundle of default root certificates from the [certifi package](https://pypi.org/project/certifi/) that will enable programs I write to make secure connections over the Internet.


Install Options

You can control some aspects of what is installed by this package. To see the options, click on the Customize button in the Installation Type step of the macOS installer app.  Click on a package name in the list shown to see more information about that option,
  
Using IDLE or other Tk applications 

This package includes its own private version of Tcl/Tk 8.6. It does not use any system-supplied or third-party supplied versions of Tcl/Tk.

Due to new security checks on macOS 10.15 Catalina, when launching IDLE macOS may open a window with a message "Python" would like to access files in your Documents folder.  This is normal as IDLE uses your Documents folder as its default when opening and saving files; you can still choose other locations in the Open and Save file dialog windows.  Click on the OK button to proceed.

Apple Silicon Mac support

On Apple Silicon Macs, it is possible to run Python either with native ARM64 code or under Intel 64 emulation using Rosetta2. This option might be useful for testing or if binary wheels are not yet available with native ARM64 binaries.  To  easily force Python to run in emulation mode, invoke it from a command line shell with the python3-intel64 command instead of just python3.

Other changes

For other changes in this release, see the What's new section in the [Documentation Set](https://www.python.org/doc/) for this release and its Release Notes link at https://www.python.org/downloads/.


