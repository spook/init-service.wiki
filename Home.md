# Welcome to the service wiki!

Just started!  Still thinking this out...

As a software package developer, I want a single service/daemon management command, so from all popular Linux platforms (including older ones) I can:
* install a service so it could start at boot if enabled
* remove the service definition so it is no longer known as a service (but the kit is still installed)
* enable the service to start at boot, and if defined, restart if the daemon crashes
* disable the service so it does not start at boot
* start the service if not running
* stop the service, if running
* restart the service (equivalent to stop then start)
* status reporting on the service 
* and perhaps misc features like : show the init system in use

The utility must handle system V, upstart, and systemd; and simple enough to extend for whatever replaces systemd in the future  ;-)

The intention is to use this utility within packages (RPM's and .deb's), within setup scripts, and for general system management tasks.

# How Implemented for each init system

## start
If -r /etc/systemd/service/${SERVICE}.service,
then exec systemctl start ${SERVICE}

If -r /etc/init/${SERVICE}.conf, then we have an upstart for it, 
so exec the start command on the service and any options

If -r /etc/init.d/${SERVICE}, then SystemV, 
so exec that with "start" and options

## stop
Similar to start

## restart
Similar to start

## reload
Similar to start

## enable
TBS

## disable
TBS

## install
Basic idea: 

        service xyz install \
            -V path/to/sysVinit/script \
            -U path/to/upstart/stanzas \
            -W path/to/systemd/unitfile
It then puts one of the given files into the right places, 
selecting the appropriate one for the init system in use.
If these init files are not provided, or the needed file
is not given for the init system in use,
it will synthesize an init scritp/stanza/unit and put it
into place.  As a minimum, the executable command
is needed:

        service xyz install -c /usr/bin/xyz -D -v

**To be worked out:**
Does -c take everything to the EOL as
options for the command, or must we quote it like this:

        service xyz install -c '/usr/bin/xyz -D -v'
or do we go with args options:

        service xyz install -c /usr/bin/xyz --arg -D --arg -v
I'm leaning towards the first method; which is as-if one entered:

        service xyz install -c /usr/bin/xyz -- -D -v
(note the --'s), or even without the -c: any left-over args are the command and its options:

        service xyz install /usr/bin/xyz -D -v
        service xyz install -d "My XYZ service" --restart /usr/bin/xyz -D -v
This is kinda how the `mkjob` command works.  I'll try it this way and see how it works out.

## remove

First `stop`, then `disable`.
This is easier than `start`, 'cuz I can simply look in the three places for the
init script/stanza/unit file and nuke them.
