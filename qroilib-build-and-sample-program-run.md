## **1. 관련 패키지 설치**
<pre>
$ sudo apt update
$ sudo apt install git
$ sudo apt install pkg-config
$ sudo apt install pkgconf
$ sudo apt install build-essential cmake
$ sudo apt install mesa-common-dev libglu1-mesa-dev
$ sudo apt install libglew-dev libdevil-dev libglm-dev freeglut3-dev libassimp-dev libglfw3-dev
$ sudo apt install libexiv2-dev libpulse-dev
</pre>
**## 2. QT5 설치**
<pre>
QT5설치는 http://webnautes.tistory.com/1120 사이트를 참조합니다.
C/C++ 컴파일러와 C/C++를 위한 라이브러리, 헤더파일, make같은 유틸리티 도구 등이 포함되어 있는 build-essential 패키지를 설치합니다.

http://download.qt.io/archive/qt/ 에서 최신버전 (글 작성하는 시점에서는 5.11)에 있는 리눅스용 설치파일을 다운로드 받습니다.  (15분 정도의 시간이 소요되는군요..)
미리 빌드된 설치파일은 리눅스 64비트용만 제공되고 있습니다. (qt-opensource-linux-x64-5.11.2.run )

다운로드 받은  qt 설치 프로그램을 실행가능하도록  chmod 명령으로 퍼미션을 변경한 후,  실행합니다.
$ chmod +x qt-opensource-linux-x64-5.11.2.run
$ ./qt-opensource-linux-x64-5.11.2.run

QT Path를 등록합니다.
$ vi .bashrc
마지막 라인에 다음내용을 추가합니다.
export PATH=/home/jerry1455/Qt5.11.2/5.11.2/gcc_64/bin/:/home/jerry1455/Qt5.11.2/Tools/QtCreator/bin/:$PATH
수정 내용을 현재 환경에 적용합니다.
$ source ~/.bashrc
</pre>
**## 3. OpenCV 설치**
<pre>
OpenCV 3.4.3 설치는 http://webnautes.tistory.com/916 사이트를 참조합니다
$ sudo apt install libjpeg-dev libtiff5-dev libpng-dev
$ sudo apt install libavcodec-dev libavformat-dev libswscale-dev libxvidcore-dev libx264-dev libxine2-dev
$ sudo apt install libv4l-dev v4l-utils
$ sudo apt install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev 
$ sudo apt install libgtk2.0-dev
$ sudo apt install mesa-utils libgl1-mesa-dri libgtkgl2.0-dev libgtkglext1-dev   
$ sudo apt install libatlas-base-dev gfortran libeigen3-dev
$ sudo apt install python2.7-dev python3-dev python-numpy python3-numpy

OpenCV source를 download합니다.
$ wget -O opencv.zip https://github.com/opencv/opencv/archive/3.4.3.zip
$ unzip opencv.zip
$ wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/3.4.3.zip
$ unzip opencv_contrib.zip
$ cd opencv-3.4.3
$ mkdir build
$ cd build
$ cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=OFF -D WITH_IPP=OFF -D WITH_1394=OFF -D BUILD_WITH_DEBUG_INFO=OFF -D BUILD_DOCS=OFF -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D BUILD_EXAMPLES=OFF -D BUILD_TESTS=OFF -D BUILD_PERF_TESTS=OFF -D ENABLE_NEON=ON -D ENABLE_VFPV3=ON -D WITH_QT=OFF -D WITH_GTK=ON -D WITH_OPENGL=ON -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-3.4.3/modules -D WITH_V4L=ON -D WITH_FFMPEG=ON -D WITH_XINE=ON -D BUILD_NEW_PYTHON_SUPPORT=ON ../
$ make
$ pkg-config --modversion opencv
</pre>
**## 4. qroilib Download 및 qroilib Make**
<pre>
qroilib source를 download합니다. 
$ git clone https://github.com/JonglockYoon/QT-qroilib
$ cd QT-qroilib
$ cd qrolib
$ qmake
$ make
$ sudo make install

$ cd qzxing/src
$ qmake
$ make
$ sudo make install

</pre>
**## 5. qroilib sample program compile 및 실행**
<pre>
Program표시  => Qt Creator  => Open Project => qroisimulator.pro 를 로드합니다.

Ctrl + B를 눌러 compile 합니다.
F5를 눌러 실행합니다.
</pre>