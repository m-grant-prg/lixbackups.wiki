This package is available for Ubuntu. It is hosted on LaunchPad.
# To setup the LaunchPad Personal Package Archive (PPA) (repository)
This package is available in a Personal Package Archive (PPA). If you add this PPA to your software sources then you can easily install, update and remove the package.

To view the details of this PPA please follow the link below:-
* https://code.launchpad.net/~m-grant-prg/+archive/ubuntu/utils

To add this PPA to your system please type the following:-
* sudo apt-get install software-properties-common
* sudo add-apt-repository ppa:m-grant-prg/utils

# To install this package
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

# To uninstall this package
* sudo apt-get remove lixbackups
