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

### Dump
* Download [OpenCL headers](https://github.com/KhronosGroup/OpenCL-Headers)
* Copy the `CL` folder to the home folder
* Create the folder `sudo mkdir -p /opt/opencl-headers/include/CL`
* Copy the files `sudo cp ~/CL/* /opt/opencl-headers/include/CL`
* Link the files using `sudo ln -s ~/CL /usr/include` in the terminal
* Download the [AMD APP SDK v2.9.1](https://github.com/ghostlander/AMD-APP-SDK/releases)
* Uncompress the downloaded file in the home folder
* Go to the folder `cd AMD-APP-SDK-v2.9.1-lnx64`
* Run the installation and follow the instructions `sudo ./install.sh`
* Download the [AMD Radeon R9 270 Linux x86_64 driver](https://www.amd.com/en/support) (do not download the Ubuntu driver)
* Uncompress the downloaded file in the home folder
* Go to the folder `cd fglrx-15.302`
* Run `bash ./amd-driver-installer-15.302-x86.x86_64.run --extract .`
* Create the folder `sudo mkdir -p /opt/amd-opencl-icd-VERSION.MINOR/lib`
* Run `sudo cp ./arch/x86_64/usr/lib64/* /opt/amd-opencl-icd-VERSION.MINOR/lib`
* Create a file named `amd.icd` with the text `/opt/amd-opencl-icd-VERSION.MINOR/lib/libamdocl64.so`
* Copy the file `sudo cp ~/amd.icd /etc/OpenCL/vendors/amd.icd`
* Install `clinfo` using `sudo apt-get install clinfo`
* Run `clinfo` to see the GPU details


La instalación de OpenCL se ha hecho basandose en el siguiente [documento](https://wiki.tiker.net/OpenCLHowTo).

Hay que recordar enlazar con el comando https://stackoverflow.com/questions/21301905/compiling-an-opencl-program-using-a-cl-cl-h-file

`sudo ln -s /opt/opencl-headers/include/CL/CL/cl.h /usr/include`

Después de instalar se puede verificar usando el programa de [Hola Mundo](https://www.eriksmistad.no/getting-started-with-opencl-and-gpu-computing/).