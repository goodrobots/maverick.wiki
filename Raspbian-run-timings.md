Raspberry pi 2 bootstrap run on 1mb broadband:
```
real	16m20.129s
user	5m19.680s
sys	1m43.570s
```

Raspberry pi 2 bootstrap run on 300mb broadband:
```
real	22m30.193s
user	5m43.970s
sys	1m55.260s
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