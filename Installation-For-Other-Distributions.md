Typically this package is built for other distros such as; Fedora and openSUSE Leap.
Packages for distributions other than Debian, Raspbian and Ubuntu can only be found on the openSUSE Build Service.

# Installing from the OpenSUSE Build Service Repository
* Please follow the the following link

	https://software.opensuse.org//download.html?project=home%3Am-grant-prg&package=lixbackups
* Select the distribution of interest.
* Select 'Add repository and install manually'
* Follow the instructions given choosing between Debian and Raspbian.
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
