Lynsyn can be used for general JTAG tasks when using Xilinx Vivado.  Lynsyn is not directly compatible with the Xilinx USB JTAG cable, but throught the Xilinx Virtual Server protocol, it can be used for all JTAG tasks in Vivado.

# Setup

Make sure the Lynsyn tools are installed.  See [[Installation]] if you have not already done so. 

For Lynsyn to work with Vivado, an XVC server must be started and run in the background at all times while using Lynsyn with Vivado.  This server is called [[lynsyn_xvc]] and is run from the linux terminal.  Open a terminal (see [[Installation]] if you do not know how to do this) and type in the following command:

`lynsyn_xvc`

Leave the terminal open with lynsyn_xvc running. 

# Usage from Vivado Hardware Manager

In vivado hw manager, you connect by clicking "open target" -> "open new target".  Then the "Open New Hardware Target" dialog opens.  Click "Next" and choose "Connect to local server".  Click next another time and then you click "Add Xilinx Virtual Cable (XVC)".  The following dialog appears:

![Vivado XVC](images/vivado_xvc.png)

Enter host name "localhost" and port 2542, then click "OK".

If everything is setup correctly, and Lynsyn is connected to a powered-on system with JTAG, Vivado should detect your system and you can click "Next" and "Finish" and use Vivado with Lynsyn the same way as with the native Xilinx USB JTAG cable. 

# Usage from XSCT

Lynsyn can also be used with XSCT.  This is a matter of changing the way you call the connect command.  It should be done like this:

`connect -xvc-url TCP:localhost:2542`

After this, use XSCT the same way as you would with the native Xilinx USB JTAG cable. 

# Usage from other tools using the Vivado hw_server

Not all Vivado tools allow you to specify an XVC server.  However, they will all accept a URL to an already running Vivado hw_server.  For these programs you will have to start the hw_server manually and set it up to use the lynsyn_xvc server, and then connect to it from the program you want to use.

## Start the Vivado hw_server

Make sure Lynsyn is correctly connected to the target system with JTAG, and that the target system is turned on. 

Also make sure you do not already have the Vivado hw_server running in the background. 

Open a terminal.  Make sure the Xilinx tools are in the path (source the Vivado settings64.sh file).  Then type in the following command:

`xsct`

The XSCT command line tool is opened, and you can now enter xilinx commands.  Enter the following command:

`connect -xvc-url TCP:localhost:2542`

This will start the hw_server and have it communicate with Lynsyn.  It will print the URL you need to connect to it later.

Leave the XSCT terminal open and running, and start the program you originally wanted to use.  Figure out how to connect to the hw_server from that program and enter the URL of the hw_server you just started with XSCT.  Then you should be able to continue using Lynsyn.
