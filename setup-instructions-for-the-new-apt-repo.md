## Flow overview

- build artefacts are uploaded from travis-ci with sftp, using the mkjail user
- the files are deposited in `$MKJAIL/shared/incoming/machinekit.machinekit_master_<TRAVIS_BRANCH>.< TRAVIS_JOB_NUMBER >.tgz`,
   `$MKJAIL/shared/info/info/machinekit.machinekit_master_<TRAVIS_BRANCH>.<TRAVIS_JOB_NUMBER >` and   `$MKJAIL/shared/info/info/machinekit.machinekit_master_<TRAVIS_BRANCH>.< TRAVIS_JOB_NUMBER >._(passed|failed)` respectively
- the `$MKJAIL/shared/info/` directory is watched with `inoticoming` for changes - on change, the reprepro processing script is executed
- reprepro deposits packages in the archive tree and updates and signs the repo metadata
- the webserver sits on the archive subtree and just serves files therein request by apt-get.

## Users and permissions

- sftp handling: user `mkjail`, login shell `/bin/false`,  groups `mkjail sftponly` (see below, sftponly forces chroot on login)
- reprepro processing: user `debrepo`, login shell `/bin/false`, groups `debrepo mkjail` (mkjail - such that it can remove files from `$MKJAIL/shared` when done)

## Cleanup jobs - cron

xxx

## Logs

TBD

## SFTP setup

Overall plan:

- have an internal-sftp SSH subsystem in /etc/ssh/sshd_config
- have sshd listen on a particular port and IP address
- define a `sftpusers` group
- match logins of users against LocalPort and LocalAddress, then match against Group sftponly
- any user in this group will be chroot'ed to his home directory on sftp login
- the users homedir must be root:root /home/username
- there's an incoming directory thereunder, owned and writeable by the user, where files can be deposited
- no X11, TCP forwarding, no tunneling in this group

(idea + hints taken from https://wiki.archlinux.org/index.php/SFTP_chroot)

so post setup, to make a user fall into his chroot, just add this user to the sftponly group.

`/etc/ssh/sshd_config`:

`````
# assume special port is 9422
Port 22
Port 9422  # if listening on all interfaces
# Use these options to restrict which interfaces/protocols sshd will bind to
#ListenAddress ::
#ListenAddress 0.0.0.0
# if listening just on a specific IP and the special port, comment out above 'Port 4222' and use:
ListenAddress 172.16.0.20:9422

#Subsystem sftp /usr/lib/openssh/sftp-server

Subsystem sftp internal-sftp
Match LocalAddress 172.16.0.20  # match inbound interface
Match LocalPort 9422            # match inbound port
Match Group sftponly            # match user's group membership
        PermitRootLogin no  # paranoia
        PasswordAuthentication yes
        ForceCommand internal-sftp
        ChrootDirectory %h      # force chroot to /home/<user>
        X11Forwarding no
        AllowTcpForwarding no
        PermitTunnel no

# NB: remove any UsePAM yes clauses from below!
`````
so incantations are:

- add above to /etc/ssh/sshd_config
- test the config with `sshd -t` - no output: good to go
- `sudo systemctl restart sshd.service`
- check /var/log/daemon.log and /var/log/auth.log that normal ssh login and sftp from non-jail users still works
- assure firewall has special port accessible (eg in /etc/shorewall/rules)

````
addgroup sftponly
adduser mkjail
addgroup mkjail sftponly
chown root.root /home/mkjail
mkdir -p /home/mkjail/shared/incoming /home/mkjail/shared/info
chown -R mkjail.mkjail /home/mkjail/shared
````

now connect:

`````
sftp -P <special port> mkjail@<special IP>
cd shared/incoming
put somefile
`````

## Apache setup

`````
<VirtualHost FIXME:80 >

   	ServerName deb.machinekit.io
   	ServerAdmin postmaster@machinekit.io

	DocumentRoot /home/mk_repo/archive

	<Directory /home/mk_repo/archive>
		Options All
		AllowOverride All
		Require all granted
	</Directory>


	# Possible values include: debug, info, notice, warn, error, crit,
	# alert, emerg.
	LogLevel info
	CustomLog /var/log/apache2/mk-static.access.log combined
	ErrorLog  /var/log/apache2/mk-static.error.log


</VirtualHost>
`````