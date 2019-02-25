# configure and make Installation
a) ... Download either the source or distribution tarball (the .tar.gz file)
	from:-

https://github.com/m-grant-prg/lixbackups/releases

b) ... Extract the tarball preserving the directory structure.

c) ... cd to the directory created.

d) ... If you downloaded the source tarball type 'autoreconf -if'

e) ... Type './configure'

f) ... As root or sudo, type 'make install clean'

g) ... Shares must be set up as needed.

h) ... After only the initial installation run setup.sh from the pkglibexec directory.

	To find the script location on your system:-

	type 'find / -path */lixbackups/setup.sh 2>/dev/null'.

	Typically in an AutoTools build pkglibexec is /usr/local/libexec/PACKAGE so as root or sudo you would:-

	type '/usr/local/libexec/lixbackups/setup.sh'.

	Answer the prompts from the setup script.

	Subsequent to the initial installation, config files can only be modified with an editor, setup.sh will not work.

i) ... Edit the '.files' and '.exclude' files as required.

	These files are located in the $sysconfdir/lixbackups directory.

(Quote marks are for textual clarity only).

To uninstall the package:

1 ... cd to the directory created in the above install process.

2 ... As root or sudo, type 'make uninstall clean'
