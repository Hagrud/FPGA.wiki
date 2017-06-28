
***
This part give a rapid view of the work presented in this [paper](http://www.cse.chalmers.se/~joels/writing/ZynqOpenCL.pdf) if you want more details on one step please read it.
***

## Design a new IP with HLS.
***

This part need to use Vivado HLS.

***

* Create a new project.

> You will need to select the device you want to program.

* Create the function you want to implement.

* Run C synthesis.

* Export RTL with format IP Catalog.

> It should create a new folder called _impl_.

## Integrate the new IP.
***

This part need Vivado.

***

* Create new project.

* Go to **IP Catalog** and then to **IP Settings**, in the **Repository Manager** add the folder _impl_ previously created.

* Create a block design :

* Add an IP Zynq processing system and configure it.

> You will need to "Enable general purpose AXI master interface 0" on 32 GP AXI Master/Slave ports.

> You can Run Block Automation.

* Add your new block and Run Connection Automation.

* Go in Address Editor and make sure there is no Excluded address segments.

* Create and HDL Wrapper.

* Generate Bitstream.

* Export hardware.

> You will need to include Bitstream.

> You can launch the SDK from vivado.

## Run code on the ARM core.
***

This part need Vivado SDK.

***

* Create a new application project.

> In this case I use a standalone project.

> You can use the template Hello World.

* Write your code and try it.

> Change the Heap Size in the lscript.ld file if you need to use a lot of memory.


## Writing the code.

### Access the IP block.