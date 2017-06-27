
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

## Run code on the ARM core.
***

This part need Vivado SDK.

***