Debian and Raspbian packages are built and hosted at the openSUSE Build Service (OBS).

**_N.B. Packages used to be hosted at Bintray, this option is now deprecated. If you used the Bintray repositories please see the 'Bintray' section below._**

# To setup the OpenSUSE Build Service repository
* Please follow the the following link

	https://software.opensuse.org//download.html?project=home%3Am-grant-prg&package=lixbackups
* Select 'Debian'
* Select 'Add repository and install manually'
* Follow the instructions given choosing between Debian and Raspbian.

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

# The deprecated Bintray repository
The folks at Bintray are removing the service as of May 2021. Anyone using the Bintray repositories must convert to using OBS as described above before the end of April. I shall continue to push new package releases to Bintray until then.

To avoid apt error messages you must also remove the Bintray entry from your apt sources. This involves either:-
* Editing your sources.list file and removing any Bintray entry by for example:-
* * sudo vim /etc/apt/sources.list, or
* By removing the file containing the Bintray entry from /etc/apt/sources.list.d/filename.list
