Note on first boot it gets to desktop screen and then quickly resets/reboots.  Suspect this is running a firstboot script in the background that resizes SD card etc.  Let it reboot, then login over ssh or terminal as odroid:odroid and install Maverick as normal.

This release of ubuntu mate has a broken upstart install which is deliberately bypassed and uninstalled as part of the Maverick bootstrap stage.

odroid-utility is installed in /srv/maverick/software/odroid-utility for convenience but is never run as part of Maverick.

NB: When running maverick for the first time in bootstrap mode, it will fail halfway through the run with an upstart error.  This is a known bug, please just rerun again and it should work fine then.