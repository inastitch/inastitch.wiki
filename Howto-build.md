# How to install
Tested on:
 - Ubuntu 18.04 (Bionic Beaver)
 - Ubuntu 20.04 (Focal Fossa)
 - Debian 10 (Buster)

## Initial dependencies

    sudo apt update
    sudo apt install git cmake g++
    sudo apt install libpng-dev libturbojpeg0-dev libglfw3-dev libgles2-mesa-dev libglm-dev

## Build Boost as static libraries

    mkdir boost && cd boost/
    wget https://dl.bintray.com/boostorg/release/1.74.0/source/boost_1_74_0.tar.bz2
    tar xf boost_1_74_0.tar.bz2
    cd boost_1_74_0/
    ./bootstrap.sh --prefix=../local/
    ./b2 install link=static

## Build OpenCV as static libraries
Note: For calibration ``inastitch`` uses the ``SIFT`` algorithm. This algorithm was patented until 2020. Older versions of OpenCV will need additional *non-free* sources and ``-DOPENCV_ENABLE_NONFREE=ON``.

Tested with OpenCV 4.4.0, see release at: https://github.com/opencv/opencv/releases/tag/4.4.0.

    mkdir opencv && cd opencv/
    wget https://github.com/opencv/opencv/archive/4.4.0.tar.gz
    tar xf 4.4.0.tar.gz
    mkdir build && cd build/
    cmake -DCMAKE_BUILD_TYPE=RELEASE -DCMAKE_INSTALL_PREFIX=../local/ -DWITH_IPP=OFF -DINSTALL_C_EXAMPLES=OFF -DINSTALL_PYTHON_EXAMPLES=OFF -DBUILD_EXAMPLES=OFF -DBUILD_SHARED_LIBS=OFF ../opencv-4.4.0/
    make -j4
    make install

## ``inastitch``

    mkdir inastitch && cd inastitch/
    git clone https://github.com/inastitch/inastitch.git
    mkdir build && cd build/
    cmake -DBOOST_INSTALL=$HOME/boost/local/ -DOPENCV_STATIC_LIB_PATH=$HOME/opencv/local/ ../inastitch/
    make -j4
    