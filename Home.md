Welcome to the service wiki!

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

