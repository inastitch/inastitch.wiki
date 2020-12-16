# How to install on Ubuntu 18.04 (Bionic)
## Initial dependencies

    sudo apt update
    sudo apt install cmake g++
    sudo apt install libturbojpeg0-dev libglfw3-dev libgles2-mesa-dev libglm-dev

## Build Boost as static libraries

    mkdir boost && cd boost/
    wget https://dl.bintray.com/boostorg/release/1.74.0/source/boost_1_74_0.tar.bz2
    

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