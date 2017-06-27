##  Install PyOpenCl
In order to use pyOpenCl we need to install an OpenCl SDK.

Intel one can be found here: [Intel OpenCl](https://software.intel.com/en-us/articles/opencl-drivers), you should download and install : 
* The SDK for your OS. 
* The drivers for your devices.
> Note : Intel driver for GPU does not detect AMD cards.

> Note : If you run with a Xeon Phi as main processor (not as a coprocessor) you may not be able to use OpenCl with thit device.