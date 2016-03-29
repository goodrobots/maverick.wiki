Connect via serial console to complete maverick run that effects networking:
http://dave.cheney.net/2013/09/22/two-point-five-ways-to-access-the-serial-console-on-your-beaglebone-black
http://elinux.org/Beagleboard:BeagleBone_Black_Serial

Note: The original BBB only had 2Gb eMMC.  Maverick production mode running on ubuntu-emmc-flasher will just fit on 2Gb but dev mode will not run on 2Gb.  There is no automated support currently for mounting an SD card to /srv or /srv/maverick (the default home for Maverick) so this should be done manually if required.  Maverick will expand the root filesystem by default whether booted from eMMC or SD.  There are facts available to determine if booted from eMMC or SD, so more automation can be done in the future.