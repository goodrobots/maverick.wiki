Raspberry pi 2 bootstrap run:
```
pi@raspberrypi:~/maverick $ time sudo ./bin/maverick --env=bootstrap --configure

Maverick - UAV Companion Computer Automation

Puppet not installed, attempting to install..
Maverick Environment:    bootstrap 
Proceeding to update system configuration - please be patient, this can take a while..
Warning: Scope(Oncevcsrepo[git-maverick]): oncevcsrepo: /srv/maverick/software/maverick git repo doesn't exist locally, cloning may take a while..
Notice: Compiled catalog for raspberrypi.home in environment bootstrap in 15.02 seconds
Notice: /Stage[bootstrap]/Base::Locale/Exec[tz-systemd]/returns: executed successfully
Notice: /Stage[bootstrap]/Base::Locale/Package[locales-all]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[firmware-linux]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[telnet]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[iotop]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[cmake]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Python::Install/Package[python-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Python::Install/Package[pip]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Python::Install/Package[virtualenv]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[python-lockfile]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[python-daemon]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[python3-numpy]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[virtualenvwrapper]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[python-numpy]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Users/User[root]/password: changed password
Notice: /Stage[bootstrap]/Base::Users/File[/etc/sudoers.d/mav]/ensure: created
Notice: /Stage[bootstrap]/Locales/File[/etc/locale.gen]/content: content changed '{md5}46cacd6072d1c13bd63f9fc2f3ef7810' to '{md5}a395b75e36d0eea417ffcd53af555d93'
Notice: /Stage[bootstrap]/Base::Maverick/File[/etc/profile.d/maverick-call.sh]/ensure: created
Notice: /Stage[bootstrap]/Locales/Exec[locale-gen]: Triggered 'refresh' from 1 events
Notice: /Stage[bootstrap]/Base::Users/Group[mav]/ensure: created
Notice: /Stage[bootstrap]/Base::Users/User[mav]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv]/owner: owner changed 'root' to 'mav'
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv]/group: group changed 'root' to 'mav'
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/data]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/Git::Config[push.default]/Git_config[push.default]/value: value changed '' to 'simple'
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/software]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/Oncevcsrepo[git-maverick]/File[/srv/maverick/software/maverick]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/.virtualenvs]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/data/config]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/data/logs]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/.environment]/ensure: defined content as '{md5}ca4c50b905dc21ea17a10549a6f5944f'
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/code]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/var]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/var/run]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/var/log]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/var/build]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/var/log/build]/ensure: created
Notice: /Stage[bootstrap]/Base::Users/File[/srv/maverick/.bashrc]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/Git::Config[credential.helper]/Git_config[credential.helper]/value: value changed '' to 'cache --timeout=86400'
Notice: /Stage[bootstrap]/Base::Maverick/Oncevcsrepo[git-maverick]/Vcsrepo[/srv/maverick/software/maverick]/ensure: Creating repository from present
Notice: /Stage[bootstrap]/Base::Maverick/Oncevcsrepo[git-maverick]/Vcsrepo[/srv/maverick/software/maverick]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/software/maverick/bin/maverick-info]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/software/maverick/bin/maverick-netinfo]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/Exec[gitfreeze-localconf]/returns: executed successfully
Notice: /Stage[bootstrap]/Locales/File[/etc/default/locale]/content: content changed '{md5}56912a371a6d235bd205041c23c7fd88' to '{md5}eef7223bdbeaadce16c1c51b8d7cf7ac'
Notice: /Stage[bootstrap]/Locales/Exec[update-locale]: Triggered 'refresh' from 1 events
Notice: /Stage[bootstrap]/Maverick_puppet::Client/File[/etc/puppet/puppet.conf]/content: content changed '{md5}347634de75f37f3308a54b016e0964a7' to '{md5}60fd12d43f68fe2de10d8e0a4e38ad8d'
Notice: /Stage[bootstrap]/Base::Maverick/Concat[/etc/profile.d/maverick-path.sh]/File[/etc/profile.d/maverick-path.sh]/ensure: defined content as '{md5}a8aa8682f036418c92ed2af9314d11b7'
Notice: /Stage[bootstrap]/Base::Maverick/Exec[sudoers-securepath]/returns: executed successfully
Notice: /Stage[bootstrap]/Maverick_puppet::Client/Service[puppet]/ensure: ensure changed 'running' to 'stopped'
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Package[rpi-update]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Confval[rpi-enableuart]/Exec[confval-add-/boot/config.txt-enable_uart]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/File[/etc/modprobe.d/raspicam.conf]/ensure: defined content as '{md5}d91334729b05f04f528fee98c3826bc8'
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Package[python3-rpi.gpio]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-v4l2-kernelmodule]/returns: executed successfully
Notice: /Stage[main]/Maverick_security::Ssh/File[/etc/issue.net]/content: content changed '{md5}6df8f2e818bfeb64325ba8af86b29bb6' to '{md5}97b27d7b9e9340b400e26c139ef65b7f'
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Python::Pip[pip-wiringpi]/Exec[pip_install_pip-wiringpi]/returns: executed successfully
Notice: /Stage[main]/Clamav::User/Group[clamav]/ensure: created
Notice: /Stage[main]/Clamav::User/User[clamav]/ensure: created
Notice: /Stage[main]/Clamav::Install/Package[clamav]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-expandroot]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-xgl]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-serial]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-setgpumem]/returns: executed successfully
Notice: /Stage[main]/Maverick_security::Ssh/File[/etc/issue]/content: content changed '{md5}2cf1bb0be14146c214461ea6531f09a2' to '{md5}97b27d7b9e9340b400e26c139ef65b7f'
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Package[raspi-gpio]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_desktop/Exec[stop-desktop-target]/returns: executed successfully
Notice: /Stage[main]/Maverick_desktop/Exec[disable-desktop-target]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-i2c]/returns: executed successfully
Notice: /Stage[main]/Clamav::Clamd/Package[clamd]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Clamav::Clamd/File[clamd.conf]/content: content changed '{md5}b8afb70e0ce05bf4c0916eb7222225f0' to '{md5}25154881f36d3646cddaebee2e7aa274'
Notice: /Stage[main]/Clamav::Clamd/Service[clamd]/enable: enable changed 'true' to 'false'
Notice: /Stage[main]/Clamav::Clamd/Service[clamd]: Triggered 'refresh' from 2 events
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Confval[rpi-enableuart]/Exec[confval-update-/boot/config.txt-enable_uart]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-spi]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-camera]/returns: executed successfully
Notice: /Stage[main]/Ssh::Client::Config/File[/etc/ssh/ssh_config]/content: content changed '{md5}7c3fc0754c5a373bac7b09d9d4f6e403' to '{md5}6b6e968bce40150262b7ab85822e7c07'
Notice: /Stage[main]/Ssh::Client::Config/File[/etc/ssh/ssh_known_hosts]/ensure: created
Notice: /Stage[main]/Firewall::Linux::Debian/Package[iptables-persistent]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Raspberry::Init/Exec[raspberry-overclock]/returns: executed successfully
Notice: /Stage[main]/Base::Console/File[/etc/systemd/system/maverick-motd.service]/ensure: defined content as '{md5}2f63bf4720c48120e43b8f9b630706dd'
Notice: /Stage[main]/Base::Console/Package[screen]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Base::Console/File[/etc/profile.d/colorprompt.sh]/ensure: defined content as '{md5}1d8c3d68353c40a5a1c734aa9562fbe3'
Notice: /Stage[main]/Base::Console/Service[maverick-motd]/enable: enable changed 'false' to 'true'
Notice: /Stage[main]/Base::Functions/Exec[maverick-systemctl-daemon-reload]: Triggered 'refresh' from 1 events
Notice: /Stage[main]/Ssh::Server::Config/Concat[/etc/ssh/sshd_config]/File[/etc/ssh/sshd_config]/content: content changed '{md5}cac079e87c0ae0d77eafc9b285e36348' to '{md5}9195d85363057b282d35c71a9e2673cc'
Notice: /Stage[main]/Ssh::Server::Config/Concat[/etc/ssh/sshd_config]/File[/etc/ssh/sshd_config]/mode: mode changed '0644' to '0600'
Notice: /Stage[main]/Ssh::Server::Service/Service[ssh]: Triggered 'refresh' from 2 events
Notice: /Stage[main]/Clamav::Freshclam/File[freshclam.conf]/content: content changed '{md5}26ef0ea91d99a35819d0e654bb481ccf' to '{md5}fca3a121f532f932ee1c3548597268a7'
Notice: /Stage[main]/Clamav::Freshclam/File[freshclam.conf]/owner: owner changed 'clamav' to 'root'
Notice: /Stage[main]/Clamav::Freshclam/File[freshclam.conf]/group: group changed 'adm' to 'root'
Notice: /Stage[main]/Clamav::Freshclam/File[freshclam.conf]/mode: mode changed '0444' to '0644'
Notice: /Stage[main]/Clamav::Freshclam/Service[freshclam]/ensure: ensure changed 'running' to 'stopped'
Notice: /Stage[main]/Clamav::Freshclam/Service[freshclam]: Triggered 'refresh' from 4 events
Error: Execution of '/sbin/iptables -I INPUT 1 -t filter -p icmp -m comment --comment 000 accept all icmp -j ACCEPT' returned 3: modprobe: ERROR: ../libkmod/libkmod.c:557 kmod_search_moddep() could not open moddep file '/lib/modules/4.4.21-v7+/modules.dep.bin'
iptables v1.4.21: can't initialize iptables table `filter': Table does not exist (do you need to insmod?)
Perhaps iptables or your kernel needs to be upgraded.
Error: /Stage[main]/Maverick_security::Firewall_pre/Firewall[000 accept all icmp]/ensure: change from absent to present failed: Execution of '/sbin/iptables -I INPUT 1 -t filter -p icmp -m comment --comment 000 accept all icmp -j ACCEPT' returned 3: modprobe: ERROR: ../libkmod/libkmod.c:557 kmod_search_moddep() could not open moddep file '/lib/modules/4.4.21-v7+/modules.dep.bin'
iptables v1.4.21: can't initialize iptables table `filter': Table does not exist (do you need to insmod?)
Perhaps iptables or your kernel needs to be upgraded.
Notice: /Firewall[001 accept all to lo interface]: Dependency Firewall[000 accept all icmp] has failures: true
Warning: /Firewall[001 accept all to lo interface]: Skipping because of failed dependencies
Notice: /Firewall[002 accept related established rules]: Dependency Firewall[000 accept all icmp] has failures: true
Warning: /Firewall[002 accept related established rules]: Skipping because of failed dependencies
Notice: /Firewall[10 allow ssh access]: Dependency Firewall[000 accept all icmp] has failures: true
Warning: /Firewall[10 allow ssh access]: Skipping because of failed dependencies
Notice: /Firewall[999 drop all]: Dependency Firewall[000 accept all icmp] has failures: true
Warning: /Firewall[999 drop all]: Skipping because of failed dependencies
Notice: Finished catalog run in 794.91 seconds

-------------------------
WARNING: If this is the first bootstrap run, please reboot NOW to activate system changes.
If system is not rebooted after first bootstrap run, further runs may not work as expected.
After reboot, login as 'mav' user - default password is 'wingman'
-------------------------

Maverick finished, happy flying :)


real	16m20.129s
user	5m19.680s
sys	1m43.570s
```