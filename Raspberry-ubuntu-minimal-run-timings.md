Raspberry pi 2 - ubuntu-minimal flight run:
```
[bootstrap] [mav@ubuntu-minimal ~]$ time maverick --configure --env=flight

Maverick - UAV Companion Computer Automation

Environment marker set but is being ignored as --env is set
Maverick Environment:    flight 
Proceeding to update system configuration - please be patient, this can take a while..
Warning: Scope(Class[Maverick_ros]): ROS: supported platform detected for kinetic distribution, using native packages
Warning: Scope(Oncevcsrepo[git-dronekit-la]): oncevcsrepo: /srv/maverick/software/dronekit-la git repo doesn't exist locally, cloning may take a while..
Warning: Scope(Oncevcsrepo[git-fc-dronekit-python]): oncevcsrepo: /srv/maverick/code/fc/dronekit-python git repo doesn't exist locally, cloning may take a while..
Notice: Compiled catalog for ubuntu-minimal.home in environment flight in 14.78 seconds
Notice: /Stage[bootstrap]/Base::Maverick/File[/srv/maverick/.environment]/content: content changed '{md5}ca4c50b905dc21ea17a10549a6f5944f' to '{md5}e325b16aa10bc2b065742595902073cb'
Notice: /Stage[bootstrap]/Maverick_puppet::Client/File[/etc/puppet/puppet.conf]/content: content changed '{md5}60fd12d43f68fe2de10d8e0a4e38ad8d' to '{md5}5704c1e62840301927652a5fbd70d127'
Notice: /Stage[main]/Maverick_vision/Package[v4l-conf]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-tools]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/File[/srv/maverick/data/config/maverick-visiond.conf]/ensure: defined content as '{md5}936fefc3e11a7208982302bacef73fb5'
Notice: /Stage[main]/Maverick_vision/Package[gir1.2-gstreamer-1.0]/ensure: ensure changed 'purged' to 'present'
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install gstreamer1.0-plugins-bad' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
Notice: /Stage[main]/Maverick_vision/Package[libgstreamer1.0-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/Package[python-gst-1.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/Package[python-wstool]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/etc/systemd/system/maverick-mavros-fc.service]/ensure: defined content as '{md5}d3fd47926cff21094b894d4ecfbb422c'

Notice: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-good]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/data/config/mavproxy-fc.conf]/ensure: defined content as '{md5}fe428103cdd178bc1fbfa90e6f00d13a'
Notice: /Stage[main]/Maverick_vision/Package[libgstreamer-plugins-base1.0-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_vision/File[/srv/maverick/software/maverick/bin/maverick-visiond]/ensure: created
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/data/config/mavproxy-fc.screen.conf]/ensure: defined content as '{md5}5823f86f08c52fb304cee9b1e4b6308c'
Notice: /Stage[main]/Maverick_vision/Package[gir1.2-clutter-gst-2.0]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_ros/File[/etc/systemd/system/maverick-mavros-sitl.service]/ensure: defined content as '{md5}6628cfa772708f73c166d936c5ac6a54'
Notice: /Stage[main]/Maverick_fc/File[/srv/maverick/code/fc]/ensure: created
Notice: /Stage[main]/Maverick_vision/File[/etc/systemd/system/maverick-visiond.service]/ensure: defined content as '{md5}aecd702744132e1da2d12973ea7afa48'
Notice: /Stage[main]/Maverick_vision/Service[maverick-visiond]/enable: enable changed 'false' to 'true'
Error: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install gstreamer1.0-omx' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
E: Unable to locate package gstreamer1.0-omx
E: Couldn't find any package by glob 'gstreamer1.0-omx'
E: Couldn't find any package by regex 'gstreamer1.0-omx'
Error: /Stage[main]/Maverick_vision/Package[gstreamer1.0-omx]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install gstreamer1.0-omx' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
E: Unable to locate package gstreamer1.0-omx
E: Couldn't find any package by glob 'gstreamer1.0-omx'
E: Couldn't find any package by regex 'gstreamer1.0-omx'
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
Notice: Finished catalog run in 6143.78 seconds

Maverick finished, happy flying :)


real	103m8.599s
user	24m16.470s
sys	3m41.890s
```