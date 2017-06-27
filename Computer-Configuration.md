##  Install PyOpenCl

In order to use pyOpenCl we need to install an OpenCl SDK.

### Install OpenCl

Intel one can be found here: [Intel OpenCl](https://software.intel.com/en-us/articles/opencl-drivers), you should download and install : 
* The SDK for your OS. 
* The drivers for your devices.

Intel SDK may dependencies such as [mono](http://www.mono-project.com/download/#download-lin), It will prevent you during the installation process.

> Note : Intel driver for GPU does not detect AMD cards.

> Note : If you run with a Xeon Phi as main processor (not as a coprocessor) you may not be able to use OpenCl with thit device.

AMD one can be found here: [AMD OpenCl](http://developer.amd.com/amd-accelerated-parallel-processing-app-sdk/), make sure your AMD drivers are up-to-date.

> Note : installing AMD drivers broke my CentOS graphical desktop.

> Note : AMD drivers may allow OpenCl to detect and use both AMD GPU and Intel CPU.

### Install pyOpenCl
Before : Make sure you have:
* An OpenCl SDK adapted to your devices.
* gcc/g++ installed.
* python
Check this [place](https://pypi.python.org/pypi/pyopencl) if you wan't more information on pyOpenCl installation

***
I recommend to use pip to install pyOpenCl :
`pip install pyopencl`
