```
[dev] [mav@odroid ~/software/maverick/conf/local-nodes]$ ls -l
total 8
-rw-r--r-- 1 mav mav 451 Oct 25 15:26 README
-rw-r--r-- 1 mav mav 921 Oct 25 18:07 fnoop-odroid.json
[dev] [mav@odroid ~/software/maverick/conf/local-nodes]$ maverick --configure

Maverick - UAV Companion Computer Automation

Environment marker set and is being used to set maverick environment: dev
Maverick Environment:    dev 
Proceeding to update system configuration - please be patient, this can take a while..
Notice: Compiled catalog for odroid.home in environment dev in 7.13 seconds
Notice: /Stage[main]/Maverick_ros::Ros/Service[maverick-mavros-sitl]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_ros::Ros/Service[maverick-mavros-fc]/ensure: ensure changed 'stopped' to 'running'
Notice: Finished catalog run in 31.58 seconds

Maverick finished, happy flying :)

[dev] [mav@odroid ~/software/maverick/conf/local-nodes]$ hostname fnoop-odroid
hostname: you must be root to change the host name
[dev] [mav@odroid ~/software/maverick/conf/local-nodes]$ sudo hostname fnoop-odroid
[dev] [mav@odroid ~/software/maverick/conf/local-nodes]$ maverick --configure

Maverick - UAV Companion Computer Automation

Environment marker set and is being used to set maverick environment: dev
Maverick Environment:    dev 
Proceeding to update system configuration - please be patient, this can take a while..
sudo: unable to resolve host fnoop-odroid
Warning: Scope(Class[Maverick_network]): Disabling NetworkManager connection manager: Please reset hardware and log back in if the connection hangs.  Please reboot when maverick is completed to activate new network config.
Warning: Scope(Oncevcsrepo[git-wifibroadcast]): oncevcsrepo: /srv/maverick/software/wifibroadcast git repo doesn't exist locally, cloning may take a while..
Notice: Compiled catalog for fnoop-odroid.home in environment dev in 8.70 seconds
Notice: /Stage[bootstrap]/Base::Maverick/Git::Config[user.name]/Git_config[user.name]/value: value changed '' to 'fnoop'
Notice: /Stage[bootstrap]/Base::Maverick/Git::Config[user.email]/Git_config[user.email]/value: value changed '' to 'xxx@xxx.com'
Notice: /Stage[bootstrap]/Base::Hostip/Exec[loophost01]/returns: executed successfully
Notice: /Stage[main]/Maverick_network/Base::Sysctl::Conf[net.core.rmem_max]/Exec[sysctl_conf_add_net.core.rmem_max]/returns: executed successfully
Notice: /Stage[main]/Maverick_network::Avahi/Package[avahi-utils]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_network/Package[dnsutils]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_network::Wifibroadcast/Package[libpcap-dev]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_network/Package[nload]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_network/Exec[dhcp-reduce-timeout]/returns: executed successfully
Notice: /Stage[main]/Maverick_network/Package[rfkill]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_network/File[/etc/systemd/system/rfkill-unblock.service]/ensure: defined content as '{md5}5a9f6973d882ee8085e3c898c08d6ece'
Notice: /Stage[main]/Maverick_network/Base::Sysctl::Conf[net.core.wmem_max]/Exec[sysctl_conf_net.core.wmem_max]/returns: executed successfully
Notice: /Stage[main]/Maverick_security::Ssh/File[/etc/issue.net]/content: content changed '{md5}3953f331780311210e51bf9fd89645c9' to '{md5}5a173d660729c6e2c5735aec6da6c1b4'
Notice: /Stage[main]/Maverick_network/File[/srv/maverick/software/maverick/bin/monitor-interface.sh]/ensure: created
Notice: /Stage[main]/Maverick_network/File[/etc/systemd/system/monitor-interface@.service]/ensure: defined content as '{md5}9f7f3437e1b5fb70c7c3e44b03599336'
Notice: /Stage[main]/Maverick_network/Package[ethtool]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_network/Package[wireless-tools]/ensure: ensure changed 'purged' to 'present'
Notice: /Stage[main]/Maverick_network/Base::Sysctl::Conf[net.ipv4.tcp_rmem]/Exec[sysctl_conf_net.ipv4.tcp_rmem]/returns: executed successfully
Notice: /Stage[main]/Maverick_network/Base::Sysctl::Conf[net.ipv4.tcp_rmem]/Exec[sysctl_conf_add_net.ipv4.tcp_rmem]/returns: executed successfully
Notice: /Stage[main]/Maverick_network::Avahi/File[/etc/avahi/avahi-daemon.conf]/content: content changed '{md5}97d541005ab4ecf02e873c729c461ae7' to '{md5}ccbce7a6fa5c5d18fe603373510ee1d9'
Notice: /Stage[main]/Maverick_network::Avahi/Service[avahi-daemon]: Triggered 'refresh' from 1 events
Notice: /Stage[main]/Maverick_network/File[/etc/udev/rules.d/75-persistent-net-generator.rules]/ensure: created
Notice: /Stage[main]/Maverick_security::Ssh/File[/etc/issue]/content: content changed '{md5}3953f331780311210e51bf9fd89645c9' to '{md5}5a173d660729c6e2c5735aec6da6c1b4'
Notice: /Stage[main]/Maverick_network/File[/etc/udev/rules.d/80-net-setup-link.rules]/ensure: created
Notice: /Stage[main]/Maverick_network/Maverick_network::Process_interface[wcast0]/Maverick_network::Monitor-interface[wcast0]/File[/srv/maverick/data/config/monitor-interface-wcast0.conf]/ensure: defined content as '{md5}f54eff10248ee618a81b084bf552bb12'
Notice: /Stage[main]/Maverick_network/Base::Sysctl::Conf[net.core.wmem_max]/Exec[sysctl_conf_add_net.core.wmem_max]/returns: executed successfully
Notice: /Stage[main]/Maverick_network/Base::Sysctl::Conf[net.ipv4.tcp_wmem]/Exec[sysctl_conf_add_net.ipv4.tcp_wmem]/returns: executed successfully
Notice: /Stage[main]/Maverick_network::Wifibroadcast/Oncevcsrepo[git-wifibroadcast]/File[/srv/maverick/software/wifibroadcast]/ensure: created
Notice: /Stage[main]/Maverick_network::Wifibroadcast/Oncevcsrepo[git-wifibroadcast]/Vcsrepo[/srv/maverick/software/wifibroadcast]/ensure: Creating repository from present
Notice: /Stage[main]/Maverick_network::Wifibroadcast/Oncevcsrepo[git-wifibroadcast]/Vcsrepo[/srv/maverick/software/wifibroadcast]/ensure: created
Notice: /Stage[main]/Maverick_network::Wifibroadcast/Exec[compile-wifibroadcast]/returns: executed successfully
Notice: /Stage[main]/Maverick_network/Service[NetworkManager.service]/enable: enable changed 'true' to 'false'
Notice: /Stage[main]/Maverick_network/Service[NetworkManager-wait-online]/ensure: ensure changed 'running' to 'stopped'
Notice: /Stage[main]/Maverick_network/Package[network-manager]/ensure: removed
Notice: /Stage[main]/Network/File[/etc/hostname]/content: content changed '{md5}665c0e30af9f9369d1ceceaf72da5845' to '{md5}42651b7d26e5f1d7f4d2b8780d36b962'
Notice: /Stage[main]/Base::Functions/Exec[maverick-systemctl-daemon-reload]: Triggered 'refresh' from 2 events
Notice: /Stage[main]/Maverick_network/Maverick_network::Process_interface[wcast0]/Maverick_network::Monitor-interface[wcast0]/Service[monitor-interface@wcast0]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_ros::Ros/Service[maverick-mavros-sitl]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_ros::Ros/Service[maverick-mavros-fc]/ensure: ensure changed 'stopped' to 'running'
Notice: /Stage[main]/Maverick_network/Concat[/etc/udev/rules.d/10-network-customnames.rules]/File[/etc/udev/rules.d/10-network-customnames.rules]/ensure: defined content as '{md5}baa01507cdb30f1e836b8aff3cddb9c2'
Notice: /Stage[main]/Maverick_network/Network::Interface[lo]/Concat[/etc/network/interfaces]/File[/etc/network/interfaces]/content: content changed '{md5}4b09c86aaeef72f7afda6caeccf40882' to '{md5}d7f4a72c59bf0feeda2836b85cda94c0'
Notice: /Stage[main]/Maverick_network/Service[rfkill-unblock.service]/enable: enable changed 'false' to 'true'
Notice: /Stage[main]/Maverick_network::Avahi/Maverick_security::Firewall::Firerule[avahi]/Firewall[100 allow avahi access from ]/ensure: created
Notice: Finished catalog run in 178.40 seconds

Maverick finished, happy flying :)

[dev] [mav@odroid ~/software/maverick/conf/local-nodes]$ 
```