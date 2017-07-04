[Xillynux](http://xillybus.com/xillinux) is a Linux distribution providing a fast configuration to use [Xillybus](http://xillybus.com/).


***

## Access xillybus: 

Xillybus is 2(4) fifo devices(in and out), 4 files are provided to access them:

* /dev/xillybus_write_32
* /dev/xillybus_read_32
* /dev/xillybus_write_8
* /dev/xillybus_read_8

Thoses files represent the fifo devices you just have to read/write in them to access/send data through xillybus.

Example in c : 

    int xillybus_in = fopen("/dev/xillybus_read_32");
    int xillybus_out = fopen("/dev/xillybus_write_32");
    int out = ...;
    int in = ...;

    fwrite(xillybus_out, &out, sizeof(int));
    fread(xillybus_in, &in, sizeof(int));

