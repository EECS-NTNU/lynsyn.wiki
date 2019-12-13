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

If everything is setup correctly, and Lynsyn is connected to a powered-on system with JTAG, Vivado should detect your system and you can clikc "Next" and "Finish" and use Vivado with Lynsyn the same way as with the native Xilinx USB JTAG cable. 

# Usage from XSCT

# Usage from other tools using the Vivado hw_server

