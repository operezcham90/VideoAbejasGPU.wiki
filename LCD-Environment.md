Description of the environment located in the LCD (Laboratorio de Computo Distribuido).

# Hardware
DELL XPS 8700
* CPU: Intel Core i7-4790
  * Clock: 3.60GHz
  * Threads: 8
  * Cores: 4
  * Instructions: 64 bit
* GPU: AMD Radeon R9 270
  * Cores: 1280
  * Work group: 256
  * Clock: 900MHz

# Setup

The following may only apply for the specific hardware that is being used.

## Operating System
* Install Ubuntu 14.04 LTS for 64 bit processors

## AMD GPU Driver
* Install `fglrx` and dependencies
  * Run the command `sudo apt-get update`
  * Run the command `sudo apt-get install fglrx fglrx-amdcccle fglrx-dev`
* Reboot and access the BIOS using the `F12` key
* In the BIOS, disable the Secure Boot option
* Install `clinfo` to verify the driver installation
  * Run the command `sudo apt-get install clinfo`
  * Run the command `clinfo`
  * Check the output, the device `AMD Radeon (TM) R9 200 Series` should be detected

**References**
* [Secure Boot Problem](https://askubuntu.com/questions/762254/why-do-i-get-required-key-not-available-when-install-3rd-party-kernel-modules)
* [AMD Driver Installer Notes](https://drivers.amd.com/relnotes/amd-catalyst-graphics-driver-installer-notes-for-linux-operating-systems.pdf)
* [Install fglrx Dependencies](https://askubuntu.com/questions/596916/cant-install-fglrx-core-help)

## OpenCL
* Download [OpenCL headers](https://github.com/KhronosGroup/OpenCL-Headers)
* Copy the `CL` folder to the home folder
* Make the headers available to the compiler
  * Run the command `sudo mkdir -p /opt/opencl-headers/include/CL`
  * Run the command `sudo cp ~/CL/* /opt/opencl-headers/include/CL`
  * Run the command `sudo ln -s ~/CL /usr/include`
* Test if OpenCL works correctly
  * Download an [example](https://github.com/smistad/OpenCL-Getting-Started/)
  * Compile and run the example

**References**
* [Headers problem](https://stackoverflow.com/questions/21301905/compiling-an-opencl-program-using-a-cl-cl-h-file)
* [OpenCL Installation](https://wiki.tiker.net/OpenCLHowTo)

## OpenCV
* Install prerequisites
  * Run command `sudo apt-get install cmake`
  * Run command `sudo apt install g++`
  * Run command `sudo apt-get install libav-tools`
* Download [OpenCV version 2.4](https://github.com/opencv/opencv/tree/2.4)
* Copy the `opencv-2.4` folder to the home folder
* Build and install OpenCV
  * Run command `cd opencv-2.4`
  * Run command `mkdir build`
  * Run command `cd build`
  * Run command `cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..`
  * Run command `make`
  * Run command `sudo make install`
* Configure
  * Run command `sudo find / -name "libopencv_core.so.2.4*"`
  * Run command `sudo gedit /etc/ld.so.conf.d/opencv.conf`
  * Write the path to the libraries in the file. Possibly `/home/lcd/opencv-2.4/build/lib/`
  * Run command `sudo ldconfig -v`

**References**
* [OpenCV Linux Intall](https://docs.opencv.org/3.4/d7/d9f/tutorial_linux_install.html)
* [Compile OpenCV Code](https://www.learnopencv.com/how-to-compile-opencv-sample-code/)
* [libopencv Problem](https://stackoverflow.com/questions/12335848/opencv-program-compile-error-libopencv-core-so-2-4-cannot-open-shared-object-f)

## ALOV 300++ Dataset
* Download the [dataset](http://alov300pp.joomlafree.it/)
* Copy the folders to the home folder