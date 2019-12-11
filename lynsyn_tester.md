The lynsyn_tester program is used to perform all initialization tasks required after production:
* Flash firmware
* Initialize nonvolatile memory
* Calibrate sensors

For doing sensor calibration, the following is needed:

* Adjustable current source
* Adjustable voltage source (only for Lynsyn Lite)

If doing the complete process with all tests and flashing of FPGA and MCU, the following will be needed:

For both Lynsyn versions:
* [SiLabs Simplicity Commander](https://www.silabs.com/products/mcu/programming-options) in the path.
* [EFM32 starter kit or development kit](https://www.silabs.com/products/development-tools/mcu/32-bit) capabale of programming external devices
* Multimeter
* Adjustable current source (or several fixed sources)

Only required for Lynsyn Original:
* [Xilinx FPGA development tools](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html) in the path.  Tested with SDSoC 2017.2. 
* [Xilinx USB cable](https://www.xilinx.com/products/boards-and-kits/hw-usb-ii-g.html) (or compatible device)
* Additional JTAG cable (Xilinx 14 pin)

Only required for Lynsyn Lite:
* Adjustable voltage source

Run `lynsyn_tester` and follow the on-screen instructions.
