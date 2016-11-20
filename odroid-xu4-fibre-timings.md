```
root@odroid:~/maverick# time sudo ./bin/maverick --env=bootstrap --configure

Maverick - UAV Companion Computer Automation

Puppet not installed, attempting to install..
Python not installed, attempting to install..
Maverick Environment:    bootstrap 
Proceeding to update system configuration - please be patient, this can take a while..

Warning: Scope(Oncevcsrepo[git-maverick]): oncevcsrepo: /srv/maverick/software/maverick git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-odroid-utility]): oncevcsrepo: /srv/maverick/software/odroid-utility git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-odroid-cpu-control]): oncevcsrepo: /srv/maverick/software/odroid-cpu-control git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-odroid-wiringpi]): oncevcsrepo: /srv/maverick/software/odroid-wiringpi git repo doesn't exist locally, cloning may take a while..
Notice: Compiled catalog for odroid.home in environment bootstrap in 6.29 seconds
Notice: /Stage[bootstrap]/Base::Locale/Exec[tz-systemd]/returns: executed successfully
Notice: /Stage[bootstrap]/Base::Locale/Package[language-pack-en]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[bsdmainutils]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[pkg-config]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[usbutils]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[modemmanager]/ensure: ensure changed '1.4.12-1ubuntu1' to 'purged'
Notice: /Stage[bootstrap]/Base::Packages/Package[tcpdump]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[linux-firmware]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[curl]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[telnet]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[iotop]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[v4l-utils]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[lsof]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[cmake]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Python::Install/Package[python-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Python::Install/Package[pip]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Exec[install-netifaces]/returns: executed successfully
Notice: /Stage[bootstrap]/Base::Packages/Exec[install-pyric]/returns: executed successfully
Notice: /Stage[bootstrap]/Python::Install/Package[virtualenv]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[python-lockfile]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[python-daemon]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[python3-numpy]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[virtualenvwrapper]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Packages/Package[python-numpy]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[bootstrap]/Base::Users/User[root]/password: changed password
Notice: /Stage[bootstrap]/Base::Users/File[/etc/sudoers.d/mav]/ensure: created
Notice: /Stage[bootstrap]/Base::Maverick/File[/etc/profile.d/maverick-call.sh]/ensure: created
Notice: /Stage[bootstrap]/Locales/File[/var/lib/locales/supported.d/local]/ensure: defined content as '{md5}a395b75e36d0eea417ffcd53af555d93'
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
Notice: /Stage[bootstrap]/Locales/File[/etc/default/locale]/content: content changed '{md5}008b65d6de84fdccfabaf366a3f432d9' to '{md5}eef7223bdbeaadce16c1c51b8d7cf7ac'
Notice: /Stage[bootstrap]/Locales/Exec[update-locale]: Triggered 'refresh' from 1 events
Notice: /Stage[bootstrap]/Maverick_puppet::Client/File[/etc/puppet/puppet.conf]/content: content changed '{md5}a75fcfe47884f20dd4d81a4c0bc12d74' to '{md5}60fd12d43f68fe2de10d8e0a4e38ad8d'
Notice: /Stage[bootstrap]/Base::Maverick/Concat[/etc/profile.d/maverick-path.sh]/File[/etc/profile.d/maverick-path.sh]/ensure: defined content as '{md5}a8aa8682f036418c92ed2af9314d11b7'
Notice: /Stage[bootstrap]/Base::Maverick/Exec[sudoers-securepath]/returns: executed successfully
Notice: /Stage[bootstrap]/Maverick_puppet::Client/Service[puppet]/ensure: ensure changed 'running' to 'stopped'
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Package[libgles2-mesa-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Exec[xu4-blacklist-mod]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-utility]/File[/srv/maverick/software/odroid-utility]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-utility]/Vcsrepo[/srv/maverick/software/odroid-utility]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-utility]/Vcsrepo[/srv/maverick/software/odroid-utility]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Package[mali-fbdev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-wiringpi]/File[/srv/maverick/software/odroid-wiringpi]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-wiringpi]/Vcsrepo[/srv/maverick/software/odroid-wiringpi]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-wiringpi]/Vcsrepo[/srv/maverick/software/odroid-wiringpi]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Exec[compile-wiringpi]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Package[axel]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_security::Ssh/File[/etc/issue.net]/content: content changed '{md5}f0ee0388ebfa8223e795491cb38a3081' to '{md5}3953f331780311210e51bf9fd89645c9'
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-cpu-control]/File[/srv/maverick/software/odroid-cpu-control]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-cpu-control]/Vcsrepo[/srv/maverick/software/odroid-cpu-control]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Oncevcsrepo[git-odroid-cpu-control]/Vcsrepo[/srv/maverick/software/odroid-cpu-control]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/File[/srv/maverick/software/maverick/bin/cpu-control]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Exec[odroid-boot-governor-others]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Exec[odroid-boot-governor-requested]/returns: executed successfully
Notice: /Stage[main]/Clamav::User/Group[clamav]/ensure: created
Notice: /Stage[main]/Clamav::User/User[clamav]/ensure: created
Notice: /Stage[main]/Clamav::Install/Package[clamav]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_security::Ssh/File[/etc/issue]/content: content changed '{md5}1e7672cbc2f76c3e9daad0e290e711b9' to '{md5}3953f331780311210e51bf9fd89645c9'
Notice: /Stage[main]/Maverick_desktop/Exec[stop-desktop-target]/returns: executed successfully
Notice: /Stage[main]/Maverick_desktop/Exec[disable-desktop-target]/returns: executed successfully
Notice: /Stage[main]/Clamav::Clamd/Package[clamd]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Clamav::Clamd/File[clamd.conf]/content: content changed '{md5}8ad120d3891a6d3d95d0e719d98901d9' to '{md5}25154881f36d3646cddaebee2e7aa274'
Notice: /Stage[main]/Clamav::Clamd/Service[clamd]/enable: enable changed 'true' to 'false'
Notice: /Stage[main]/Clamav::Clamd/Service[clamd]: Triggered 'refresh' from 2 events
Notice: /Stage[main]/Ssh::Client::Config/File[/etc/ssh/ssh_config]/content: content changed '{md5}ac848ff6a465188e7dd91cf91dbe4889' to '{md5}6b6e968bce40150262b7ab85822e7c07'
Notice: /Stage[main]/Ssh::Client::Config/File[/etc/ssh/ssh_known_hosts]/ensure: created
Notice: /Stage[main]/Firewall::Linux::Debian/Package[iptables-persistent]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Odroid::Init/Concat[/etc/profile.d/maverick-path-odroid.sh]/File[/etc/profile.d/maverick-path-odroid.sh]/ensure: defined content as '{md5}5a2bd0ad90f14cfbfbb1c8f8e02b9198'
Notice: /Stage[main]/Base::Console/File[/etc/systemd/system/maverick-motd.service]/ensure: defined content as '{md5}2f63bf4720c48120e43b8f9b630706dd'
Notice: /Stage[main]/Base::Console/Package[screen]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Base::Console/File[/etc/update-motd.d/00-header]/ensure: removed
Notice: /Stage[main]/Base::Console/File[/etc/profile.d/colorprompt.sh]/ensure: defined content as '{md5}1d8c3d68353c40a5a1c734aa9562fbe3'
Notice: /Stage[main]/Base::Console/File[/etc/update-motd.d/10-help-text]/ensure: removed
Notice: /Stage[main]/Base::Console/Service[maverick-motd]/enable: enable changed 'false' to 'true'
Notice: /Stage[main]/Base::Functions/Exec[maverick-systemctl-daemon-reload]: Triggered 'refresh' from 1 events
Notice: /Stage[main]/Ssh::Server::Config/Concat[/etc/ssh/sshd_config]/File[/etc/ssh/sshd_config]/content: content changed '{md5}bccf9af9c7027afd0895d8ff8e02761a' to '{md5}9195d85363057b282d35c71a9e2673cc'
Notice: /Stage[main]/Ssh::Server::Config/Concat[/etc/ssh/sshd_config]/File[/etc/ssh/sshd_config]/mode: mode changed '0644' to '0600'
Notice: /Stage[main]/Ssh::Server::Service/Service[ssh]: Triggered 'refresh' from 2 events
Notice: /Stage[main]/Clamav::Freshclam/File[freshclam.conf]/content: content changed '{md5}0aecf19c862684aa741fd9a21176e2ab' to '{md5}fca3a121f532f932ee1c3548597268a7'
Notice: /Stage[main]/Clamav::Freshclam/File[freshclam.conf]/owner: owner changed 'clamav' to 'root'
Notice: /Stage[main]/Clamav::Freshclam/File[freshclam.conf]/group: group changed 'adm' to 'root'
Notice: /Stage[main]/Clamav::Freshclam/File[freshclam.conf]/mode: mode changed '0444' to '0644'
Notice: /Stage[main]/Clamav::Freshclam/Service[freshclam]/ensure: ensure changed 'running' to 'stopped'
Notice: /Stage[main]/Clamav::Freshclam/Service[freshclam]: Triggered 'refresh' from 4 events
Notice: /Stage[main]/Maverick_security::Firewall_pre/Firewall[000 accept all icmp]/ensure: created
Notice: /Stage[main]/Maverick_security::Firewall_pre/Firewall[001 accept all to lo interface]/ensure: created
Notice: /Stage[main]/Maverick_security::Firewall_pre/Firewall[002 accept related established rules]/ensure: created
Notice: /Stage[main]/Maverick_security::Firewall_common/Firewall[10 allow ssh access]/ensure: created
Notice: /Stage[main]/Maverick_security::Firewall_post/Firewall[999 drop all]/ensure: created
Notice: Finished catalog run in 604.74 seconds

-------------------------
WARNING: If this is the first bootstrap run, please reboot NOW to activate system changes.
If system is not rebooted after first bootstrap run, further runs may not work as expected.
After reboot, login as 'mav' user - default password is 'wingman'
-------------------------

Maverick finished, happy flying :)


real	12m35.500s
user	3m49.910s
sys	1m42.230s
```

--flight run:
```
[bootstrap] [mav@odroid ~]$ time maverick --env=flight --configure

Maverick - UAV Companion Computer Automation

Environment marker set but is being ignored as --env is set
Maverick Environment:    flight 
Proceeding to update system configuration - please be patient, this can take a while..

Warning: Scope(Class[Maverick_ros]): ROS: supported platform detected for kinetic distribution, using native packages
Warning: Scope(Oncevcsrepo[git-dronekit-la]): oncevcsrepo: /srv/maverick/software/dronekit-la git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-fc-dronekit-python]): oncevcsrepo: /srv/maverick/code/fc/dronekit-python git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-odroid-ocam]): oncevcsrepo: /srv/maverick/software/odroid-ocam git repo doesn't exist locally, cloning may take a while..
Notice: Compiled catalog for odroid.home in environment flight in 8.26 seconds
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/.environment]/content: content changed '{md5}ca4c50b905dc21ea17a10549a6f5944f' to '{md5}e325b16aa10bc2b065742595902073cb'
Notice: /Stage[bootstrap]/Maverick_puppet::Client/File[/etc/puppet/puppet.conf]/content: content changed '{md5}60fd12d43f68fe2de10d8e0a4e38ad8d' to '{md5}5704c1e62840301927652a5fbd70d127'
Notice: /Stage[main]/Maverick_vision/Package[v4l-conf]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-tools]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/File[/srv/maverick/data/config/maverick-visiond.conf]/ensure: defined content as '{md5}936fefc3e11a7208982302bacef73fb5'
Notice: /Stage[main]/Maverick_vision/Package[gir1.2-gstreamer-1.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-bad]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[libgstreamer1.0-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[python-gst-1.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[python-wstool]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/etc/systemd/system/maverick-mavros-fc.service]/ensure: defined content as '{md5}d3fd47926cff21094b894d4ecfbb422c'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-good]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/data/config/mavproxy-fc.conf]/ensure: defined content as '{md5}fe428103cdd178bc1fbfa90e6f00d13a'
Notice: /Stage[main]/Maverick_vision/Package[libgstreamer-plugins-base1.0-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/File[/srv/maverick/software/maverick/bin/maverick-visiond]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Package[libudev-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Package[libv4l-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/data/config/mavproxy-fc.screen.conf]/ensure: defined content as '{md5}5823f86f08c52fb304cee9b1e4b6308c'
Notice: /Stage[main]/Maverick_vision/Package[gir1.2-clutter-gst-2.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/etc/systemd/system/maverick-mavros-sitl.service]/ensure: defined content as '{md5}6628cfa772708f73c166d936c5ac6a54'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/code/fc]/ensure: created
Notice: /Stage[main]/Maverick_vision/File[/etc/systemd/system/maverick-visiond.service]/ensure: defined content as '{md5}aecd702744132e1da2d12973ea7afa48'
Notice: /Stage[main]/Maverick_vision/Service[maverick-visiond]/enable: enable changed 'false' to 'true'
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
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Oncevcsrepo[git-odroid-ocam]/File[/srv/maverick/software/odroid-ocam]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Oncevcsrepo[git-odroid-ocam]/Vcsrepo[/srv/maverick/software/odroid-ocam]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Oncevcsrepo[git-odroid-ocam]/Vcsrepo[/srv/maverick/software/odroid-ocam]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Package[qt4-default]/ensure: ensure changed 'purged' to 'present'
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
Notice: /Stage[main]/Maverick_fc/Service[maverick-mavproxy-fc]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Exec[ocam-viewer-compile]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/File[/srv/maverick/software/maverick/bin/ocam-viewer]/ensure: created
Notice: /Stage[main]/Maverick_ros/Package[python-rosdep]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[ros-kinetic-test-mavros]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[ros-kinetic-ros-base]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[ros-kinetic-vision-opencv]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/etc/profile.d/ros-env.sh]/ensure: created
Notice: /Stage[main]/Maverick_ros/Service[maverick-mavros-sitl]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_ros/Service[maverick-mavros-fc]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-alsa]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/Maverick_security::Firewall::Firerule[mavproxy-fc-udp]/Firewall[100 allow mavproxy-fc-udp access from ]/ensure: created
Notice: /Stage[main]/Maverick_vision/Maverick_security::Firewall::Firerule[vision-rtsp-tcp]/Firewall[100 allow vision-rtsp-tcp access from ]/ensure: created
Notice: /Stage[main]/Maverick_vision/Maverick_security::Firewall::Firerule[vision-rtsp-udp]/Firewall[100 allow vision-rtsp-udp access from ]/ensure: created
Notice: /Stage[main]/Maverick_fc/Maverick_security::Firewall::Firerule[mavproxy-fc-tcp]/Firewall[100 allow mavproxy-fc-tcp access from ]/ensure: created
Notice: Finished catalog run in 2147.51 seconds

Maverick finished, happy flying :)


real	36m18.788s
user	12m20.050s
sys	6m39.565s
```

bootstrap to dev run:
```
[bootstrap] [mav@odroid ~]$ time maverick --env=dev --configure

Maverick - UAV Companion Computer Automation

Environment marker set but is being ignored as --env is set
Maverick Environment:    dev 
Proceeding to update system configuration - please be patient, this can take a while..

Warning: Scope(Class[Maverick_ros]): ROS: supported platform detected for kinetic distribution, using native packages
Warning: Scope(Class[Maverick_cloud9]): Cloud9 will be compiled and can take a long time, please be patient..
Warning: Scope(Oncevcsrepo[git-dronekit-la]): oncevcsrepo: /srv/maverick/software/dronekit-la git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-fc-dronekit-python]): oncevcsrepo: /srv/maverick/code/fc/dronekit-python git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-ardupilot]): oncevcsrepo: /srv/maverick/code/ardupilot git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Maverick_dev::Ardupilot::Fwbuildwaf[sitl_copter]): Ardupilot Firmware: copter will be compiled and can take a while, please be patient
Warning: Scope(Oncevcsrepo[git-sitl-dronekit-python]): oncevcsrepo: /srv/maverick/code/sitl/dronekit-python git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-red-balloon-finder]): oncevcsrepo: /srv/maverick/code/dronekit-apps/red-balloon-finder git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-precision-landing]): oncevcsrepo: /srv/maverick/code/dronekit-apps/precision-landing git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-cloud9]): oncevcsrepo: /srv/maverick/software/cloud9 git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-odroid-ocam]): oncevcsrepo: /srv/maverick/software/odroid-ocam git repo doesn't exist locally, cloning may take a while..
Notice: Compiled catalog for odroid.home in environment dev in 8.48 seconds
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/.environment]/content: content changed '{md5}ca4c50b905dc21ea17a10549a6f5944f' to '{md5}e77989ed21758e78331b20e477fc5582'
Notice: /Stage[bootstrap]/Maverick_puppet::Client/File[/etc/puppet/puppet.conf]/content: content changed '{md5}60fd12d43f68fe2de10d8e0a4e38ad8d' to '{md5}7d2a24ed78fbb739478b4086292b5751'
Notice: /Stage[main]/Maverick_vision/Package[v4l-conf]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-tools]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/File[/srv/maverick/data/config/maverick-visiond.conf]/ensure: defined content as '{md5}936fefc3e11a7208982302bacef73fb5'
Notice: /Stage[main]/Maverick_vision/Package[gir1.2-gstreamer-1.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-bad]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[libgstreamer1.0-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[python-gst-1.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Dronekit/File[/srv/maverick/code/dronekit-apps]/ensure: created
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-precision-landing]/File[/srv/maverick/code/dronekit-apps/precision-landing]/ensure: created
Notice: /Stage[main]/Maverick_ros/Package[python-wstool]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-precision-landing]/Vcsrepo[/srv/maverick/code/dronekit-apps/precision-landing]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-precision-landing]/Vcsrepo[/srv/maverick/code/dronekit-apps/precision-landing]/ensure: created
Notice: /Stage[main]/Maverick_ros/File[/etc/systemd/system/maverick-mavros-fc.service]/ensure: defined content as '{md5}d3fd47926cff21094b894d4ecfbb422c'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-good]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/data/config/mavproxy-fc.conf]/ensure: defined content as '{md5}fe428103cdd178bc1fbfa90e6f00d13a'
Notice: /Stage[main]/Maverick_vision/Package[libgstreamer-plugins-base1.0-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/File[/srv/maverick/software/maverick/bin/maverick-visiond]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Package[libudev-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Package[libv4l-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/data/config/mavproxy-fc.screen.conf]/ensure: defined content as '{md5}5823f86f08c52fb304cee9b1e4b6308c'
Notice: /Stage[main]/Maverick_dev::Sitl/File[/var/APM]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/code/sitl]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Virtualenv[/srv/maverick/code/sitl]/File[/srv/maverick/.virtualenvs/sitl]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Virtualenv[/srv/maverick/code/sitl]/Exec[python_virtualenv_/srv/maverick/.virtualenvs/sitl]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/var/log/dev-sitl]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/data/config/dev-sitl.conf]/ensure: defined content as '{md5}1b95febfdeb677ec6f83faa8553f373b'
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/data/config/dev-sitl.screen.conf]/ensure: defined content as '{md5}942e4da48f65adee917f66832a563678'
Notice: /Stage[main]/Maverick_vision/Package[gir1.2-clutter-gst-2.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/etc/systemd/system/maverick-mavros-sitl.service]/ensure: defined content as '{md5}6628cfa772708f73c166d936c5ac6a54'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/code/fc]/ensure: created
Notice: /Stage[main]/Maverick_vision/File[/etc/systemd/system/maverick-visiond.service]/ensure: defined content as '{md5}aecd702744132e1da2d12973ea7afa48'
Notice: /Stage[main]/Maverick_vision/Service[maverick-visiond]/enable: enable changed 'false' to 'true'
Notice: /Stage[main]/Maverick_vision/Package[x264]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-dronekit-la]/File[/srv/maverick/software/dronekit-la]/ensure: created
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-dronekit-la]/Vcsrepo[/srv/maverick/software/dronekit-la]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-dronekit-la]/Vcsrepo[/srv/maverick/software/dronekit-la]/ensure: created
Notice: /Stage[main]/Maverick_fc/Exec[compile-dronekit-la]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/.virtualenvs/sitl/lib/python2.7/no-global-site-packages.txt]/ensure: removed
Notice: /Stage[main]/Maverick_dev::Sitl/Oncevcsrepo[git-sitl-dronekit-python]/File[/srv/maverick/code/sitl/dronekit-python]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Oncevcsrepo[git-sitl-dronekit-python]/Vcsrepo[/srv/maverick/code/sitl/dronekit-python]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_dev::Sitl/Oncevcsrepo[git-sitl-dronekit-python]/Vcsrepo[/srv/maverick/code/sitl/dronekit-python]/ensure: created
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/var/log/mavproxy-fc]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/File[/srv/maverick/software/maverick/bin/dev-sitl.sh]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/File[/etc/systemd/system/maverick-dev-sitl.service]/ensure: defined content as '{md5}1d6ccbf52672de45c7f9ce5543f2d478'
Notice: /Stage[main]/Maverick_vision/Package[uvcdynctrl]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Exec[ros-repo]/returns: executed successfully
Notice: /Stage[main]/Maverick_ros/Exec[ros-repo-key]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[python-empy]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[arduino-core]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[genromfs]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Oncevcsrepo[git-ardupilot]/File[/srv/maverick/code/ardupilot]/ensure: created
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[gawk]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[gcc-arm-none-eabi]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Package[gdb-arm-none-eabi]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/software/maverick/bin/mavproxy-fc.sh]/ensure: created
Notice: /Stage[main]/Maverick_fc/File[/etc/systemd/system/maverick-mavproxy-fc.service]/ensure: defined content as '{md5}a2f9fb69f06f7075b032dd9e6415d67a'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-ugly]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-red-balloon-finder]/File[/srv/maverick/code/dronekit-apps/red-balloon-finder]/ensure: created
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-red-balloon-finder]/Vcsrepo[/srv/maverick/code/dronekit-apps/red-balloon-finder]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_dev::Dronekit/Oncevcsrepo[git-red-balloon-finder]/Vcsrepo[/srv/maverick/code/dronekit-apps/red-balloon-finder]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Oncevcsrepo[git-odroid-ocam]/File[/srv/maverick/software/odroid-ocam]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Oncevcsrepo[git-odroid-ocam]/Vcsrepo[/srv/maverick/software/odroid-ocam]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Oncevcsrepo[git-odroid-ocam]/Vcsrepo[/srv/maverick/software/odroid-ocam]/ensure: created
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Package[qt4-default]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Base::Console/File[/etc/profile.d/colorprompt.sh]/content: content changed '{md5}1d8c3d68353c40a5a1c734aa9562fbe3' to '{md5}002bfc2620529412bf165742cbf25cfb'
Notice: /Stage[main]/Maverick_ros/Exec[ros-aptupdate]/returns: executed successfully
Notice: /Stage[main]/Maverick_ros/Package[python-rosinstall-generator]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[python-rosinstall]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/Python::Virtualenv[/srv/maverick/code/fc]/File[/srv/maverick/.virtualenvs/fc]/ensure: created
Notice: /Stage[main]/Maverick_fc/Python::Virtualenv[/srv/maverick/code/fc]/Exec[python_virtualenv_/srv/maverick/.virtualenvs/fc]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Pip[pip-dronekit-sitl]/Exec[pip_install_pip-dronekit-sitl]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Pip[pip-mavproxy-sitl]/Exec[pip_install_pip-mavproxy-sitl]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Ardupilot/Python::Pip[pip-future]/Exec[pip_install_pip-future]/returns: executed successfully
Notice: /Stage[main]/Maverick_vision/Python::Pip[pip-v4l2]/Exec[pip_install_pip-v4l2]/returns: executed successfully
Notice: /Stage[main]/Maverick_fc/Python::Pip[pip-mavproxy-fc]/Exec[pip_install_pip-mavproxy-fc]/returns: executed successfully
Notice: /Stage[main]/Maverick_fc/Python::Pip[pip-dronekit-fc]/Exec[pip_install_pip-dronekit-fc]/returns: executed successfully
Notice: /Stage[main]/Maverick_dev::Sitl/Python::Pip[pip-dronekit-sitl-sitl]/Exec[pip_install_pip-dronekit-sitl-sitl]/returns: executed successfully
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/.virtualenvs/fc/lib/python2.7/no-global-site-packages.txt]/ensure: removed
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-fc-dronekit-python]/File[/srv/maverick/code/fc/dronekit-python]/ensure: created
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-fc-dronekit-python]/Vcsrepo[/srv/maverick/code/fc/dronekit-python]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_fc/Oncevcsrepo[git-fc-dronekit-python]/Vcsrepo[/srv/maverick/code/fc/dronekit-python]/ensure: created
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
Notice: /Stage[main]/Base::Functions/Exec[maverick-systemctl-daemon-reload]: Triggered 'refresh' from 6 events
Notice: /Stage[main]/Maverick_fc/Service[maverick-mavproxy-fc]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_dev::Sitl/Service[maverick-dev-sitl]/enable: enable changed 'false' to 'true'
Notice: /Stage[main]/Maverick_dev::Sitl/Service[maverick-dev-sitl]: Triggered 'refresh' from 4 events
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/Exec[ocam-viewer-compile]/returns: executed successfully
Notice: /Stage[main]/Maverick_baremetal::Peripheral::Ocam/File[/srv/maverick/software/maverick/bin/ocam-viewer]/ensure: created
Notice: /Stage[main]/Maverick_ros/Package[python-rosdep]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[ros-kinetic-test-mavros]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[ros-kinetic-ros-base]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[ros-kinetic-vision-opencv]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/etc/profile.d/ros-env.sh]/ensure: created
Notice: /Stage[main]/Maverick_ros/Service[maverick-mavros-sitl]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_ros/Service[maverick-mavros-fc]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_dev::Ardupilot/Oncevcsrepo[git-ardupilot]/Vcsrepo[/srv/maverick/code/ardupilot]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_dev::Ardupilot/Oncevcsrepo[git-ardupilot]/Vcsrepo[/srv/maverick/code/ardupilot]/ensure: created
Notice: /Stage[main]/Maverick_dev::Ardupilot/Maverick_dev::Ardupilot::Fwbuildwaf[sitl_copter]/Exec[ardupilotfw_sitl_copter]/returns: executed successfully
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-alsa]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/Maverick_security::Firewall::Firerule[mavproxy-fc-udp]/Firewall[100 allow mavproxy-fc-udp access from ]/ensure: created
Notice: /Stage[main]/Maverick_vision/Maverick_security::Firewall::Firerule[vision-rtsp-tcp]/Firewall[100 allow vision-rtsp-tcp access from ]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Maverick_security::Firewall::Firerule[mavproxy-sitl]/Firewall[100 allow mavproxy-sitl access from ]/ensure: created
Notice: /Stage[main]/Maverick_vision/Maverick_security::Firewall::Firerule[vision-rtsp-udp]/Firewall[100 allow vision-rtsp-udp access from ]/ensure: created
Notice: /Stage[main]/Maverick_cloud9/Maverick_security::Firewall::Firerule[cloud9]/Firewall[100 allow cloud9 access from ]/ensure: created
Notice: /Stage[main]/Maverick_fc/Maverick_security::Firewall::Firerule[mavproxy-fc-tcp]/Firewall[100 allow mavproxy-fc-tcp access from ]/ensure: created
Notice: /Stage[main]/Maverick_dev::Sitl/Maverick_security::Firewall::Firerule[dev-sitl]/Firewall[100 allow dev-sitl access from ]/ensure: created
Notice: Finished catalog run in 3902.97 seconds

Maverick finished, happy flying :)


real	65m36.757s
user	28m7.675s
sys	10m19.280s
[dev] [mav@odroid ~]$ 
```