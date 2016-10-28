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

Raspberry pi 2 flight run - broken ros:
```
[bootstrap] [mav@raspberrypi ~]$ time maverick --env=flight --configure

Maverick - UAV Companion Computer Automation

Environment marker set but is being ignored as --env is set
Maverick Environment:    flight 
Proceeding to update system configuration - please be patient, this can take a while..
Warning: Scope(Class[Maverick_ros]): ROS: unsupported platform for kinetic distribution, installing from source
Warning: Scope(Oncevcsrepo[git-dronekit-la]): oncevcsrepo: /srv/maverick/software/dronekit-la git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-fc-dronekit-python]): oncevcsrepo: /srv/maverick/code/fc/dronekit-python git repo doesn't exist locally, cloning may take a while..
Notice: Compiled catalog for raspberrypi.home in environment flight in 17.17 seconds
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/.environment]/content: content changed '{md5}ca4c50b905dc21ea17a10549a6f5944f' to '{md5}e325b16aa10bc2b065742595902073cb'
Notice: /Stage[bootstrap]/Maverick_puppet::Client/File[/etc/puppet/puppet.conf]/content: content changed '{md5}60fd12d43f68fe2de10d8e0a4e38ad8d' to '{md5}5704c1e62840301927652a5fbd70d127'
Notice: /Stage[main]/Maverick_vision/Package[v4l-conf]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-tools]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/File[/srv/maverick/data/config/maverick-visiond.conf]/ensure: defined content as '{md5}936fefc3e11a7208982302bacef73fb5'
Notice: /Stage[main]/Maverick_vision/Package[gir1.2-gstreamer-1.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-bad]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[libgstreamer1.0-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[python-gst-1.0]/ensure: ensure changed 'purged' to 'present'
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install python-wstool' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
E: Unable to locate package python-wstool
Error: /Stage[main]/Maverick_ros/Package[python-wstool]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install python-wstool' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
E: Unable to locate package python-wstool
Notice: /Stage[main]/Maverick_ros/File[/srv/maverick/software/ros]/ensure: created
Notice: /Stage[main]/Maverick_ros/File[/etc/systemd/system/maverick-mavros-fc.service]/ensure: defined content as '{md5}d3fd47926cff21094b894d4ecfbb422c'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-good]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/srv/maverick/var/build/ros_catkin_ws]/ensure: created
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/data/config/mavproxy-fc.conf]/ensure: defined content as '{md5}fe428103cdd178bc1fbfa90e6f00d13a'
Notice: /Stage[main]/Maverick_vision/Package[libgstreamer-plugins-base1.0-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/opt/ros]/ensure: created
Notice: /Stage[main]/Maverick_ros/Package[libpoco-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/File[/srv/maverick/software/maverick/bin/maverick-visiond]/ensure: created
Notice: /Stage[main]/Maverick_ros/File[/opt/ros/kinetic]/ensure: created
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/data/config/mavproxy-fc.screen.conf]/ensure: defined content as '{md5}5823f86f08c52fb304cee9b1e4b6308c'
Notice: /Stage[main]/Maverick_ros/Package[libyaml-cpp-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[gir1.2-clutter-gst-2.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/etc/systemd/system/maverick-mavros-sitl.service]/ensure: defined content as '{md5}6628cfa772708f73c166d936c5ac6a54'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/code/fc]/ensure: created
Notice: /Stage[main]/Maverick_vision/File[/etc/systemd/system/maverick-visiond.service]/ensure: defined content as '{md5}aecd702744132e1da2d12973ea7afa48'
Notice: /Stage[main]/Maverick_vision/Service[maverick-visiond]/enable: enable changed 'false' to 'true'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-omx]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[x264]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-dronekit-la]/File[/srv/maverick/software/dronekit-la]/ensure: created
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-dronekit-la]/Vcsrepo[/srv/maverick/software/dronekit-la]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-dronekit-la]/Vcsrepo[/srv/maverick/software/dronekit-la]/ensure: created
Notice: /Stage[main]/Maverick_fc/Exec[compile-dronekit-la]/returns: executed successfully
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/var/log/mavproxy-fc]/ensure: created
Notice: /Stage[main]/Maverick_vision/Package[uvcdynctrl]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Exec[ros-repo]/returns: executed successfully
Notice: /Stage[main]/Maverick_ros/Exec[ros-repo-key]/returns: executed successfully
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/software/maverick/bin/mavproxy-fc.sh]/ensure: created
Notice: /Stage[main]/Maverick_fc/File[/etc/systemd/system/maverick-mavproxy-fc.service]/ensure: defined content as '{md5}a2f9fb69f06f7075b032dd9e6415d67a'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-ugly]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Base::Console/File[/etc/profile.d/colorprompt.sh]/content: content changed '{md5}1d8c3d68353c40a5a1c734aa9562fbe3' to '{md5}af7d5cd81e6b6c78497f8859ede43b80'
Notice: /Stage[main]/Maverick_ros/Exec[ros-aptupdate]/returns: executed successfully
Notice: /Stage[main]/Maverick_ros/Package[python-rosinstall-generator]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[python-rosinstall]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/Python::Virtualenv[/srv/maverick/code/fc]/File[/srv/maverick/.virtualenvs/fc]/ensure: created
Notice: /Stage[main]/Maverick_fc/Python::Virtualenv[/srv/maverick/code/fc]/Exec[python_virtualenv_/srv/maverick/.virtualenvs/fc]/returns: executed successfully
Notice: /Stage[main]/Maverick_vision/Python::Pip[pip-v4l2]/Exec[pip_install_pip-v4l2]/returns: executed successfully
Notice: /Stage[main]/Maverick_fc/Python::Pip[pip-mavproxy-fc]/Exec[pip_install_pip-mavproxy-fc]/returns: executed successfully
Notice: /Stage[main]/Maverick_fc/Python::Pip[pip-dronekit-fc]/Exec[pip_install_pip-dronekit-fc]/returns: executed successfully
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/.virtualenvs/fc/lib/python2.7/no-global-site-packages.txt]/ensure: removed
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-fc-dronekit-python]/File[/srv/maverick/code/fc/dronekit-python]/ensure: created
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-fc-dronekit-python]/Vcsrepo[/srv/maverick/code/fc/dronekit-python]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-fc-dronekit-python]/Vcsrepo[/srv/maverick/code/fc/dronekit-python]/ensure: created
Notice: /Stage[main]/Base::Functions/Exec[maverick-systemctl-daemon-reload]: Triggered 'refresh' from 4 events
Notice: /Stage[main]/Maverick_fc/Service[maverick-mavproxy-fc]/enable: enable changed 'false' to 'true'
Notice: /Stage[main]/Maverick_fc/Service[maverick-mavproxy-fc]: Triggered 'refresh' from 3 events
Notice: /Stage[main]/Maverick_ros/Package[python-rosdep]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Exec[rosdep-init]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[rosdep-init]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Exec[rosdep-update]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[rosdep-update]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Exec[catkin_rosinstall]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[catkin_rosinstall]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Exec[rosdep-install]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[rosdep-install]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Exec[catkin_make]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[catkin_make]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/File[/etc/profile.d/ros-env.sh]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/File[/etc/profile.d/ros-env.sh]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Service[maverick-mavros-sitl]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Service[maverick-mavros-sitl]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Service[maverick-mavros-fc]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Service[maverick-mavros-fc]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Exec[ws_add_mavros]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[ws_add_mavros]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Exec[catkin_make_mavros]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[catkin_make_mavros]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Exec[ws_add_opencv]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[ws_add_opencv]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_ros/Exec[catkin_make_vision_opencv]: Dependency Package[python-wstool] has failures: true
Warning: /Stage[main]/Maverick_ros/Exec[catkin_make_vision_opencv]: Skipping because of failed dependencies
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-alsa]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/Maverick_security::Firewall::Firerule[mavproxy-fc-udp]/Firewall[100 allow mavproxy-fc-udp access from ]/ensure: created
Notice: /Stage[main]/Maverick_vision/Maverick_security::Firewall::Firerule[vision-rtsp-tcp]/Firewall[100 allow vision-rtsp-tcp access from ]/ensure: created
Notice: /Stage[main]/Maverick_vision/Maverick_security::Firewall::Firerule[vision-rtsp-udp]/Firewall[100 allow vision-rtsp-udp access from ]/ensure: created
Notice: /Stage[main]/Maverick_fc/Maverick_security::Firewall::Firerule[mavproxy-fc-tcp]/Firewall[100 allow mavproxy-fc-tcp access from ]/ensure: created
Notice: Finished catalog run in 3061.23 seconds

Maverick finished, happy flying :)


real	51m43.650s
user	23m57.890s
sys	3m36.210s
```

Raspberry pi 2 dev run:
```
[flight] [mav@raspberrypi ~]$ time maverick --configure --env=dev

Maverick - UAV Companion Computer Automation

Environment marker set but is being ignored as --env is set
Maverick Environment:    dev 
Proceeding to update system configuration - please be patient, this can take a while..
Warning: Scope(Class[Maverick_cloud9]): Cloud9 will be compiled and can take a long time, please be patient..
Warning: Scope(Oncevcsrepo[git-ardupilot]): oncevcsrepo: /srv/maverick/code/ardupilot git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Maverick_dev::Ardupilot::Fwbuildwaf[sitl_copter]): Ardupilot Firmware: copter will be compiled and can take a while, please be patient
Warning: Scope(Oncevcsrepo[git-sitl-dronekit-python]): oncevcsrepo: /srv/maverick/code/sitl/dronekit-python git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-red-balloon-finder]): oncevcsrepo: /srv/maverick/code/dronekit-apps/red-balloon-finder git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-cloud9]): oncevcsrepo: /srv/maverick/software/cloud9 git repo doesn't exist locally, cloning may take a while..
Notice: Compiled catalog for raspberrypi.home in environment dev in 18.61 seconds
Notice: /Stage[main]/Maverick_dev::Sitl/File[/var/APM]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/code/sitl]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Virtualenv[/srv/maverick/code/sitl]/File[/srv/maverick/.virtualenvs/sitl]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Virtualenv[/srv/maverick/code/sitl]/Exec[python_virtualenv_/srv/maverick/.virtualenvs/sitl]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/var/log/dev-sitl]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/data/config/dev-sitl.conf]/ensure: defined content as '{md5}1b95febfdeb677ec6f83faa8553f373b'
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/data/config/dev-sitl.screen.conf]/ensure: defined content as '{md5}942e4da48f65adee917f66832a563678'
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/.virtualenvs/sitl/lib/python2.7/no-global-site-packages.txt]/ensure: removed
Notice: /Stage[main]/Maverick_dev::Sitl/Oncevcsrepo[git-sitl-dronekit-python]/File[/srv/maverick/code/sitl/dronekit-python]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Oncevcsrepo[git-sitl-dronekit-python]/Vcsrepo[/srv/maverick/code/sitl/dronekit-python]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_dev::Sitl/Oncevcsrepo[git-sitl-dronekit-python]/Vcsrepo[/srv/maverick/code/sitl/dronekit-python]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/software/maverick/bin/dev-sitl.sh]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/File[/etc/systemd/system/maverick-dev-sitl.service]/ensure: defined content as '{md5}1d6ccbf52672de45c7f9ce5543f2d478'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[arduino-core]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[genromfs]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Oncevcsrepo[git-ardupilot]/File[/srv/maverick/code/ardupilot]/ensure: created
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[gawk]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[gcc-arm-none-eabi]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[gdb-arm-none-eabi]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-red-balloon-finder]/File[/srv/maverick/code/dronekit-apps/red-balloon-finder]/ensure: created
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-red-balloon-finder]/Vcsrepo[/srv/maverick/code/dronekit-apps/red-balloon-finder]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-red-balloon-finder]/Vcsrepo[/srv/maverick/code/dronekit-apps/red-balloon-finder]/ensure: created
Notice: /Stage[main]/Base::Console/File[/etc/profile.d/colorprompt.sh]/content: content changed '{md5}af7d5cd81e6b6c78497f8859ede43b80' to '{md5}002bfc2620529412bf165742cbf25cfb'
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Pip[pip-dronekit-sitl]/Exec[pip_install_pip-dronekit-sitl]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Pip[pip-mavproxy-sitl]/Exec[pip_install_pip-mavproxy-sitl]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Ardupilot/Python::Pip[pip-future]/Exec[pip_install_pip-future]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Pip[pip-dronekit-sitl-sitl]/Exec[pip_install_pip-dronekit-sitl-sitl]/returns: executed successfully
Notice: /Stage[main]/Maverick_cloud9/Package[tmux]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_cloud9/Package[libncurses5-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_cloud9/Oncevcsrepo[git-cloud9]/File[/srv/maverick/software/cloud9]/ensure: created
Notice: /Stage[main]/Maverick_cloud9/Oncevcsrepo[git-cloud9]/Vcsrepo[/srv/maverick/software/cloud9]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_cloud9/Oncevcsrepo[git-cloud9]/Vcsrepo[/srv/maverick/software/cloud9]/ensure: created
Notice: /Stage[main]/Maverick_cloud9/Exec[install-cloud9]/returns: executed successfully
Notice: /Stage[main]/Maverick_cloud9/Exec[install-cloud9]: Triggered 'refresh' from 1 events
Notice: /Stage[main]/Maverick_cloud9/File[/srv/maverick/.c9/user.settings]/ensure: created
Notice: /Stage[main]/Maverick_cloud9/File[/srv/maverick/.c9/state.settings]/ensure: created
Notice: /Stage[main]/Maverick_cloud9/File[/etc/systemd/system/maverick-cloud9.service]/ensure: defined content as '{md5}6912371f00d3e7e58686872ed396256b'
Notice: /Stage[main]/Maverick_cloud9/Service[maverick-cloud9]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Base::Functions/Exec[maverick-systemctl-daemon-reload]: Triggered 'refresh' from 2 events
Notice: /Stage[main]/Maverick_dev::Sitl/Service[maverick-dev-sitl]/enable: enable changed 'false' to 'true'
Notice: /Stage[main]/Maverick_dev::Sitl/Service[maverick-dev-sitl]: Triggered 'refresh' from 4 events
Notice: /Stage[main]/Maverick_ros/Service[maverick-mavros-sitl]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_ros/Service[maverick-mavros-fc]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Oncevcsrepo[git-ardupilot]/Vcsrepo[/srv/maverick/code/ardupilot]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_dev::Ardupilot/Oncevcsrepo[git-ardupilot]/Vcsrepo[/srv/maverick/code/ardupilot]/ensure: created
Notice: /Stage[main]/Maverick_dev::Ardupilot/Maverick_dev::Ardupilot::Fwbuildwaf[sitl_copter]/Exec[ardupilotfw_sitl_copter]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/Maverick_security::Firewall::Firerule[mavproxy-sitl]/Firewall[100 allow mavproxy-sitl access from ]/ensure: created
Notice: /Stage[main]/Maverick_cloud9/Maverick_security::Firewall::Firerule[cloud9]/Firewall[100 allow cloud9 access from ]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Maverick_security::Firewall::Firerule[dev-sitl]/Firewall[100 allow dev-sitl access from ]/ensure: created
Notice: Finished catalog run in 6409.00 seconds

Maverick finished, happy flying :)


real	107m41.210s
user	39m14.440s
sys	4m24.760s
```