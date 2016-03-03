## Flow overview

- build artefacts are uploaded from travis-ci with sftp, using the mkjail user
- the files are deposited in `$MKJAIL/shared/incoming/machinekit.machinekit_master_<TRAVIS_BRANCH>.< TRAVIS_JOB_NUMBER >.tgz`,
   `$MKJAIL/shared/info/info/machinekit.machinekit_master_<TRAVIS_BRANCH>.<TRAVIS_JOB_NUMBER >` and   `$MKJAIL/shared/info/info/machinekit.machinekit_master_<TRAVIS_BRANCH>.< TRAVIS_JOB_NUMBER >._(passed|failed)` respectively
- the `$MKJAIL/shared/info/` directory is watched with `inoticoming` for changes - on change, the reprepro processing script is executed
- reprepro deposits packages in the archive tree and updates and signs the repo metadata
- the webserver sits on the archive subtree and just serves files therein request by apt-get.

## Directory structure

`/home/mkjail` - the sftp jail home

`/home/mkjail/shared/info`, `/home/mkjail/shared/incoming` - spool directories for sftp uploads

`/home/debrepo` - the reprepo user

`/home/debrepo/conf` - reprepo options, crontab entry, service entry,distributions.in template

`/home/debrepo/config.sh` - shell variables containing directory layout

`/home/debrepo/data` - reprepo db directory

`/home/debrepo/keys/no_passwd_reprepro.key` - metadata signing key

`/home/debrepo/scripts/cleanup.sh` - cleanup script called by cron

`/home/debrepo/scripts/run.sh` - inoticoming watcher - sets up stuff then waits for sftp'd files

`/home/debrepo/scripts/process.sh` - fired off by inoticoming to process an upload

`/home/debrepo/scripts/manual_upload.sh` - for remote use - manually insert a .deb via sftp

`/home/debrepo/scripts/import.sh` - mass import from existing pools hierarchy, imports debs and dsc's

## Users and permissions

- sftp handling: user `mkjail`, login shell `/bin/false`,  groups `mkjail sftponly` (see below, sftponly forces chroot on login)
- reprepro processing: user `debrepo`, login shell `/bin/false`, groups `debrepo mkjail` (mkjail - such that it can remove files from `$MKJAIL/shared` when done)

## systemd service - jailwatch

This service keeps the `inoticoming` watcher running on the sftp spool directory:

`````
[Service]
Type=simple
User=debrepo
Group=mkjail
Restart=always
RestartSec=10
ExecStart=/home/debrepo/scripts/run.sh

[Install]
WantedBy=multi-user.target
`````

Install with:

`````
sudo cp /home/debrepo/conf/jailwatch.service /etc/systemd/system
systemctl daemon-reload
systemctl enable jailwatch
systemctl start jailwatch
systemctl status jailwatch
`````

## Cleanup jobs - cron

`cp /home/debrepo/conf/debrepo.crontab /etc/cron.d`

`service start cron`

## Logs
- sftp: `tail -f /var/log/auth.log`
- reprepro processing: `tail -f /var/log/auth.log`
- www access: `tail -f deb.machinekit.io.access.log`
- www errors: `tail -f deb.machinekit.io.errors.log`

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

## Manual remote package upload

For the occasional package upload, use like so:

`scripts/manual_upload.sh -i <directory with debs> -d <wheezy|jessie|raspbian> -w PASSWORD HOST`



## Apache setup

`````
# machinekit apt repo
<VirtualHost 86.59.12.252:80 >

   	ServerName deb.machinekit.io
   	ServerAdmin postmaster@machinekit.io

	DocumentRoot /home/debrepo/www

	<Directory /home/debrepo/www>
		Options All
		AllowOverride All
		Require all granted
	</Directory>

	LogLevel info
	CustomLog /var/log/apache2/deb.machinekit.io.access.log combined
	ErrorLog  /var/log/apache2/deb.machinekit.io.error.log

</VirtualHost>
`````