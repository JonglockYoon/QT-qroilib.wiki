Welcome to the qroilib wiki!

==== Using qroilib in Raspberry pi
<pre>
1. Razbian down and installation

2. ssh enable
sudo su
raspi-config
    interfaceing options  ssh [enable]

3. connect using putty 
192.168.1.248 (ifconfig 로 확인된 ip address) 로 접속
id : pi password : raspberry

4. change password
sudo raspi-config
  Change User Password

5. setting ip address
sudo vi /etc/network/interfaces

auto lo
iface lo inet loopback
auto eth0
allow-hotplug eth0
iface eth0 inet static
address 192.168.0.100
netmask 255.255.255.0
gateway 192.168.0.1

sudo vi /etc/resolv.config

Nameserver 168.128.63.1
Nameserver 168.128.63.2

6. Update
package update
  sudo apt-get update
  sudo apt-get upgrade
firmware update
  sudo rpi-update
  sudo reboot

7. setting remote Desktop
$ sudo apt-get purge realvnc-vnc-server
$ sudo apt-get install xrdp
$ sudo apt-get update 
$ sudo apt-get install -y xrdp 
$ sudo service xrdp restart

8. setting FTP Server
sudo apt-get install vsftpd

9. install Qt5
sudo apt-get update
sudo apt-get install qt5-default qtbase5-dev qtdeclarative5-dev qt5-qmake qtcreator libqt5gui5  qtscript5-dev qtmultimedia5-dev libqt5multimedia5-plugins qtquickcontrols2-5-dev libqt5network5 cmake build-essential
sudo apt-get install locate
[http://webnautes.tistory.com/957]

10. change Swap memory
sudo vi /etc/dpyys-swapfile
CONF_SWAPFILE=1204
free
sudo /etc/init.d/dphys-swapfile restart
free

11. install Opencv
ref [http://webnautes.tistory.com/916]
pkg-config --modversion opencv
sudo apt-get purge  libopencv* python-opencv
sudo apt-get autoremove

sudo apt-get install build-essential cmake
sudo apt-get install pkg-config
sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libxvidcore-dev libx264-dev libxine2-dev
sudo apt-get install libv4l-dev v4l-utils
sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev 
sudo apt-get install libgtk2.0-dev
sudo apt-get install mesa-utils libgl1-mesa-dri libgtkgl2.0-dev libgtkglext1-dev   
sudo apt-get install libatlas-base-dev gfortran libeigen3-dev
sudo apt-get install python2.7-dev python3-dev python-numpy python3-numpy

wget -O opencv.zip https://github.com/opencv/opencv/archive/3.4.1.zip
unzip opencv.zip
wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/3.4.1.zip
unzip opencv_contrib.zip

cd opencv-3.4.1
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=OFF -D WITH_IPP=OFF -D WITH_1394=OFF -D BUILD_WITH_DEBUG_INFO=OFF -D BUILD_DOCS=OFF -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D BUILD_EXAMPLES=OFF -D BUILD_TESTS=OFF -D BUILD_PERF_TESTS=OFF -D ENABLE_NEON=ON -D ENABLE_VFPV3=ON -D WITH_QT=OFF -D WITH_GTK=ON -D WITH_OPENGL=ON -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-3.4.1/modules -D WITH_V4L=ON -D WITH_FFMPEG=ON -D WITH_XINE=ON -D BUILD_NEW_P

make –j4
pkg-config --modversion opencv

12. Verify Lib
pi@raspberrypi:~/opencv/opencv-3.4.1/build $ cat /etc/ld.so.conf.d/*
/opt/vc/lib
# Multiarch support
/lib/arm-linux-gnueabihf
/usr/lib/arm-linux-gnueabihf
/usr/lib/arm-linux-gnueabihf/libfakeroot
# libc default configuration
/usr/local/lib


sudo sh -c 'echo '/usr/local/lib' > /etc/ld.so.conf.d/opencv.conf'
sudo ldconfig

13. Pkgconfig (if you needed)
$ sudo sh -c 'echo PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig >> /etc/bash.bashrc'
$ sudo sh -c 'echo export PKG_CONFIG_PATH >> /etc/bash.bashrc'

14. Verify compile path
pkg-config --libs --cflags opencv

15. Install Pi cam
sudo su
raspi-config
    interfaceing options  P1 Camera [enable]

wget https://downloads.sourceforge.net/project/raspicam/raspicam-0.1.6.zip
unzip raspicam-0.1.6.zip
cd raspicam-0.1.6
mkdir build
cd build
cmake ..

make
sudo make install
sudo ldconfig
ref [http://webnautes.tistory.com/956]

16. install editor
sudo apt-get install software-properties-common
sudo apt-get install gedit

17. install additional library
sudo apt-get install libexiv2-dev
sudo apt-get install liblcms2-dev

</pre>