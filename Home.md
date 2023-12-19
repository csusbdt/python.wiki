I'm running MacOS 11.7.10 (Big Sur).

I created GitHub project [[https://github.com/csusbdt/python]] to journal my experience.

I downloaded Python 3.12.1 for the Mac from [https://www.python.org/](https://www.python.org/) and installed.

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

After installation, I examined the contents of `/Applications/Python 3.12`.

`IDLE.app/` is the IDLE executable.

`Python Documentation.html` is an alias to `/Library/Frameworks/Python.framework/Versions/3.12/Resources/English.lproj/Documentation/index.html`,
which is where the local documentation files are stored.

`Icon?` defines an icon for the folder.
See [[Icon? file on OS X desktop](https://superuser.com/questions/298785/icon-file-on-os-x-desktop)](https://superuser.com/questions/298785/icon-file-on-os-x-desktop) for an extensive discussion.

`Python Launcher.app/` is the executable that runs Python in immediate mode with a command line interface.

`Install Certificates.command` is used once just after installation to install root certificates for making secure connections over the Internet.

`ReadMe.rtf`

`License.rtf`

`Update Shell Profile.command` can be run once after installation to make useful changes to `.bash_profile`.


