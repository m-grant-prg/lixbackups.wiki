This package is available for Ubuntu.
It is hosted in 2 places; LaunchPad and the OpenSUSE Build Service (OBS). Both hosts should contain up-to-date packages for all currently maintained versions of Ubuntu. The only differences between the two is that LaunchPad is the development focus for the packaging source of this package for all Debian-based distributions supported, and OBS has packages in repositories for many other distributions.
There is really no difference between the two hosts when just consuming the package, but to aid a choice, a rule of thumb could be:-
* If you only use Ubuntu then use the LaunchPad repository.
* If you use multiple distributions choose the OBS repository.

# Installing from LaunchPad Personal Package Archive (PPA) (Repository)
This package is available in a Personal Package Archive (PPA). If you add this PPA to your software sources then you can easily install, update and remove the package.

To view the details of this PPA please follow the link below:-
* https://code.launchpad.net/~m-grant-prg/+archive/ubuntu/utils

To add this PPA to your system please type the following:-
* sudo apt-get install software-properties-common
* sudo add-apt-repository ppa:m-grant-prg/utils

To install this package please type the following:-
* sudo apt-get update
* sudo apt-get install lixbackups
* Shares must be set up as needed.
* After only the initial installation run setup.sh from the $pkglibexecdir directory.

	To find the script location on your system:-

	type 'find / -path */lixbackups/setup.sh 2>/dev/null'.

	Typically $pkglibexecdir is something like /usr/lib/x86_64-linux-gnu/PACKAGE so as root or sudo you would:-

	type '/usr/lib/x86_64-linux-gnu/lixbackups/setup.sh'.

	Answer the prompts from the setup script.

	Subsequent to the initial installation, config files can only be modified with an editor, setup.sh will not work.

* Edit the '.files' and '.exclude' files as required.

	These files are located in the $sysconfdir/lixbackups directory.

To uninstall this package at any time please type:-
* sudo apt-get remove lixbackups

# Installing from the OpenSUSE Build Service Repository
* Please follow the the following link

	https://software.opensuse.org//download.html?project=home%3Am-grant-prg&package=lixbackups
* Select 'Ubuntu'
* Select 'Add repository and install manually'
* Follow the instructions given.
* Shares must be set up as needed.
* After only the initial installation run setup.sh from the $pkglibexecdir directory.

	To find the script location on your system:-

	type 'find / -path */lixbackups/setup.sh 2>/dev/null'.

	Typically $pkglibexecdir is something like /usr/lib/x86_64-linux-gnu/PACKAGE so as root or sudo you would:-

	type '/usr/lib/x86_64-linux-gnu/lixbackups/setup.sh'.

	Answer the prompts from the setup script.

	Subsequent to the initial installation, config files can only be modified with an editor, setup.sh will not work.

* Edit the '.files' and '.exclude' files as required.

	These files are located in the $sysconfdir/lixbackups directory.
