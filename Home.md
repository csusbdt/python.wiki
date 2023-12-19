I'm running MacOS 11.7.10 (Big Sur), which already has Python 3 installed as well as Python 2.
My MacBook is too old to install MacOS 12.x (Monterey).
I went through the following installation steps to update Python3.

Installation on your system will most likely be different.

I created GitHub project [[https://github.com/csusbdt/python]] to journal my experience.

I downloaded Python 3.12.1 for the Mac from [https://www.python.org/](https://www.python.org/) and installed.
This replaced the older version of Python3 that was already on my system.

From the installation window, I noted that installation includes the following:

* A Python programming language interpreter
* A _standard library_  
* An _integrated development environment_ named __IDLE__
* A program named __pip__ to download and install third-party packages from the [Python Package Index](https://pypi.org/)
* A graphical user interface (GUI) system named [Tcl/Tk 8.6](https://www.tcl.tk/) to write programs with a user interface with menus, buttons, text input boxes, and similar features

And, by clicking on _Install Certificates_ at the end of the install, I will get a bundle of default root certificates from the [certifi package](https://pypi.org/project/certifi/) that will enable programs I write to make secure connections over the Internet.

Note: Launching IDLE may ask for permission to access files in the Documents folder, but I can still choose other locations when opening and saving files.

I thought of the following exercises:

* Locate something ??? in the [Documentation Set](https://www.python.org/doc/).
* Provide a line of code that uses the standard library.
* Provide a line of code that does not use the standard library.
* Use a simple text editor to write a hello program and run from a terminal window.
* Use IDLE to write and run a hello program.
* Write a hello program that uses Tcl/Tk.
* Write a program that securely accesses a public API on the Internet.

After installation, I examined the contents of `/Applications/Python 3.12`, which are as follows.

* `IDLE.app/` is the IDLE executable.
* `Python Documentation.html` is an alias to a local copy of the Python documentation.
* `Icon?` defines an icon for the folder.
See [Icon? file on OS X desktop](https://superuser.com/questions/298785/icon-file-on-os-x-desktop)
for an extensive discussion.
* `Python Launcher.app/` is the executable that runs Python in immediate mode.
* `Install Certificates.command` is used once just after installation to install root certificates for making secure connections over the Internet.
* `ReadMe.rtf` contains text that appears during installation.
* `License.rtf` contains the license.
* `Update Shell Profile.command` is a script that I'm not sure about.

To run Python 3 and IDLE 3 from a terminal window, I use `python3` and `idle3`.
The extra "3" in the name won't be needed on systems that only have Python 3 installed.

