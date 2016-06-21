## Prerequisites and Development environment

### Windows

1. Install [Visual Studio](https://www.visualstudio.com/).  The community edition works great and is free!
1. Clone the repository or download a source ZIP.
1. In the source code folder you'll find a file named `runprebuild.bat` - run this file to generate the project file for Visual Studio.
1. Open the resulting project file in Visual Studio and build it!

NOTE: If you downloaded a release zipfile under windows and compiled it, you will have to unblock all executable files in the /bin directory before halcyon will run properly. This can be done by using powershell as noted here: https://marcofranssen.nl/unblock-downloaded-files-with-powershell/

### Ubuntu Linux 64bit

Linux support is a work in progress.  Right now it builds, but may not run like it should.

1. Install [Mono and MonoDevelop](http://www.mono-project.com/docs/getting-started/install/linux/#debian-ubuntu-and-derivatives)
	```
	sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
	
	echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
	
	sudo apt-get update
	```
1. Clone the repository or download a source ZIP.
1. In the source code folder you'll find a file named `runprebuild.sh` - run this file to generate the project file so that MonoDevelop can open it.
1. Open the resulting project file in MonoDevelop and build it!

## Collaboration, Development, Debugging

While there are several ways to go once you've decided you want to dig in, the best way is to fork the repo, make our changes to your fork, and then send us a pull request!

## Deploying / Installing

TODO...