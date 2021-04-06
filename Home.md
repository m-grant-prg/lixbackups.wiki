# Linux Backup System
Please navigate the wiki via the Page List to the right.
## Project Description
This AutoTools project contains a backup system.

The system can perform 1, 2 or 3 of 4 backup strategies; a full add hoc backup, a weekly differential or a weekly incremental and a daily selective.

NB Weekly differential and weekly incremental backups are an either / or situation.

### Full ad hoc
The full ad hoc backup can be used at any time for an independent backup.

Filenames are:- backupYYYYMMDDHHMM.tar.gz

### Weekly Differential
The weekly differential backup facilitates a full weekly backup and subsequent daily differential backups, (the differential backups being changes from the weekly backup - not any previous daily differential backup).

e.g.

	Weekly backup performed week 2 of the month on Thursday
	Daily differential backup performed on the following Saturday
	Daily differential backup performed on the following Monday

In this case the Monday backup holds changes since the Thursday weekly backup. The above example also shows that you do not have to run the weeklies weekly nor the dailies daily.

Filenames are:-

	Weekly	backupW.tar.gz		(where W is the week of the month (1 - 5)
	Daily	backupDDD.tar.gz	(eg DDD is Tue)

### Weekly Incremental
The weekly incremental backup facilitates a full weekly backup as in the differential version but with subsequent daily incremental backups, (the incremental backups being changes from the preceding backup be it weekly or daily incremental).

e.g.

	Weekly backup performed week 2 of the month on Thursday
	Daily incremental backup performed on the following Saturday
	Daily incremental backup performed on the following Monday

In this case the Monday backup holds changes since the Saturday daily incremental backup.
Unlike the daily differential case it is important that daily incremental backups are not overwritten without an intervening weekly backup. eg Looking at the above example, if no further backups are taken until the next Saturday and a daily incremental is run, this will overwrite the first Saturday and would destroy the chain from the Thursday weekly backup, there would be a gap in the archive.

Filenames are:-

	Weekly	backupW.tar.gz		(where W is the week of the month (1 - 5)
	Daily	backupDDD.tar.gz	(eg DDD is Tue)

### Daily Selective
The daily selective backups archive a user-specified ,(in a config file), set of files or directories which are overwritten on a weekly basis.

The system allows for the target device to be either a cifs or NFS share and this is defined using the setup.sh script. The system supplies scripts for mounting and unmounting these shares.

### Running the Backups
Although the commands can all be run manually, it would be more normal to run them via cron.

e.g. root's crontab might look like:-

	Daily at 17:10 run a selective backup
	10 17 * * 0,1,2,3,4,5,6 netbckup -s

	Every Friday, at 00:15, run a full weekly backup
	15 00 * * 5 netbckup -w

	Nightly except for Friday, at 00:15, run a daily differential backup
	15 00 * * 0,1,2,3,4,6 netbckup -d

In this example the selective backup could be the home directories for all users.

### Shares
CIFS and NFS shares are supported. Typically CIFS would be used for Network Attached Storage (NAS) and NFS would be used to a server.

Three scripts are supplied to manage the shares:-

	attbckshare - mount the backups share
	chkbckshare - check if the backup share is mounted
	detbckshare - unmount the backup share

### Restores
So many restore possibilities exist that no restore script is supplied, the user must follow the general process of:-

	attbckshare
	Restore files using tar
	detbckshare

### Config Files
backups.conf - The main configuration file populated by setup.sh

bcksystem.exclude - A file supplied in this project package containing files and directories to be excluded by all backups. It typically contains directories such as /proc and /sys. This file must *NOT* be edited, it will be overwritten by subsequent package updates. Use the other .exclude files supplied.

bckweekly.exclude - Files and directories, (in addition to those specified in bcksystem.exclude), to be excluded from full weekly backups.

bckdaily.exclude - As for bckweekly.exclude but for daily differential / incremental backups.

bckseldaily.files - File and directories to be included in the daily selective backups.

bckseldaily.exclude - As for bckweekly.exclude but for the daily selective backups.

### Logs
A log called lixbackups.log in /var/log contains a log of backup runs.

A file is placed in the logrotate.d directory to manage rotation of these log files.

Blog
----
Occasionally useful blogs about my projects and development and packaging environments can be found at:
[https://techmiscellany.tech.blog/](https://techmiscellany.tech.blog/)
