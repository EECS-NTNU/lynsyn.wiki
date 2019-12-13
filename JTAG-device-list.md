For JTAG sampling to work, Lynsyn needs to know about the devices present on the JTAG chain.  Lynsyn automatically probes the JTAG chain, but certain properties must be known in advance.  These properties are read from the first of the following files that the software finds:
* `<current directory>/jtagdevices`
* `<current directory>/.jtagdevices`
* `~/.jtagdevices`
* `/etc/jtagdevices`

This means that for every device on the JTAG chain, there must be a corresponding line in the jtagdevices file. 

Each line in the file has the following format:

`<idcode> <irlen>`

Example line for a device:

`0x28e20126 12`

This means that for every device on the JTAG chain, you need to know both its idcode and its irlen.  This information can be found in documentation or support software for that device. 
