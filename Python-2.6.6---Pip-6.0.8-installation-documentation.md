#Python 2.6.6  - Pip 6.0.8 installation
Soteria will be using Python2.6.6 and a package installer "pip" for integrated libraries that will be used for tools.
Pip will allow the technology and art teams to stay on stable versions while working on the game, as well as having access to updated modules for use in both Unity and Maya. We will also be using virtual environments to house this data on users machines, allowing the team to update independently from their main admin user in regard to package management within python. At the end of this project, you will be able to delete one folder and everything you used will poof! Fun stuff! :beer: 

###Windows
_Since Windows is the best operating system (windows does not come natively with python. :-1:  ), we have to use two files to install the content onto your machine in the cleanest way possible._

__Main Files__
+ inst_Win64
+ install

__Installation for windows is as follows:__
+ Navigate to the latest Git commit folder __"TechArt/ExternalTools/pipeline_setup"__
+ Choose the appropriate operating system (__win -> win64__)
+ In the installers folder, you must first install python and pip using __inst_Win64.bat__
+ When this bat file is finished running, you may now install virtualenv using __install.bat__
+ Make cool stuff (Wesley can give you tools now)

_Win Notes:_
If you plan on using a computer provided by DePaul University, let me (Wesley Bondie) know so that we can make sure you get past all of the administrator access goodness. __If you use a 32 bit machine, let me know, I can make you a special installer, since you're a special person.__

###OSX
_OSX comes with python installed. When you bought your computer, I bet you didn't know you were already that awesome. Our install process makes this only one click away._  :neckbeard:

__Main Files__
+ osx_install.sh

__Installation for OSX is as follows:__
+ Navigate to the latest Git commit folder __"TechArt/ExternalTools/pipeline_setup"__
+ Choose the appropriate operating system (__mac__)
+ In the installers folder, install everything using __osx_install.sh__ by using __open with->other->All Applications->utilities/terminal__
+ Make cool stuff (Wesley can give you tools now)

_OSX Notes:_
If you plan on using a computer provided by DePaul University, let me (Wesley Bondie) know so that we can make sure you get past all of the administrator access goodness.