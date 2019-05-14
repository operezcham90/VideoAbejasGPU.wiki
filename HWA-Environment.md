Description of the HWA environment.

# Hardware

The Model of the PC is unknown

* CPU: AMD FX-6100
  * Clock: 3.3GHz
  * Threads: 6
  * Cores: 6
  * Instructions: 64 bit
* GPU: NVIDIA GeForce GTX-680
  * Cores: 1536
  * Work group: 1024
  * Clock: 1006MHz

# Setup

The following may only apply for the specific hardware that is being used.

## Operating System

* Install Ubuntu 14.04 LTS for 64 bit processors

## NVIDIA GPU Driver

* Download the [driver](https://www.nvidia.com/content/DriverDownload-March2009/confirmation.php?url=/XFree86/Linux-x86_64/418.56/NVIDIA-Linux-x86_64-418.56.run&lang=us&type=TITAN).
* Copy the driver to the home folder.
* Rename the driver file to `nvidia.run`.
* Make the file executable with command `chmod +x nvidia.run`.
* Kill X-Server.
  * Use `Ctrl` + `Alt` + `F1` to enter console mode.
  * Log in.
  * Use command `sudo -i` to run the installer as root user.
  * Run command `sudo service lightdm stop`.
* Run the installer using command `sudo ./nvidia.run`.
  * Say yes to all the steps, including the option to disable Nouveau.
  * The installer will fail because of Nouveau, reboot.
* Kill X-Server and Run the installer again.
  * Say yes to all the steps, including the `nvidia-xconfig` utility.
* Install `clinfo` to verify the driver installation.
  * Run the command `sudo apt-get install clinfo`.
  * Run the command `clinfo`.
  * Check the output, the device `GeForce GTX 680` should be detected.

**References**

* [Installing NVIDIA Drivers in Ubuntu](https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-18-04-bionic-beaver-linux)
* [Install run files](https://askubuntu.com/questions/18747/how-do-i-install-run-files)
* [Kill X-Server](https://askubuntu.com/questions/320666/how-do-i-kill-the-x-server)


## Other Steps

See the Setup of the [LCD Environment](https://github.com/operezcham90/VideoAbejasGPU/wiki/LCD-Environment)