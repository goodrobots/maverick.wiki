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
The following additional packages will be installed:
  acl adwaita-icon-theme at-spi2-core colord colord-data fontconfig
  fontconfig-config fonts-dejavu-core freepats glib-networking
  glib-networking-common glib-networking-services gsettings-desktop-schemas
  gstreamer1.0-plugins-bad-faad gstreamer1.0-plugins-bad-videoparsers
  gstreamer1.0-plugins-base hicolor-icon-theme humanity-icon-theme libaacs0
  libass5 libasyncns0 libatk-bridge2.0-0 libatk1.0-0 libatk1.0-data
  libatspi2.0-0 libavahi-client3 libavahi-common-data libavahi-common3
  libavcodec-ffmpeg56 libavformat-ffmpeg56 libavutil-ffmpeg54 libbdplus0
  libbluray1 libboost-filesystem1.58.0 libboost-system1.58.0 libbs2b0
  libcairo-gobject2 libcairo2 libcdparanoia0 libchromaprint0 libcolord2
  libcolorhug2 libcroco3 libcups2 libdatrie1 libdc1394-22 libdca0 libde265-0
  libdrm-amdgpu1 libdrm-freedreno1 libdrm-nouveau2 libdrm-radeon1 libdvdnav4
  libdvdread4 libegl1-mesa libepoxy0 libexif12 libfaad2 libflac8 libflite1
  libfluidsynth1 libfontconfig1 libgbm1 libgd3 libgdk-pixbuf2.0-0
  libgdk-pixbuf2.0-common libgl1-mesa-dri libgl1-mesa-glx libglapi-mesa
  libgme0 libgphoto2-6 libgphoto2-l10n libgphoto2-port12 libgraphite2-3
  libgsm1 libgstreamer-plugins-bad1.0-0 libgstreamer-plugins-base1.0-0
  libgstreamer-plugins-good1.0-0 libgtk-3-0 libgtk-3-bin libgtk-3-common
  libgtk2.0-0 libgtk2.0-bin libgtk2.0-common libgudev-1.0-0 libgusb2
  libharfbuzz0b libieee1284-3 libilmbase12 libjack-jackd2-0 libjasper1
  libjson-glib-1.0-0 libjson-glib-1.0-common libkate1 libllvm3.8 libmimic0
  libmirclient9 libmircommon5 libmirprotobuf3 libmjpegutils-2.1-0 libmms0
  libmodplug1 libmp3lame0 libmpeg2encpp-2.1-0 libmplex2-2.1-0 libofa0 libogg0
  libopenal-data libopenal1 libopencv-calib3d2.4v5 libopencv-contrib2.4v5
  libopencv-core2.4v5 libopencv-features2d2.4v5 libopencv-flann2.4v5
  libopencv-highgui2.4v5 libopencv-imgproc2.4v5 libopencv-legacy2.4v5
  libopencv-ml2.4v5 libopencv-objdetect2.4v5 libopencv-video2.4v5 libopenexr22
  libopenjpeg5 libopus0 liborc-0.4-0 libpango-1.0-0 libpangocairo-1.0-0
  libpangoft2-1.0-0 libpixman-1-0 libpolkit-agent-1-0 libpolkit-backend-1-0
  libprotobuf-lite9v5 libproxy1v5 libpulse0 libraw1394-11 librest-0.7-0
  librsvg2-2 librsvg2-common libsane libsane-common libsbc1
  libschroedinger-1.0-0 libshine3 libsnappy1v5 libsndfile1 libsoundtouch1
  libsoup-gnome2.4-1 libsoup2.4-1 libsoxr0 libspandsp2 libspeex1 libsrtp0
  libssh-gcrypt-4 libswresample-ffmpeg1 libswscale-ffmpeg3 libthai-data
  libthai0 libtheora0 libtwolame0 libtxc-dxtn-s2tc0 libva1 libvdpau1
  libvisual-0.4-0 libvo-aacenc0 libvo-amrwbenc0 libvorbis0a libvorbisenc2
  libvpx3 libwavpack1 libwayland-client0 libwayland-cursor0
  libwayland-egl1-mesa libwayland-server0 libwildmidi-config libwildmidi1
  libx11-xcb1 libx264-148 libx265-79 libxcb-dri2-0 libxcb-dri3-0 libxcb-glx0
  libxcb-present0 libxcb-render0 libxcb-shm0 libxcb-sync1 libxcb-xfixes0
  libxcomposite1 libxcursor1 libxdamage1 libxfixes3 libxi6 libxinerama1
  libxkbcommon0 libxpm4 libxrandr2 libxrender1 libxshmfence1 libxtst6
  libxvidcore4 libxxf86vm1 libzbar0 libzvbi-common libzvbi0 mesa-vdpau-drivers
  policykit-1 ubuntu-mono va-driver-all vdpau-driver-all vdpau-va-driver
  x11-common
Suggested packages:
  colord-sensor-argyll frei0r-plugins gvfs libbluray-bdj libchromaprint-tools
  python-acoustid cups-common libdvdcss2 alsa-base libgd-tools gphoto2
  libvisual-0.4-plugins jackd2 libjasper-runtime libportaudio2 opus-tools
  pulseaudio libraw1394-doc librsvg2-bin avahi-daemon hplip libsane-extras
  sane-utils speex srtp-utils libvdpau-va-gl1
The following NEW packages will be installed:
  acl adwaita-icon-theme at-spi2-core colord colord-data fontconfig
  fontconfig-config fonts-dejavu-core freepats glib-networking
  glib-networking-common glib-networking-services gsettings-desktop-schemas
  gstreamer1.0-plugins-bad gstreamer1.0-plugins-bad-faad
  gstreamer1.0-plugins-bad-videoparsers gstreamer1.0-plugins-base
  hicolor-icon-theme humanity-icon-theme libaacs0 libass5 libasyncns0
  libatk-bridge2.0-0 libatk1.0-0 libatk1.0-data libatspi2.0-0 libavahi-client3
  libavahi-common-data libavahi-common3 libavcodec-ffmpeg56
  libavformat-ffmpeg56 libavutil-ffmpeg54 libbdplus0 libbluray1
  libboost-filesystem1.58.0 libboost-system1.58.0 libbs2b0 libcairo-gobject2
  libcairo2 libcdparanoia0 libchromaprint0 libcolord2 libcolorhug2 libcroco3
  libcups2 libdatrie1 libdc1394-22 libdca0 libde265-0 libdrm-amdgpu1
  libdrm-freedreno1 libdrm-nouveau2 libdrm-radeon1 libdvdnav4 libdvdread4
  libegl1-mesa libepoxy0 libexif12 libfaad2 libflac8 libflite1 libfluidsynth1
  libfontconfig1 libgbm1 libgd3 libgdk-pixbuf2.0-0 libgdk-pixbuf2.0-common
  libgl1-mesa-dri libgl1-mesa-glx libglapi-mesa libgme0 libgphoto2-6
  libgphoto2-l10n libgphoto2-port12 libgraphite2-3 libgsm1
  libgstreamer-plugins-bad1.0-0 libgstreamer-plugins-base1.0-0
  libgstreamer-plugins-good1.0-0 libgtk-3-0 libgtk-3-bin libgtk-3-common
  libgtk2.0-0 libgtk2.0-bin libgtk2.0-common libgudev-1.0-0 libgusb2
  libharfbuzz0b libieee1284-3 libilmbase12 libjack-jackd2-0 libjasper1
  libjson-glib-1.0-0 libjson-glib-1.0-common libkate1 libllvm3.8 libmimic0
  libmirclient9 libmircommon5 libmirprotobuf3 libmjpegutils-2.1-0 libmms0
  libmodplug1 libmp3lame0 libmpeg2encpp-2.1-0 libmplex2-2.1-0 libofa0 libogg0
  libopenal-data libopenal1 libopencv-calib3d2.4v5 libopencv-contrib2.4v5
  libopencv-core2.4v5 libopencv-features2d2.4v5 libopencv-flann2.4v5
  libopencv-highgui2.4v5 libopencv-imgproc2.4v5 libopencv-legacy2.4v5
  libopencv-ml2.4v5 libopencv-objdetect2.4v5 libopencv-video2.4v5 libopenexr22
  libopenjpeg5 libopus0 liborc-0.4-0 libpango-1.0-0 libpangocairo-1.0-0
  libpangoft2-1.0-0 libpixman-1-0 libpolkit-agent-1-0 libpolkit-backend-1-0
  libprotobuf-lite9v5 libproxy1v5 libpulse0 libraw1394-11 librest-0.7-0
  librsvg2-2 librsvg2-common libsane libsane-common libsbc1
  libschroedinger-1.0-0 libshine3 libsnappy1v5 libsndfile1 libsoundtouch1
  libsoup-gnome2.4-1 libsoup2.4-1 libsoxr0 libspandsp2 libspeex1 libsrtp0
  libssh-gcrypt-4 libswresample-ffmpeg1 libswscale-ffmpeg3 libthai-data
  libthai0 libtheora0 libtwolame0 libtxc-dxtn-s2tc0 libva1 libvdpau1
  libvisual-0.4-0 libvo-aacenc0 libvo-amrwbenc0 libvorbis0a libvorbisenc2
  libvpx3 libwavpack1 libwayland-client0 libwayland-cursor0
  libwayland-egl1-mesa libwayland-server0 libwildmidi-config libwildmidi1
  libx11-xcb1 libx264-148 libx265-79 libxcb-dri2-0 libxcb-dri3-0 libxcb-glx0
  libxcb-present0 libxcb-render0 libxcb-shm0 libxcb-sync1 libxcb-xfixes0
  libxcomposite1 libxcursor1 libxdamage1 libxfixes3 libxi6 libxinerama1
  libxkbcommon0 libxpm4 libxrandr2 libxrender1 libxshmfence1 libxtst6
  libxvidcore4 libxxf86vm1 libzbar0 libzvbi-common libzvbi0 mesa-vdpau-drivers
  policykit-1 ubuntu-mono va-driver-all vdpau-driver-all vdpau-va-driver
  x11-common
0 upgraded, 210 newly installed, 0 to remove and 0 not upgraded.
Need to get 91.6 MB of archives.
After this operation, 309 MB of additional disk space will be used.
Get:1 http://ports.ubuntu.com xenial/main armhf fonts-dejavu-core all 2.35-1 [1039 kB]
Get:2 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libavutil-ffmpeg54 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [195 kB]
Get:3 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libswresample-ffmpeg1 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [52.1 kB]
Get:4 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libavcodec-ffmpeg56 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [3943 kB]
Get:5 http://ports.ubuntu.com xenial-updates/main armhf fontconfig-config all 2.11.94-0ubuntu1.1 [49.9 kB]
Get:6 http://ports.ubuntu.com xenial-updates/main armhf libfontconfig1 armhf 2.11.94-0ubuntu1.1 [115 kB]
Get:7 http://ports.ubuntu.com xenial-updates/main armhf fontconfig armhf 2.11.94-0ubuntu1.1 [177 kB]
Get:8 http://ports.ubuntu.com xenial/main armhf libasyncns0 armhf 0.8-5build1 [11.0 kB]
Get:9 http://ports.ubuntu.com xenial/main armhf libcdparanoia0 armhf 3.10.2+debian-11 [45.2 kB]
Get:10 http://ports.ubuntu.com xenial/main armhf libexif12 armhf 0.6.21-2 [66.4 kB]
Get:11 http://ports.ubuntu.com xenial/universe armhf libfaad2 armhf 2.8.0~cvs20150510-1 [151 kB]
Get:12 http://ports.ubuntu.com xenial/universe armhf libgsm1 armhf 1.0.13-4 [25.0 kB]
Get:13 http://ports.ubuntu.com xenial/main armhf libieee1284-3 armhf 0.2.11-12 [19.1 kB]
Get:14 http://ports.ubuntu.com xenial/main armhf libogg0 armhf 1.3.2-1 [14.6 kB]
Get:15 http://ports.ubuntu.com xenial/main armhf libproxy1v5 armhf 0.4.11-5ubuntu1 [41.6 kB]
Get:16 http://ports.ubuntu.com xenial-updates/main armhf glib-networking-common all 2.48.2-1~ubuntu16.04.1 [10.9 kB]
Get:17 http://ports.ubuntu.com xenial-updates/main armhf glib-networking-services armhf 2.48.2-1~ubuntu16.04.1 [15.6 kB]
Get:18 http://ports.ubuntu.com xenial/main armhf gsettings-desktop-schemas all 3.18.1-1ubuntu1 [25.9 kB]
Get:19 http://ports.ubuntu.com xenial-updates/main armhf glib-networking armhf 2.48.2-1~ubuntu16.04.1 [36.2 kB]
Get:20 http://ports.ubuntu.com xenial-updates/main armhf libsoup2.4-1 armhf 2.52.2-1ubuntu0.1 [231 kB]
Get:21 http://ports.ubuntu.com xenial-updates/main armhf libsoup-gnome2.4-1 armhf 2.52.2-1ubuntu0.1 [4580 B]
Get:22 http://ports.ubuntu.com xenial/main armhf librest-0.7-0 armhf 0.7.93-1 [27.2 kB]
Get:23 http://ports.ubuntu.com xenial/main armhf libsane-common all 1.0.25+git20150528-1ubuntu2 [710 kB]
Get:24 http://ports.ubuntu.com xenial/main armhf liborc-0.4-0 armhf 1:0.4.25-1 [119 kB]
Get:25 http://ports.ubuntu.com xenial/universe armhf libschroedinger-1.0-0 armhf 1.0.11-2.1build1 [231 kB]
Get:26 http://ports.ubuntu.com xenial/universe armhf libwildmidi-config all 0.3.8-2 [7378 B]
Get:27 http://ports.ubuntu.com xenial/universe armhf libwildmidi1 armhf 0.3.8-2 [36.7 kB]
Get:28 http://ports.ubuntu.com xenial/main armhf libxcomposite1 armhf 1:0.4.4-1 [7080 B]
Get:29 http://ports.ubuntu.com xenial/main armhf libxfixes3 armhf 1:5.0.1-2 [9820 B]
Get:30 http://ports.ubuntu.com xenial/main armhf libxrender1 armhf 1:0.9.9-0ubuntu1 [15.7 kB]
Get:31 http://ports.ubuntu.com xenial/main armhf libxcursor1 armhf 1:1.1.14-1 [18.8 kB]
Get:32 http://ports.ubuntu.com xenial/main armhf libxdamage1 armhf 1:1.1.4-2 [6490 B]
Get:33 http://ports.ubuntu.com xenial/main armhf libxinerama1 armhf 2:1.1.3-1 [7278 B]
Get:34 http://ports.ubuntu.com xenial/main armhf libxpm4 armhf 1:3.5.11-1 [28.6 kB]
Get:35 http://ports.ubuntu.com xenial/main armhf libxshmfence1 armhf 1.2-1 [4848 B]
Get:36 http://ports.ubuntu.com xenial/main armhf x11-common all 1:7.7+13ubuntu3 [22.4 kB]
Get:37 http://ports.ubuntu.com xenial/main armhf libxtst6 armhf 2:1.2.2-1 [12.0 kB]
Get:38 http://ports.ubuntu.com xenial/main armhf libxxf86vm1 armhf 1:1.1.4-1 [9770 B]
Get:39 http://ports.ubuntu.com xenial/universe armhf libdca0 armhf 0.0.5-7build1 [88.0 kB]
Get:40 http://ports.ubuntu.com xenial/universe armhf libopenal-data all 1:1.16.0-3 [101 kB]
Get:41 http://ports.ubuntu.com xenial/universe armhf libopenal1 armhf 1:1.16.0-3 [142 kB]
Get:42 http://ports.ubuntu.com xenial/main armhf libtxc-dxtn-s2tc0 armhf 0~git20131104-1.1 [53.8 kB]
Get:43 http://ports.ubuntu.com xenial/universe armhf libvo-aacenc0 armhf 0.1.3-1 [64.5 kB]
Get:44 http://ports.ubuntu.com xenial/universe armhf libvo-amrwbenc0 armhf 0.1.3-1 [60.5 kB]
Get:45 http://ports.ubuntu.com xenial/main armhf acl armhf 2.2.52-3 [35.0 kB]
Get:46 http://ports.ubuntu.com xenial/main armhf hicolor-icon-theme all 0.15-0ubuntu1 [7750 B]
Get:47 http://ports.ubuntu.com xenial/main armhf libpixman-1-0 armhf 0.33.6-1 [158 kB]
Get:48 http://ports.ubuntu.com xenial/main armhf libxcb-render0 armhf 1.11.1-1ubuntu1 [10.9 kB]
Get:49 http://ports.ubuntu.com xenial/main armhf libxcb-shm0 armhf 1.11.1-1ubuntu1 [5398 B]
Get:50 http://ports.ubuntu.com xenial/main armhf libcairo2 armhf 1.14.6-1 [489 kB]
Get:51 http://ports.ubuntu.com xenial-updates/main armhf libgtk-3-common all 3.18.9-1ubuntu3.1 [206 kB]
Get:52 http://ports.ubuntu.com xenial/main armhf libatk1.0-data all 2.18.0-1 [17.1 kB]
Get:53 http://ports.ubuntu.com xenial/main armhf libatk1.0-0 armhf 2.18.0-1 [49.9 kB]
Get:54 http://ports.ubuntu.com xenial/main armhf libatspi2.0-0 armhf 2.18.3-4ubuntu1 [48.5 kB]
Get:55 http://ports.ubuntu.com xenial/main armhf libatk-bridge2.0-0 armhf 2.18.1-2ubuntu1 [44.6 kB]
Get:56 http://ports.ubuntu.com xenial/main armhf libcairo-gobject2 armhf 1.14.6-1 [16.2 kB]
Get:57 http://ports.ubuntu.com xenial/main armhf libcolord2 armhf 1.2.12-1ubuntu1 [94.4 kB]
Get:58 http://ports.ubuntu.com xenial/main armhf libavahi-common-data armhf 0.6.32~rc+dfsg-1ubuntu2 [21.9 kB]
Get:59 http://ports.ubuntu.com xenial/main armhf libavahi-common3 armhf 0.6.32~rc+dfsg-1ubuntu2 [18.5 kB]
Get:60 http://ports.ubuntu.com xenial/main armhf libavahi-client3 armhf 0.6.32~rc+dfsg-1ubuntu2 [21.7 kB]
Get:61 http://ports.ubuntu.com xenial/main armhf libcups2 armhf 2.1.3-4 [169 kB]
Get:62 http://ports.ubuntu.com xenial/main armhf libepoxy0 armhf 1.3.1-1 [158 kB]
Get:63 http://ports.ubuntu.com xenial-updates/main armhf libgdk-pixbuf2.0-common all 2.32.2-1ubuntu1.2 [10.2 kB]
Get:64 http://ports.ubuntu.com xenial-updates/main armhf libgdk-pixbuf2.0-0 armhf 2.32.2-1ubuntu1.2 [143 kB]
Get:65 http://ports.ubuntu.com xenial/main armhf libjson-glib-1.0-common all 1.1.2-0ubuntu1 [6172 B]
Get:66 http://ports.ubuntu.com xenial/main armhf libjson-glib-1.0-0 armhf 1.1.2-0ubuntu1 [53.3 kB]
Get:67 http://ports.ubuntu.com xenial-updates/main armhf libboost-system1.58.0 armhf 1.58.0+dfsg-5ubuntu3.1 [8848 B]
Get:68 http://ports.ubuntu.com xenial-updates/main armhf libboost-filesystem1.58.0 armhf 1.58.0+dfsg-5ubuntu3.1 [34.4 kB]
Get:69 http://ports.ubuntu.com xenial/main armhf libmircommon5 armhf 0.21.0+16.04.20160330-0ubuntu1 [64.5 kB]
Get:70 http://ports.ubuntu.com xenial/main armhf libprotobuf-lite9v5 armhf 2.6.1-1.3 [52.0 kB]
Get:71 http://ports.ubuntu.com xenial/main armhf libmirprotobuf3 armhf 0.21.0+16.04.20160330-0ubuntu1 [83.9 kB]
Get:72 http://ports.ubuntu.com xenial/main armhf libxkbcommon0 armhf 0.5.0-1ubuntu2 [86.9 kB]
Get:73 http://ports.ubuntu.com xenial/main armhf libmirclient9 armhf 0.21.0+16.04.20160330-0ubuntu1 [134 kB]
Get:74 http://ports.ubuntu.com xenial/main armhf libthai-data all 0.1.24-2 [131 kB]
Get:75 http://ports.ubuntu.com xenial/main armhf libdatrie1 armhf 0.2.10-2 [13.9 kB]
Get:76 http://ports.ubuntu.com xenial/main armhf libthai0 armhf 0.1.24-2 [14.2 kB]
Get:77 http://ports.ubuntu.com xenial/main armhf libpango-1.0-0 armhf 1.38.1-1 [132 kB]
Get:78 http://ports.ubuntu.com xenial/main armhf libgraphite2-3 armhf 1.3.6-1ubuntu1 [56.5 kB]
Get:79 http://ports.ubuntu.com xenial-updates/main armhf libharfbuzz0b armhf 1.0.1-1ubuntu0.1 [122 kB]
Get:80 http://ports.ubuntu.com xenial/main armhf libpangoft2-1.0-0 armhf 1.38.1-1 [28.7 kB]
Get:81 http://ports.ubuntu.com xenial/main armhf libpangocairo-1.0-0 armhf 1.38.1-1 [17.5 kB]
Get:82 http://ports.ubuntu.com xenial/main armhf libwayland-client0 armhf 1.9.0-1 [17.0 kB]
Get:83 http://ports.ubuntu.com xenial/main armhf libwayland-cursor0 armhf 1.9.0-1 [8908 B]
Get:84 http://ports.ubuntu.com xenial/main armhf libwayland-server0 armhf 1.9.0-1 [21.1 kB]
Get:85 http://ports.ubuntu.com xenial-updates/main armhf libgbm1 armhf 11.2.0-1ubuntu2.2 [21.1 kB]
Get:86 http://ports.ubuntu.com xenial/main armhf libx11-xcb1 armhf 2:1.6.3-1ubuntu2 [8868 B]
Get:87 http://ports.ubuntu.com xenial/main armhf libxcb-dri2-0 armhf 1.11.1-1ubuntu1 [6640 B]
Get:88 http://ports.ubuntu.com xenial/main armhf libxcb-dri3-0 armhf 1.11.1-1ubuntu1 [4996 B]
Get:89 http://ports.ubuntu.com xenial/main armhf libxcb-present0 armhf 1.11.1-1ubuntu1 [5222 B]
Get:90 http://ports.ubuntu.com xenial/main armhf libxcb-sync1 armhf 1.11.1-1ubuntu1 [7864 B]
Get:91 http://ports.ubuntu.com xenial/main armhf libxcb-xfixes0 armhf 1.11.1-1ubuntu1 [8714 B]
Get:92 http://ports.ubuntu.com xenial-updates/main armhf libdrm-amdgpu1 armhf 2.4.67-1ubuntu0.16.04.2 [15.4 kB]
Get:93 http://ports.ubuntu.com xenial-updates/main armhf libdrm-freedreno1 armhf 2.4.67-1ubuntu0.16.04.2 [13.7 kB]
Get:94 http://ports.ubuntu.com xenial-updates/main armhf libdrm-nouveau2 armhf 2.4.67-1ubuntu0.16.04.2 [14.8 kB]
Get:95 http://ports.ubuntu.com xenial-updates/main armhf libdrm-radeon1 armhf 2.4.67-1ubuntu0.16.04.2 [19.3 kB]
Get:96 http://ports.ubuntu.com xenial-updates/main armhf libllvm3.8 armhf 1:3.8-2ubuntu4 [9566 kB]
Get:97 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libavformat-ffmpeg56 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [764 kB]
Get:98 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libswscale-ffmpeg3 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [129 kB]
Get:99 http://ports.ubuntu.com xenial-updates/main armhf libgl1-mesa-dri armhf 11.2.0-1ubuntu2.2 [3134 kB]
Get:100 http://ports.ubuntu.com xenial-updates/main armhf libegl1-mesa armhf 11.2.0-1ubuntu2.2 [59.3 kB]
Get:101 http://ports.ubuntu.com xenial-updates/main armhf libwayland-egl1-mesa armhf 11.2.0-1ubuntu2.2 [5664 B]
Get:102 http://ports.ubuntu.com xenial/main armhf libxi6 armhf 2:1.7.6-1 [24.5 kB]
Get:103 http://ports.ubuntu.com xenial/main armhf libxrandr2 armhf 2:1.5.0-1 [14.9 kB]
Get:104 http://ports.ubuntu.com xenial-updates/main armhf libgtk-3-0 armhf 3.18.9-1ubuntu3.1 [2012 kB]
Get:105 http://ports.ubuntu.com xenial-updates/main armhf libgtk-3-bin armhf 3.18.9-1ubuntu3.1 [51.3 kB]
Get:106 http://ports.ubuntu.com xenial/main armhf libcroco3 armhf 0.6.11-1 [70.0 kB]
Err:106 http://ports.ubuntu.com xenial/main armhf libcroco3 armhf 0.6.11-1
  Hash Sum mismatch
Get:107 http://ports.ubuntu.com xenial/main armhf librsvg2-2 armhf 2.40.13-3 [80.3 kB]
Get:108 http://ports.ubuntu.com xenial/main armhf librsvg2-common armhf 2.40.13-3 [4642 B]
Get:109 http://ports.ubuntu.com xenial/main armhf humanity-icon-theme all 0.6.10 [1331 kB]
Get:110 http://ports.ubuntu.com xenial-updates/main armhf ubuntu-mono all 14.04+16.04.20160804-0ubuntu1 [178 kB]
Get:111 http://ports.ubuntu.com xenial-updates/main armhf adwaita-icon-theme all 3.18.0-2ubuntu3.1 [3359 kB]
Get:112 http://ports.ubuntu.com xenial/main armhf at-spi2-core armhf 2.18.3-4ubuntu1 [40.3 kB]
Get:113 http://ports.ubuntu.com xenial/main armhf libgusb2 armhf 0.2.9-0ubuntu1 [16.8 kB]
Get:114 http://ports.ubuntu.com xenial/main armhf libcolorhug2 armhf 1.2.12-1ubuntu1 [29.8 kB]
Get:115 http://ports.ubuntu.com xenial/main armhf libgudev-1.0-0 armhf 1:230-2 [11.3 kB]
Get:116 http://ports.ubuntu.com xenial/main armhf libvpx3 armhf 1.5.0-2ubuntu1 [951 kB]
Get:117 http://ports.ubuntu.com xenial-updates/main armhf libgd3 armhf 2.1.1-4ubuntu0.16.04.3 [106 kB]
Get:118 http://ports.ubuntu.com xenial/main armhf libgphoto2-port12 armhf 2.5.9-3 [44.5 kB]
Get:119 http://ports.ubuntu.com xenial/main armhf libgphoto2-6 armhf 2.5.9-3 [722 kB]
Get:120 http://ports.ubuntu.com xenial/main armhf libsane armhf 1.0.25+git20150528-1ubuntu2 [1849 kB]
Get:121 http://ports.ubuntu.com xenial/main armhf libpolkit-agent-1-0 armhf 0.105-14.1 [12.7 kB]
Get:122 http://ports.ubuntu.com xenial/main armhf libpolkit-backend-1-0 armhf 0.105-14.1 [31.0 kB]
Get:123 http://ports.ubuntu.com xenial/main armhf policykit-1 armhf 0.105-14.1 [51.5 kB]
Get:124 http://ports.ubuntu.com xenial/main armhf colord-data all 1.2.12-1ubuntu1 [111 kB]
Get:125 http://ports.ubuntu.com xenial/main armhf colord armhf 1.2.12-1ubuntu1 [170 kB]
Get:126 http://ports.ubuntu.com xenial/universe armhf freepats all 20060219-1 [29.0 MB]
Get:127 http://ports.ubuntu.com xenial-updates/main armhf libgstreamer-plugins-base1.0-0 armhf 1.8.2-1ubuntu0.1 [535 kB]
Get:128 http://ports.ubuntu.com xenial/main armhf libopus0 armhf 1.1.2-1ubuntu1 [143 kB]
Get:129 http://ports.ubuntu.com xenial/main armhf libtheora0 armhf 1.1.1+dfsg.1-8 [140 kB]
Get:130 http://ports.ubuntu.com xenial/main armhf libvisual-0.4-0 armhf 0.4.0-8 [87.0 kB]
Get:131 http://ports.ubuntu.com xenial/main armhf libvorbis0a armhf 1.3.5-3 [76.5 kB]
Get:132 http://ports.ubuntu.com xenial/main armhf libvorbisenc2 armhf 1.3.5-3 [64.3 kB]
Get:133 http://ports.ubuntu.com xenial-updates/main armhf gstreamer1.0-plugins-base armhf 1.8.2-1ubuntu0.1 [464 kB]
Get:134 http://ports.ubuntu.com xenial/universe armhf libaacs0 armhf 0.8.1-1 [43.3 kB]
Get:135 http://ports.ubuntu.com xenial/universe armhf libmp3lame0 armhf 3.99.5+repack1-9build1 [113 kB]
Get:136 http://ports.ubuntu.com xenial/universe armhf libopenjpeg5 armhf 1:1.5.2-3.1 [89.4 kB]
Get:137 http://ports.ubuntu.com xenial/universe armhf libshine3 armhf 3.1.0-4 [23.4 kB]
Get:138 http://ports.ubuntu.com xenial/main armhf libsnappy1v5 armhf 1.1.3-2 [14.5 kB]
Get:139 http://ports.ubuntu.com xenial/main armhf libspeex1 armhf 1.2~rc1.2-1ubuntu1 [43.6 kB]
Get:140 http://ports.ubuntu.com xenial/universe armhf libsoxr0 armhf 0.1.2-1 [53.4 kB]
Get:141 http://ports.ubuntu.com xenial/universe armhf libtwolame0 armhf 0.3.13-1.2 [45.5 kB]
Get:142 http://ports.ubuntu.com xenial/universe armhf libva1 armhf 1.7.0-1 [40.8 kB]
Get:143 http://ports.ubuntu.com xenial/main armhf libwavpack1 armhf 4.75.2-2 [61.8 kB]
Get:144 http://ports.ubuntu.com xenial/universe armhf libx264-148 armhf 2:0.148.2643+git5c65704-1 [563 kB]
Get:145 http://ports.ubuntu.com xenial/universe armhf libx265-79 armhf 1.9-3 [446 kB]
Get:146 http://ports.ubuntu.com xenial/universe armhf libxvidcore4 armhf 2:1.3.4-1 [171 kB]
Get:147 http://ports.ubuntu.com xenial/universe armhf libzvbi-common all 0.2.35-10 [32.5 kB]
Get:148 http://ports.ubuntu.com xenial/universe armhf libzvbi0 armhf 0.2.35-10 [208 kB]
Get:149 http://ports.ubuntu.com xenial/universe armhf libbluray1 armhf 1:0.9.2-2 [115 kB]
Get:150 http://ports.ubuntu.com xenial/universe armhf libgme0 armhf 0.6.0-3 [107 kB]
Get:151 http://ports.ubuntu.com xenial/universe armhf libmodplug1 armhf 1:0.8.8.5-2 [138 kB]
Get:152 http://ports.ubuntu.com xenial/main armhf libssh-gcrypt-4 armhf 0.6.3-4.3 [96.9 kB]
Get:153 http://ports.ubuntu.com xenial/universe armhf libbdplus0 armhf 0.1.2-1 [44.6 kB]
Get:154 http://ports.ubuntu.com xenial/universe armhf libde265-0 armhf 1.0.2-2 [195 kB]
Get:155 http://ports.ubuntu.com xenial/universe armhf libdvdread4 armhf 5.0.3-1 [46.4 kB]
Get:156 http://ports.ubuntu.com xenial/universe armhf libdvdnav4 armhf 5.0.3-1 [33.1 kB]
Get:157 http://ports.ubuntu.com xenial/main armhf libflac8 armhf 1.3.1-4 [143 kB]
Get:158 http://ports.ubuntu.com xenial/main armhf libjack-jackd2-0 armhf 1.9.10+20150825git1ed50c92~dfsg-1ubuntu1 [120 kB]
Get:159 http://ports.ubuntu.com xenial/main armhf libsndfile1 armhf 1.0.25-10 [131 kB]
Get:160 http://ports.ubuntu.com xenial/main armhf libpulse0 armhf 1:8.0-0ubuntu3 [215 kB]
Get:161 http://ports.ubuntu.com xenial/universe armhf libfluidsynth1 armhf 1.1.6-3 [109 kB]
Get:162 http://ports.ubuntu.com xenial-updates/main armhf libglapi-mesa armhf 11.2.0-1ubuntu2.2 [35.4 kB]
Get:163 http://ports.ubuntu.com xenial/main armhf libxcb-glx0 armhf 1.11.1-1ubuntu1 [19.2 kB]
Get:164 http://ports.ubuntu.com xenial-updates/main armhf libgl1-mesa-glx armhf 11.2.0-1ubuntu2.2 [113 kB]
Get:165 http://ports.ubuntu.com xenial/main armhf libgphoto2-l10n all 2.5.9-3 [11.1 kB]
Get:166 http://ports.ubuntu.com xenial/main armhf libgtk2.0-common all 2.24.30-1ubuntu1 [123 kB]
Get:167 http://ports.ubuntu.com xenial/main armhf libgtk2.0-0 armhf 2.24.30-1ubuntu1 [1521 kB]
Get:168 http://ports.ubuntu.com xenial/main armhf libgtk2.0-bin armhf 2.24.30-1ubuntu1 [9800 B]
Get:169 http://ports.ubuntu.com xenial/main armhf libilmbase12 armhf 2.2.0-11ubuntu2 [64.6 kB]
Get:170 http://ports.ubuntu.com xenial/main armhf libjasper1 armhf 1.900.1-debian1-2.4ubuntu1 [110 kB]
Get:171 http://ports.ubuntu.com xenial/universe armhf libkate1 armhf 0.4.1-7 [31.4 kB]
Get:172 http://ports.ubuntu.com xenial/universe armhf libmimic0 armhf 1.0.4-2.3 [13.4 kB]
Get:173 http://ports.ubuntu.com xenial/universe armhf libmjpegutils-2.1-0 armhf 1:2.1.0+debian-4 [21.8 kB]
Get:174 http://ports.ubuntu.com xenial/universe armhf libmms0 armhf 0.6.4-1 [27.0 kB]
Get:175 http://ports.ubuntu.com xenial/universe armhf libmpeg2encpp-2.1-0 armhf 1:2.1.0+debian-4 [62.6 kB]
Get:176 http://ports.ubuntu.com xenial/universe armhf libmplex2-2.1-0 armhf 1:2.1.0+debian-4 [40.3 kB]
Get:177 http://ports.ubuntu.com xenial/universe armhf libofa0 armhf 0.9.3-10ubuntu1 [45.8 kB]
Get:178 http://ports.ubuntu.com xenial/universe armhf libopencv-core2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [589 kB]
Get:179 http://ports.ubuntu.com xenial/universe armhf libopencv-flann2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [90.5 kB]
Get:180 http://ports.ubuntu.com xenial/universe armhf libopencv-imgproc2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [525 kB]
Get:181 http://ports.ubuntu.com xenial/universe armhf libopencv-features2d2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [189 kB]
Get:182 http://ports.ubuntu.com xenial/universe armhf libopencv-calib3d2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [184 kB]
Get:183 http://ports.ubuntu.com xenial/main armhf libraw1394-11 armhf 2.1.1-2 [27.6 kB]
Get:184 http://ports.ubuntu.com xenial/universe armhf libdc1394-22 armhf 2.2.4-1 [71.5 kB]
Get:185 http://ports.ubuntu.com xenial/main armhf libopenexr22 armhf 2.2.0-10ubuntu2 [550 kB]
Get:186 http://ports.ubuntu.com xenial/universe armhf libopencv-highgui2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [86.4 kB]
Get:187 http://ports.ubuntu.com xenial/universe armhf libopencv-ml2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [173 kB]
Get:188 http://ports.ubuntu.com xenial/universe armhf libopencv-objdetect2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [162 kB]
Get:189 http://ports.ubuntu.com xenial/universe armhf libopencv-video2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [106 kB]
Get:190 http://ports.ubuntu.com xenial/universe armhf libopencv-contrib2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [260 kB]
Get:191 http://ports.ubuntu.com xenial/universe armhf libopencv-legacy2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [357 kB]
Get:192 http://ports.ubuntu.com xenial/universe armhf libsoundtouch1 armhf 1.9.2-2 [34.7 kB]
Get:193 http://ports.ubuntu.com xenial/universe armhf libspandsp2 armhf 0.0.6-2.1 [238 kB]
Get:194 http://ports.ubuntu.com xenial/universe armhf libsrtp0 armhf 1.4.5~20130609~dfsg-1.1ubuntu1 [49.4 kB]
Get:195 http://ports.ubuntu.com xenial/main armhf libvdpau1 armhf 1.1.1-3ubuntu1 [23.3 kB]
Get:196 http://ports.ubuntu.com xenial/universe armhf libzbar0 armhf 0.10+doc-10ubuntu1 [65.7 kB]
Get:197 http://ports.ubuntu.com xenial-updates/main armhf mesa-vdpau-drivers armhf 11.2.0-1ubuntu2.2 [1324 kB]
Get:198 http://ports.ubuntu.com xenial/universe armhf vdpau-va-driver armhf 0.7.4-5 [35.0 kB]
Get:199 http://ports.ubuntu.com xenial/universe armhf va-driver-all armhf 1.7.0-1 [4600 B]
Get:200 http://ports.ubuntu.com xenial/main armhf vdpau-driver-all armhf 1.1.1-3ubuntu1 [4662 B]
Get:201 http://ports.ubuntu.com xenial/universe armhf libass5 armhf 0.13.1-1 [67.1 kB]
Get:202 http://ports.ubuntu.com xenial/universe armhf libbs2b0 armhf 3.1.0+dfsg-2.2 [9544 B]
Get:203 http://ports.ubuntu.com xenial/universe armhf libchromaprint0 armhf 1.3-1 [23.9 kB]
Get:204 http://ports.ubuntu.com xenial/universe armhf libflite1 armhf 2.0.0-release-1 [12.5 MB]
Get:205 http://ports.ubuntu.com xenial-updates/universe armhf libgstreamer-plugins-bad1.0-0 armhf 1.8.2-1ubuntu0.1 [368 kB]
Get:206 http://ports.ubuntu.com xenial-updates/main armhf libgstreamer-plugins-good1.0-0 armhf 1.8.2-1ubuntu0.1 [30.4 kB]
Get:207 http://ports.ubuntu.com xenial/main armhf libsbc1 armhf 1.3-1 [30.1 kB]
Get:208 http://ports.ubuntu.com xenial-updates/universe armhf gstreamer1.0-plugins-bad-videoparsers armhf 1.8.2-1ubuntu0.1 [78.6 kB]
Get:209 http://ports.ubuntu.com xenial-updates/universe armhf gstreamer1.0-plugins-bad-faad armhf 1.8.2-1ubuntu0.1 [20.9 kB]
Get:210 http://ports.ubuntu.com xenial-updates/universe armhf gstreamer1.0-plugins-bad armhf 1.8.2-1ubuntu0.1 [1255 kB]
Fetched 91.6 MB in 16min 53s (90.4 kB/s)
E: Failed to fetch http://ports.ubuntu.com/pool/main/libc/libcroco/libcroco3_0.6.11-1_armhf.deb  Hash Sum mismatch

E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
Error: /Stage[main]/Maverick_vision/Package[gstreamer1.0-plugins-bad]/ensure: change from purged to present failed: Execution of '/usr/bin/apt-get -q -y -o DPkg::Options::=--force-confold install gstreamer1.0-plugins-bad' returned 100: Reading package lists...
Building dependency tree...
Reading state information...
The following additional packages will be installed:
  acl adwaita-icon-theme at-spi2-core colord colord-data fontconfig
  fontconfig-config fonts-dejavu-core freepats glib-networking
  glib-networking-common glib-networking-services gsettings-desktop-schemas
  gstreamer1.0-plugins-bad-faad gstreamer1.0-plugins-bad-videoparsers
  gstreamer1.0-plugins-base hicolor-icon-theme humanity-icon-theme libaacs0
  libass5 libasyncns0 libatk-bridge2.0-0 libatk1.0-0 libatk1.0-data
  libatspi2.0-0 libavahi-client3 libavahi-common-data libavahi-common3
  libavcodec-ffmpeg56 libavformat-ffmpeg56 libavutil-ffmpeg54 libbdplus0
  libbluray1 libboost-filesystem1.58.0 libboost-system1.58.0 libbs2b0
  libcairo-gobject2 libcairo2 libcdparanoia0 libchromaprint0 libcolord2
  libcolorhug2 libcroco3 libcups2 libdatrie1 libdc1394-22 libdca0 libde265-0
  libdrm-amdgpu1 libdrm-freedreno1 libdrm-nouveau2 libdrm-radeon1 libdvdnav4
  libdvdread4 libegl1-mesa libepoxy0 libexif12 libfaad2 libflac8 libflite1
  libfluidsynth1 libfontconfig1 libgbm1 libgd3 libgdk-pixbuf2.0-0
  libgdk-pixbuf2.0-common libgl1-mesa-dri libgl1-mesa-glx libglapi-mesa
  libgme0 libgphoto2-6 libgphoto2-l10n libgphoto2-port12 libgraphite2-3
  libgsm1 libgstreamer-plugins-bad1.0-0 libgstreamer-plugins-base1.0-0
  libgstreamer-plugins-good1.0-0 libgtk-3-0 libgtk-3-bin libgtk-3-common
  libgtk2.0-0 libgtk2.0-bin libgtk2.0-common libgudev-1.0-0 libgusb2
  libharfbuzz0b libieee1284-3 libilmbase12 libjack-jackd2-0 libjasper1
  libjson-glib-1.0-0 libjson-glib-1.0-common libkate1 libllvm3.8 libmimic0
  libmirclient9 libmircommon5 libmirprotobuf3 libmjpegutils-2.1-0 libmms0
  libmodplug1 libmp3lame0 libmpeg2encpp-2.1-0 libmplex2-2.1-0 libofa0 libogg0
  libopenal-data libopenal1 libopencv-calib3d2.4v5 libopencv-contrib2.4v5
  libopencv-core2.4v5 libopencv-features2d2.4v5 libopencv-flann2.4v5
  libopencv-highgui2.4v5 libopencv-imgproc2.4v5 libopencv-legacy2.4v5
  libopencv-ml2.4v5 libopencv-objdetect2.4v5 libopencv-video2.4v5 libopenexr22
  libopenjpeg5 libopus0 liborc-0.4-0 libpango-1.0-0 libpangocairo-1.0-0
  libpangoft2-1.0-0 libpixman-1-0 libpolkit-agent-1-0 libpolkit-backend-1-0
  libprotobuf-lite9v5 libproxy1v5 libpulse0 libraw1394-11 librest-0.7-0
  librsvg2-2 librsvg2-common libsane libsane-common libsbc1
  libschroedinger-1.0-0 libshine3 libsnappy1v5 libsndfile1 libsoundtouch1
  libsoup-gnome2.4-1 libsoup2.4-1 libsoxr0 libspandsp2 libspeex1 libsrtp0
  libssh-gcrypt-4 libswresample-ffmpeg1 libswscale-ffmpeg3 libthai-data
  libthai0 libtheora0 libtwolame0 libtxc-dxtn-s2tc0 libva1 libvdpau1
  libvisual-0.4-0 libvo-aacenc0 libvo-amrwbenc0 libvorbis0a libvorbisenc2
  libvpx3 libwavpack1 libwayland-client0 libwayland-cursor0
  libwayland-egl1-mesa libwayland-server0 libwildmidi-config libwildmidi1
  libx11-xcb1 libx264-148 libx265-79 libxcb-dri2-0 libxcb-dri3-0 libxcb-glx0
  libxcb-present0 libxcb-render0 libxcb-shm0 libxcb-sync1 libxcb-xfixes0
  libxcomposite1 libxcursor1 libxdamage1 libxfixes3 libxi6 libxinerama1
  libxkbcommon0 libxpm4 libxrandr2 libxrender1 libxshmfence1 libxtst6
  libxvidcore4 libxxf86vm1 libzbar0 libzvbi-common libzvbi0 mesa-vdpau-drivers
  policykit-1 ubuntu-mono va-driver-all vdpau-driver-all vdpau-va-driver
  x11-common
Suggested packages:
  colord-sensor-argyll frei0r-plugins gvfs libbluray-bdj libchromaprint-tools
  python-acoustid cups-common libdvdcss2 alsa-base libgd-tools gphoto2
  libvisual-0.4-plugins jackd2 libjasper-runtime libportaudio2 opus-tools
  pulseaudio libraw1394-doc librsvg2-bin avahi-daemon hplip libsane-extras
  sane-utils speex srtp-utils libvdpau-va-gl1
The following NEW packages will be installed:
  acl adwaita-icon-theme at-spi2-core colord colord-data fontconfig
  fontconfig-config fonts-dejavu-core freepats glib-networking
  glib-networking-common glib-networking-services gsettings-desktop-schemas
  gstreamer1.0-plugins-bad gstreamer1.0-plugins-bad-faad
  gstreamer1.0-plugins-bad-videoparsers gstreamer1.0-plugins-base
  hicolor-icon-theme humanity-icon-theme libaacs0 libass5 libasyncns0
  libatk-bridge2.0-0 libatk1.0-0 libatk1.0-data libatspi2.0-0 libavahi-client3
  libavahi-common-data libavahi-common3 libavcodec-ffmpeg56
  libavformat-ffmpeg56 libavutil-ffmpeg54 libbdplus0 libbluray1
  libboost-filesystem1.58.0 libboost-system1.58.0 libbs2b0 libcairo-gobject2
  libcairo2 libcdparanoia0 libchromaprint0 libcolord2 libcolorhug2 libcroco3
  libcups2 libdatrie1 libdc1394-22 libdca0 libde265-0 libdrm-amdgpu1
  libdrm-freedreno1 libdrm-nouveau2 libdrm-radeon1 libdvdnav4 libdvdread4
  libegl1-mesa libepoxy0 libexif12 libfaad2 libflac8 libflite1 libfluidsynth1
  libfontconfig1 libgbm1 libgd3 libgdk-pixbuf2.0-0 libgdk-pixbuf2.0-common
  libgl1-mesa-dri libgl1-mesa-glx libglapi-mesa libgme0 libgphoto2-6
  libgphoto2-l10n libgphoto2-port12 libgraphite2-3 libgsm1
  libgstreamer-plugins-bad1.0-0 libgstreamer-plugins-base1.0-0
  libgstreamer-plugins-good1.0-0 libgtk-3-0 libgtk-3-bin libgtk-3-common
  libgtk2.0-0 libgtk2.0-bin libgtk2.0-common libgudev-1.0-0 libgusb2
  libharfbuzz0b libieee1284-3 libilmbase12 libjack-jackd2-0 libjasper1
  libjson-glib-1.0-0 libjson-glib-1.0-common libkate1 libllvm3.8 libmimic0
  libmirclient9 libmircommon5 libmirprotobuf3 libmjpegutils-2.1-0 libmms0
  libmodplug1 libmp3lame0 libmpeg2encpp-2.1-0 libmplex2-2.1-0 libofa0 libogg0
  libopenal-data libopenal1 libopencv-calib3d2.4v5 libopencv-contrib2.4v5
  libopencv-core2.4v5 libopencv-features2d2.4v5 libopencv-flann2.4v5
  libopencv-highgui2.4v5 libopencv-imgproc2.4v5 libopencv-legacy2.4v5
  libopencv-ml2.4v5 libopencv-objdetect2.4v5 libopencv-video2.4v5 libopenexr22
  libopenjpeg5 libopus0 liborc-0.4-0 libpango-1.0-0 libpangocairo-1.0-0
  libpangoft2-1.0-0 libpixman-1-0 libpolkit-agent-1-0 libpolkit-backend-1-0
  libprotobuf-lite9v5 libproxy1v5 libpulse0 libraw1394-11 librest-0.7-0
  librsvg2-2 librsvg2-common libsane libsane-common libsbc1
  libschroedinger-1.0-0 libshine3 libsnappy1v5 libsndfile1 libsoundtouch1
  libsoup-gnome2.4-1 libsoup2.4-1 libsoxr0 libspandsp2 libspeex1 libsrtp0
  libssh-gcrypt-4 libswresample-ffmpeg1 libswscale-ffmpeg3 libthai-data
  libthai0 libtheora0 libtwolame0 libtxc-dxtn-s2tc0 libva1 libvdpau1
  libvisual-0.4-0 libvo-aacenc0 libvo-amrwbenc0 libvorbis0a libvorbisenc2
  libvpx3 libwavpack1 libwayland-client0 libwayland-cursor0
  libwayland-egl1-mesa libwayland-server0 libwildmidi-config libwildmidi1
  libx11-xcb1 libx264-148 libx265-79 libxcb-dri2-0 libxcb-dri3-0 libxcb-glx0
  libxcb-present0 libxcb-render0 libxcb-shm0 libxcb-sync1 libxcb-xfixes0
  libxcomposite1 libxcursor1 libxdamage1 libxfixes3 libxi6 libxinerama1
  libxkbcommon0 libxpm4 libxrandr2 libxrender1 libxshmfence1 libxtst6
  libxvidcore4 libxxf86vm1 libzbar0 libzvbi-common libzvbi0 mesa-vdpau-drivers
  policykit-1 ubuntu-mono va-driver-all vdpau-driver-all vdpau-va-driver
  x11-common
0 upgraded, 210 newly installed, 0 to remove and 0 not upgraded.
Need to get 91.6 MB of archives.
After this operation, 309 MB of additional disk space will be used.
Get:1 http://ports.ubuntu.com xenial/main armhf fonts-dejavu-core all 2.35-1 [1039 kB]
Get:2 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libavutil-ffmpeg54 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [195 kB]
Get:3 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libswresample-ffmpeg1 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [52.1 kB]
Get:4 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libavcodec-ffmpeg56 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [3943 kB]
Get:5 http://ports.ubuntu.com xenial-updates/main armhf fontconfig-config all 2.11.94-0ubuntu1.1 [49.9 kB]
Get:6 http://ports.ubuntu.com xenial-updates/main armhf libfontconfig1 armhf 2.11.94-0ubuntu1.1 [115 kB]
Get:7 http://ports.ubuntu.com xenial-updates/main armhf fontconfig armhf 2.11.94-0ubuntu1.1 [177 kB]
Get:8 http://ports.ubuntu.com xenial/main armhf libasyncns0 armhf 0.8-5build1 [11.0 kB]
Get:9 http://ports.ubuntu.com xenial/main armhf libcdparanoia0 armhf 3.10.2+debian-11 [45.2 kB]
Get:10 http://ports.ubuntu.com xenial/main armhf libexif12 armhf 0.6.21-2 [66.4 kB]
Get:11 http://ports.ubuntu.com xenial/universe armhf libfaad2 armhf 2.8.0~cvs20150510-1 [151 kB]
Get:12 http://ports.ubuntu.com xenial/universe armhf libgsm1 armhf 1.0.13-4 [25.0 kB]
Get:13 http://ports.ubuntu.com xenial/main armhf libieee1284-3 armhf 0.2.11-12 [19.1 kB]
Get:14 http://ports.ubuntu.com xenial/main armhf libogg0 armhf 1.3.2-1 [14.6 kB]
Get:15 http://ports.ubuntu.com xenial/main armhf libproxy1v5 armhf 0.4.11-5ubuntu1 [41.6 kB]
Get:16 http://ports.ubuntu.com xenial-updates/main armhf glib-networking-common all 2.48.2-1~ubuntu16.04.1 [10.9 kB]
Get:17 http://ports.ubuntu.com xenial-updates/main armhf glib-networking-services armhf 2.48.2-1~ubuntu16.04.1 [15.6 kB]
Get:18 http://ports.ubuntu.com xenial/main armhf gsettings-desktop-schemas all 3.18.1-1ubuntu1 [25.9 kB]
Get:19 http://ports.ubuntu.com xenial-updates/main armhf glib-networking armhf 2.48.2-1~ubuntu16.04.1 [36.2 kB]
Get:20 http://ports.ubuntu.com xenial-updates/main armhf libsoup2.4-1 armhf 2.52.2-1ubuntu0.1 [231 kB]
Get:21 http://ports.ubuntu.com xenial-updates/main armhf libsoup-gnome2.4-1 armhf 2.52.2-1ubuntu0.1 [4580 B]
Get:22 http://ports.ubuntu.com xenial/main armhf librest-0.7-0 armhf 0.7.93-1 [27.2 kB]
Get:23 http://ports.ubuntu.com xenial/main armhf libsane-common all 1.0.25+git20150528-1ubuntu2 [710 kB]
Get:24 http://ports.ubuntu.com xenial/main armhf liborc-0.4-0 armhf 1:0.4.25-1 [119 kB]
Get:25 http://ports.ubuntu.com xenial/universe armhf libschroedinger-1.0-0 armhf 1.0.11-2.1build1 [231 kB]
Get:26 http://ports.ubuntu.com xenial/universe armhf libwildmidi-config all 0.3.8-2 [7378 B]
Get:27 http://ports.ubuntu.com xenial/universe armhf libwildmidi1 armhf 0.3.8-2 [36.7 kB]
Get:28 http://ports.ubuntu.com xenial/main armhf libxcomposite1 armhf 1:0.4.4-1 [7080 B]
Get:29 http://ports.ubuntu.com xenial/main armhf libxfixes3 armhf 1:5.0.1-2 [9820 B]
Get:30 http://ports.ubuntu.com xenial/main armhf libxrender1 armhf 1:0.9.9-0ubuntu1 [15.7 kB]
Get:31 http://ports.ubuntu.com xenial/main armhf libxcursor1 armhf 1:1.1.14-1 [18.8 kB]
Get:32 http://ports.ubuntu.com xenial/main armhf libxdamage1 armhf 1:1.1.4-2 [6490 B]
Get:33 http://ports.ubuntu.com xenial/main armhf libxinerama1 armhf 2:1.1.3-1 [7278 B]
Get:34 http://ports.ubuntu.com xenial/main armhf libxpm4 armhf 1:3.5.11-1 [28.6 kB]
Get:35 http://ports.ubuntu.com xenial/main armhf libxshmfence1 armhf 1.2-1 [4848 B]
Get:36 http://ports.ubuntu.com xenial/main armhf x11-common all 1:7.7+13ubuntu3 [22.4 kB]
Get:37 http://ports.ubuntu.com xenial/main armhf libxtst6 armhf 2:1.2.2-1 [12.0 kB]
Get:38 http://ports.ubuntu.com xenial/main armhf libxxf86vm1 armhf 1:1.1.4-1 [9770 B]
Get:39 http://ports.ubuntu.com xenial/universe armhf libdca0 armhf 0.0.5-7build1 [88.0 kB]
Get:40 http://ports.ubuntu.com xenial/universe armhf libopenal-data all 1:1.16.0-3 [101 kB]
Get:41 http://ports.ubuntu.com xenial/universe armhf libopenal1 armhf 1:1.16.0-3 [142 kB]
Get:42 http://ports.ubuntu.com xenial/main armhf libtxc-dxtn-s2tc0 armhf 0~git20131104-1.1 [53.8 kB]
Get:43 http://ports.ubuntu.com xenial/universe armhf libvo-aacenc0 armhf 0.1.3-1 [64.5 kB]
Get:44 http://ports.ubuntu.com xenial/universe armhf libvo-amrwbenc0 armhf 0.1.3-1 [60.5 kB]
Get:45 http://ports.ubuntu.com xenial/main armhf acl armhf 2.2.52-3 [35.0 kB]
Get:46 http://ports.ubuntu.com xenial/main armhf hicolor-icon-theme all 0.15-0ubuntu1 [7750 B]
Get:47 http://ports.ubuntu.com xenial/main armhf libpixman-1-0 armhf 0.33.6-1 [158 kB]
Get:48 http://ports.ubuntu.com xenial/main armhf libxcb-render0 armhf 1.11.1-1ubuntu1 [10.9 kB]
Get:49 http://ports.ubuntu.com xenial/main armhf libxcb-shm0 armhf 1.11.1-1ubuntu1 [5398 B]
Get:50 http://ports.ubuntu.com xenial/main armhf libcairo2 armhf 1.14.6-1 [489 kB]
Get:51 http://ports.ubuntu.com xenial-updates/main armhf libgtk-3-common all 3.18.9-1ubuntu3.1 [206 kB]
Get:52 http://ports.ubuntu.com xenial/main armhf libatk1.0-data all 2.18.0-1 [17.1 kB]
Get:53 http://ports.ubuntu.com xenial/main armhf libatk1.0-0 armhf 2.18.0-1 [49.9 kB]
Get:54 http://ports.ubuntu.com xenial/main armhf libatspi2.0-0 armhf 2.18.3-4ubuntu1 [48.5 kB]
Get:55 http://ports.ubuntu.com xenial/main armhf libatk-bridge2.0-0 armhf 2.18.1-2ubuntu1 [44.6 kB]
Get:56 http://ports.ubuntu.com xenial/main armhf libcairo-gobject2 armhf 1.14.6-1 [16.2 kB]
Get:57 http://ports.ubuntu.com xenial/main armhf libcolord2 armhf 1.2.12-1ubuntu1 [94.4 kB]
Get:58 http://ports.ubuntu.com xenial/main armhf libavahi-common-data armhf 0.6.32~rc+dfsg-1ubuntu2 [21.9 kB]
Get:59 http://ports.ubuntu.com xenial/main armhf libavahi-common3 armhf 0.6.32~rc+dfsg-1ubuntu2 [18.5 kB]
Get:60 http://ports.ubuntu.com xenial/main armhf libavahi-client3 armhf 0.6.32~rc+dfsg-1ubuntu2 [21.7 kB]
Get:61 http://ports.ubuntu.com xenial/main armhf libcups2 armhf 2.1.3-4 [169 kB]
Get:62 http://ports.ubuntu.com xenial/main armhf libepoxy0 armhf 1.3.1-1 [158 kB]
Get:63 http://ports.ubuntu.com xenial-updates/main armhf libgdk-pixbuf2.0-common all 2.32.2-1ubuntu1.2 [10.2 kB]
Get:64 http://ports.ubuntu.com xenial-updates/main armhf libgdk-pixbuf2.0-0 armhf 2.32.2-1ubuntu1.2 [143 kB]
Get:65 http://ports.ubuntu.com xenial/main armhf libjson-glib-1.0-common all 1.1.2-0ubuntu1 [6172 B]
Get:66 http://ports.ubuntu.com xenial/main armhf libjson-glib-1.0-0 armhf 1.1.2-0ubuntu1 [53.3 kB]
Get:67 http://ports.ubuntu.com xenial-updates/main armhf libboost-system1.58.0 armhf 1.58.0+dfsg-5ubuntu3.1 [8848 B]
Get:68 http://ports.ubuntu.com xenial-updates/main armhf libboost-filesystem1.58.0 armhf 1.58.0+dfsg-5ubuntu3.1 [34.4 kB]
Get:69 http://ports.ubuntu.com xenial/main armhf libmircommon5 armhf 0.21.0+16.04.20160330-0ubuntu1 [64.5 kB]
Get:70 http://ports.ubuntu.com xenial/main armhf libprotobuf-lite9v5 armhf 2.6.1-1.3 [52.0 kB]
Get:71 http://ports.ubuntu.com xenial/main armhf libmirprotobuf3 armhf 0.21.0+16.04.20160330-0ubuntu1 [83.9 kB]
Get:72 http://ports.ubuntu.com xenial/main armhf libxkbcommon0 armhf 0.5.0-1ubuntu2 [86.9 kB]
Get:73 http://ports.ubuntu.com xenial/main armhf libmirclient9 armhf 0.21.0+16.04.20160330-0ubuntu1 [134 kB]
Get:74 http://ports.ubuntu.com xenial/main armhf libthai-data all 0.1.24-2 [131 kB]
Get:75 http://ports.ubuntu.com xenial/main armhf libdatrie1 armhf 0.2.10-2 [13.9 kB]
Get:76 http://ports.ubuntu.com xenial/main armhf libthai0 armhf 0.1.24-2 [14.2 kB]
Get:77 http://ports.ubuntu.com xenial/main armhf libpango-1.0-0 armhf 1.38.1-1 [132 kB]
Get:78 http://ports.ubuntu.com xenial/main armhf libgraphite2-3 armhf 1.3.6-1ubuntu1 [56.5 kB]
Get:79 http://ports.ubuntu.com xenial-updates/main armhf libharfbuzz0b armhf 1.0.1-1ubuntu0.1 [122 kB]
Get:80 http://ports.ubuntu.com xenial/main armhf libpangoft2-1.0-0 armhf 1.38.1-1 [28.7 kB]
Get:81 http://ports.ubuntu.com xenial/main armhf libpangocairo-1.0-0 armhf 1.38.1-1 [17.5 kB]
Get:82 http://ports.ubuntu.com xenial/main armhf libwayland-client0 armhf 1.9.0-1 [17.0 kB]
Get:83 http://ports.ubuntu.com xenial/main armhf libwayland-cursor0 armhf 1.9.0-1 [8908 B]
Get:84 http://ports.ubuntu.com xenial/main armhf libwayland-server0 armhf 1.9.0-1 [21.1 kB]
Get:85 http://ports.ubuntu.com xenial-updates/main armhf libgbm1 armhf 11.2.0-1ubuntu2.2 [21.1 kB]
Get:86 http://ports.ubuntu.com xenial/main armhf libx11-xcb1 armhf 2:1.6.3-1ubuntu2 [8868 B]
Get:87 http://ports.ubuntu.com xenial/main armhf libxcb-dri2-0 armhf 1.11.1-1ubuntu1 [6640 B]
Get:88 http://ports.ubuntu.com xenial/main armhf libxcb-dri3-0 armhf 1.11.1-1ubuntu1 [4996 B]
Get:89 http://ports.ubuntu.com xenial/main armhf libxcb-present0 armhf 1.11.1-1ubuntu1 [5222 B]
Get:90 http://ports.ubuntu.com xenial/main armhf libxcb-sync1 armhf 1.11.1-1ubuntu1 [7864 B]
Get:91 http://ports.ubuntu.com xenial/main armhf libxcb-xfixes0 armhf 1.11.1-1ubuntu1 [8714 B]
Get:92 http://ports.ubuntu.com xenial-updates/main armhf libdrm-amdgpu1 armhf 2.4.67-1ubuntu0.16.04.2 [15.4 kB]
Get:93 http://ports.ubuntu.com xenial-updates/main armhf libdrm-freedreno1 armhf 2.4.67-1ubuntu0.16.04.2 [13.7 kB]
Get:94 http://ports.ubuntu.com xenial-updates/main armhf libdrm-nouveau2 armhf 2.4.67-1ubuntu0.16.04.2 [14.8 kB]
Get:95 http://ports.ubuntu.com xenial-updates/main armhf libdrm-radeon1 armhf 2.4.67-1ubuntu0.16.04.2 [19.3 kB]
Get:96 http://ports.ubuntu.com xenial-updates/main armhf libllvm3.8 armhf 1:3.8-2ubuntu4 [9566 kB]
Get:97 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libavformat-ffmpeg56 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [764 kB]
Get:98 http://ppa.launchpad.net/ubuntu-pi-flavour-makers/ppa/ubuntu xenial/main armhf libswscale-ffmpeg3 armhf 7:2.8.6-1ubuntu2+rpi1~xenial1.8 [129 kB]
Get:99 http://ports.ubuntu.com xenial-updates/main armhf libgl1-mesa-dri armhf 11.2.0-1ubuntu2.2 [3134 kB]
Get:100 http://ports.ubuntu.com xenial-updates/main armhf libegl1-mesa armhf 11.2.0-1ubuntu2.2 [59.3 kB]
Get:101 http://ports.ubuntu.com xenial-updates/main armhf libwayland-egl1-mesa armhf 11.2.0-1ubuntu2.2 [5664 B]
Get:102 http://ports.ubuntu.com xenial/main armhf libxi6 armhf 2:1.7.6-1 [24.5 kB]
Get:103 http://ports.ubuntu.com xenial/main armhf libxrandr2 armhf 2:1.5.0-1 [14.9 kB]
Get:104 http://ports.ubuntu.com xenial-updates/main armhf libgtk-3-0 armhf 3.18.9-1ubuntu3.1 [2012 kB]
Get:105 http://ports.ubuntu.com xenial-updates/main armhf libgtk-3-bin armhf 3.18.9-1ubuntu3.1 [51.3 kB]
Get:106 http://ports.ubuntu.com xenial/main armhf libcroco3 armhf 0.6.11-1 [70.0 kB]
Err:106 http://ports.ubuntu.com xenial/main armhf libcroco3 armhf 0.6.11-1
  Hash Sum mismatch
Get:107 http://ports.ubuntu.com xenial/main armhf librsvg2-2 armhf 2.40.13-3 [80.3 kB]
Get:108 http://ports.ubuntu.com xenial/main armhf librsvg2-common armhf 2.40.13-3 [4642 B]
Get:109 http://ports.ubuntu.com xenial/main armhf humanity-icon-theme all 0.6.10 [1331 kB]
Get:110 http://ports.ubuntu.com xenial-updates/main armhf ubuntu-mono all 14.04+16.04.20160804-0ubuntu1 [178 kB]
Get:111 http://ports.ubuntu.com xenial-updates/main armhf adwaita-icon-theme all 3.18.0-2ubuntu3.1 [3359 kB]
Get:112 http://ports.ubuntu.com xenial/main armhf at-spi2-core armhf 2.18.3-4ubuntu1 [40.3 kB]
Get:113 http://ports.ubuntu.com xenial/main armhf libgusb2 armhf 0.2.9-0ubuntu1 [16.8 kB]
Get:114 http://ports.ubuntu.com xenial/main armhf libcolorhug2 armhf 1.2.12-1ubuntu1 [29.8 kB]
Get:115 http://ports.ubuntu.com xenial/main armhf libgudev-1.0-0 armhf 1:230-2 [11.3 kB]
Get:116 http://ports.ubuntu.com xenial/main armhf libvpx3 armhf 1.5.0-2ubuntu1 [951 kB]
Get:117 http://ports.ubuntu.com xenial-updates/main armhf libgd3 armhf 2.1.1-4ubuntu0.16.04.3 [106 kB]
Get:118 http://ports.ubuntu.com xenial/main armhf libgphoto2-port12 armhf 2.5.9-3 [44.5 kB]
Get:119 http://ports.ubuntu.com xenial/main armhf libgphoto2-6 armhf 2.5.9-3 [722 kB]
Get:120 http://ports.ubuntu.com xenial/main armhf libsane armhf 1.0.25+git20150528-1ubuntu2 [1849 kB]
Get:121 http://ports.ubuntu.com xenial/main armhf libpolkit-agent-1-0 armhf 0.105-14.1 [12.7 kB]
Get:122 http://ports.ubuntu.com xenial/main armhf libpolkit-backend-1-0 armhf 0.105-14.1 [31.0 kB]
Get:123 http://ports.ubuntu.com xenial/main armhf policykit-1 armhf 0.105-14.1 [51.5 kB]
Get:124 http://ports.ubuntu.com xenial/main armhf colord-data all 1.2.12-1ubuntu1 [111 kB]
Get:125 http://ports.ubuntu.com xenial/main armhf colord armhf 1.2.12-1ubuntu1 [170 kB]
Get:126 http://ports.ubuntu.com xenial/universe armhf freepats all 20060219-1 [29.0 MB]
Get:127 http://ports.ubuntu.com xenial-updates/main armhf libgstreamer-plugins-base1.0-0 armhf 1.8.2-1ubuntu0.1 [535 kB]
Get:128 http://ports.ubuntu.com xenial/main armhf libopus0 armhf 1.1.2-1ubuntu1 [143 kB]
Get:129 http://ports.ubuntu.com xenial/main armhf libtheora0 armhf 1.1.1+dfsg.1-8 [140 kB]
Get:130 http://ports.ubuntu.com xenial/main armhf libvisual-0.4-0 armhf 0.4.0-8 [87.0 kB]
Get:131 http://ports.ubuntu.com xenial/main armhf libvorbis0a armhf 1.3.5-3 [76.5 kB]
Get:132 http://ports.ubuntu.com xenial/main armhf libvorbisenc2 armhf 1.3.5-3 [64.3 kB]
Get:133 http://ports.ubuntu.com xenial-updates/main armhf gstreamer1.0-plugins-base armhf 1.8.2-1ubuntu0.1 [464 kB]
Get:134 http://ports.ubuntu.com xenial/universe armhf libaacs0 armhf 0.8.1-1 [43.3 kB]
Get:135 http://ports.ubuntu.com xenial/universe armhf libmp3lame0 armhf 3.99.5+repack1-9build1 [113 kB]
Get:136 http://ports.ubuntu.com xenial/universe armhf libopenjpeg5 armhf 1:1.5.2-3.1 [89.4 kB]
Get:137 http://ports.ubuntu.com xenial/universe armhf libshine3 armhf 3.1.0-4 [23.4 kB]
Get:138 http://ports.ubuntu.com xenial/main armhf libsnappy1v5 armhf 1.1.3-2 [14.5 kB]
Get:139 http://ports.ubuntu.com xenial/main armhf libspeex1 armhf 1.2~rc1.2-1ubuntu1 [43.6 kB]
Get:140 http://ports.ubuntu.com xenial/universe armhf libsoxr0 armhf 0.1.2-1 [53.4 kB]
Get:141 http://ports.ubuntu.com xenial/universe armhf libtwolame0 armhf 0.3.13-1.2 [45.5 kB]
Get:142 http://ports.ubuntu.com xenial/universe armhf libva1 armhf 1.7.0-1 [40.8 kB]
Get:143 http://ports.ubuntu.com xenial/main armhf libwavpack1 armhf 4.75.2-2 [61.8 kB]
Get:144 http://ports.ubuntu.com xenial/universe armhf libx264-148 armhf 2:0.148.2643+git5c65704-1 [563 kB]
Get:145 http://ports.ubuntu.com xenial/universe armhf libx265-79 armhf 1.9-3 [446 kB]
Get:146 http://ports.ubuntu.com xenial/universe armhf libxvidcore4 armhf 2:1.3.4-1 [171 kB]
Get:147 http://ports.ubuntu.com xenial/universe armhf libzvbi-common all 0.2.35-10 [32.5 kB]
Get:148 http://ports.ubuntu.com xenial/universe armhf libzvbi0 armhf 0.2.35-10 [208 kB]
Get:149 http://ports.ubuntu.com xenial/universe armhf libbluray1 armhf 1:0.9.2-2 [115 kB]
Get:150 http://ports.ubuntu.com xenial/universe armhf libgme0 armhf 0.6.0-3 [107 kB]
Get:151 http://ports.ubuntu.com xenial/universe armhf libmodplug1 armhf 1:0.8.8.5-2 [138 kB]
Get:152 http://ports.ubuntu.com xenial/main armhf libssh-gcrypt-4 armhf 0.6.3-4.3 [96.9 kB]
Get:153 http://ports.ubuntu.com xenial/universe armhf libbdplus0 armhf 0.1.2-1 [44.6 kB]
Get:154 http://ports.ubuntu.com xenial/universe armhf libde265-0 armhf 1.0.2-2 [195 kB]
Get:155 http://ports.ubuntu.com xenial/universe armhf libdvdread4 armhf 5.0.3-1 [46.4 kB]
Get:156 http://ports.ubuntu.com xenial/universe armhf libdvdnav4 armhf 5.0.3-1 [33.1 kB]
Get:157 http://ports.ubuntu.com xenial/main armhf libflac8 armhf 1.3.1-4 [143 kB]
Get:158 http://ports.ubuntu.com xenial/main armhf libjack-jackd2-0 armhf 1.9.10+20150825git1ed50c92~dfsg-1ubuntu1 [120 kB]
Get:159 http://ports.ubuntu.com xenial/main armhf libsndfile1 armhf 1.0.25-10 [131 kB]
Get:160 http://ports.ubuntu.com xenial/main armhf libpulse0 armhf 1:8.0-0ubuntu3 [215 kB]
Get:161 http://ports.ubuntu.com xenial/universe armhf libfluidsynth1 armhf 1.1.6-3 [109 kB]
Get:162 http://ports.ubuntu.com xenial-updates/main armhf libglapi-mesa armhf 11.2.0-1ubuntu2.2 [35.4 kB]
Get:163 http://ports.ubuntu.com xenial/main armhf libxcb-glx0 armhf 1.11.1-1ubuntu1 [19.2 kB]
Get:164 http://ports.ubuntu.com xenial-updates/main armhf libgl1-mesa-glx armhf 11.2.0-1ubuntu2.2 [113 kB]
Get:165 http://ports.ubuntu.com xenial/main armhf libgphoto2-l10n all 2.5.9-3 [11.1 kB]
Get:166 http://ports.ubuntu.com xenial/main armhf libgtk2.0-common all 2.24.30-1ubuntu1 [123 kB]
Get:167 http://ports.ubuntu.com xenial/main armhf libgtk2.0-0 armhf 2.24.30-1ubuntu1 [1521 kB]
Get:168 http://ports.ubuntu.com xenial/main armhf libgtk2.0-bin armhf 2.24.30-1ubuntu1 [9800 B]
Get:169 http://ports.ubuntu.com xenial/main armhf libilmbase12 armhf 2.2.0-11ubuntu2 [64.6 kB]
Get:170 http://ports.ubuntu.com xenial/main armhf libjasper1 armhf 1.900.1-debian1-2.4ubuntu1 [110 kB]
Get:171 http://ports.ubuntu.com xenial/universe armhf libkate1 armhf 0.4.1-7 [31.4 kB]
Get:172 http://ports.ubuntu.com xenial/universe armhf libmimic0 armhf 1.0.4-2.3 [13.4 kB]
Get:173 http://ports.ubuntu.com xenial/universe armhf libmjpegutils-2.1-0 armhf 1:2.1.0+debian-4 [21.8 kB]
Get:174 http://ports.ubuntu.com xenial/universe armhf libmms0 armhf 0.6.4-1 [27.0 kB]
Get:175 http://ports.ubuntu.com xenial/universe armhf libmpeg2encpp-2.1-0 armhf 1:2.1.0+debian-4 [62.6 kB]
Get:176 http://ports.ubuntu.com xenial/universe armhf libmplex2-2.1-0 armhf 1:2.1.0+debian-4 [40.3 kB]
Get:177 http://ports.ubuntu.com xenial/universe armhf libofa0 armhf 0.9.3-10ubuntu1 [45.8 kB]
Get:178 http://ports.ubuntu.com xenial/universe armhf libopencv-core2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [589 kB]
Get:179 http://ports.ubuntu.com xenial/universe armhf libopencv-flann2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [90.5 kB]
Get:180 http://ports.ubuntu.com xenial/universe armhf libopencv-imgproc2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [525 kB]
Get:181 http://ports.ubuntu.com xenial/universe armhf libopencv-features2d2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [189 kB]
Get:182 http://ports.ubuntu.com xenial/universe armhf libopencv-calib3d2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [184 kB]
Get:183 http://ports.ubuntu.com xenial/main armhf libraw1394-11 armhf 2.1.1-2 [27.6 kB]
Get:184 http://ports.ubuntu.com xenial/universe armhf libdc1394-22 armhf 2.2.4-1 [71.5 kB]
Get:185 http://ports.ubuntu.com xenial/main armhf libopenexr22 armhf 2.2.0-10ubuntu2 [550 kB]
Get:186 http://ports.ubuntu.com xenial/universe armhf libopencv-highgui2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [86.4 kB]
Get:187 http://ports.ubuntu.com xenial/universe armhf libopencv-ml2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [173 kB]
Get:188 http://ports.ubuntu.com xenial/universe armhf libopencv-objdetect2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [162 kB]
Get:189 http://ports.ubuntu.com xenial/universe armhf libopencv-video2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [106 kB]
Get:190 http://ports.ubuntu.com xenial/universe armhf libopencv-contrib2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [260 kB]
Get:191 http://ports.ubuntu.com xenial/universe armhf libopencv-legacy2.4v5 armhf 2.4.9.1+dfsg-1.5ubuntu1 [357 kB]
Get:192 http://ports.ubuntu.com xenial/universe armhf libsoundtouch1 armhf 1.9.2-2 [34.7 kB]
Get:193 http://ports.ubuntu.com xenial/universe armhf libspandsp2 armhf 0.0.6-2.1 [238 kB]
Get:194 http://ports.ubuntu.com xenial/universe armhf libsrtp0 armhf 1.4.5~20130609~dfsg-1.1ubuntu1 [49.4 kB]
Get:195 http://ports.ubuntu.com xenial/main armhf libvdpau1 armhf 1.1.1-3ubuntu1 [23.3 kB]
Get:196 http://ports.ubuntu.com xenial/universe armhf libzbar0 armhf 0.10+doc-10ubuntu1 [65.7 kB]
Get:197 http://ports.ubuntu.com xenial-updates/main armhf mesa-vdpau-drivers armhf 11.2.0-1ubuntu2.2 [1324 kB]
Get:198 http://ports.ubuntu.com xenial/universe armhf vdpau-va-driver armhf 0.7.4-5 [35.0 kB]
Get:199 http://ports.ubuntu.com xenial/universe armhf va-driver-all armhf 1.7.0-1 [4600 B]
Get:200 http://ports.ubuntu.com xenial/main armhf vdpau-driver-all armhf 1.1.1-3ubuntu1 [4662 B]
Get:201 http://ports.ubuntu.com xenial/universe armhf libass5 armhf 0.13.1-1 [67.1 kB]
Get:202 http://ports.ubuntu.com xenial/universe armhf libbs2b0 armhf 3.1.0+dfsg-2.2 [9544 B]
Get:203 http://ports.ubuntu.com xenial/universe armhf libchromaprint0 armhf 1.3-1 [23.9 kB]
Get:204 http://ports.ubuntu.com xenial/universe armhf libflite1 armhf 2.0.0-release-1 [12.5 MB]
Get:205 http://ports.ubuntu.com xenial-updates/universe armhf libgstreamer-plugins-bad1.0-0 armhf 1.8.2-1ubuntu0.1 [368 kB]
Get:206 http://ports.ubuntu.com xenial-updates/main armhf libgstreamer-plugins-good1.0-0 armhf 1.8.2-1ubuntu0.1 [30.4 kB]
Get:207 http://ports.ubuntu.com xenial/main armhf libsbc1 armhf 1.3-1 [30.1 kB]
Get:208 http://ports.ubuntu.com xenial-updates/universe armhf gstreamer1.0-plugins-bad-videoparsers armhf 1.8.2-1ubuntu0.1 [78.6 kB]
Get:209 http://ports.ubuntu.com xenial-updates/universe armhf gstreamer1.0-plugins-bad-faad armhf 1.8.2-1ubuntu0.1 [20.9 kB]
Get:210 http://ports.ubuntu.com xenial-updates/universe armhf gstreamer1.0-plugins-bad armhf 1.8.2-1ubuntu0.1 [1255 kB]
Fetched 91.6 MB in 16min 53s (90.4 kB/s)
E: Failed to fetch http://ports.ubuntu.com/pool/main/libc/libcroco/libcroco3_0.6.11-1_armhf.deb  Hash Sum mismatch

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