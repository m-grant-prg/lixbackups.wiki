There is a choice of two repositories for Debian and Raspbian installation; OpenSUSE Build Service (OBS) and Bintray.
OBS will provide packages for all supported versions of Debian and Raspbian.
Bintray will contain packages for the latest stable version of Debian and Raspbian. The reason for this difference is that packages in this repo are manually built as opposed to being built by a build farm.

# To setup the OpenSUSE Build Service repository
* Please follow the the following link

	https://software.opensuse.org//download.html?project=home%3Am-grant-prg&package=lixbackups
* Select 'Debian'
* Select 'Add repository and install manually'
* Follow the instructions given choosing between Debian and Raspbian.

# To setup the Bintray repository
To add this repository to your system please type the following:-
* sudo apt-get install software-properties-common apt-transport-https
* For Debian:- sudo add-apt-repository 'deb https://dl.bintray.com/mgrantprg/debian-utils buster stable'
* For Raspbian:- sudo add-apt-repository 'deb https://dl.bintray.com/mgrantprg/raspbian-utils buster stable'
* wget -qO - https://bintray.com/user/downloadSubjectPublicKey?username=mgrantprg | sudo apt-key add -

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
