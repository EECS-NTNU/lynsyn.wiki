The lynsyn_tester program is used to perform all initialization tasks required after production:
* Flash firmware
* Initialize nonvolatile memory
* Calibrate sensors

# Prerequisites

## Sensor Calibration

When only doing sensor calibration, the following is needed:

* Adjustable current source
* Adjustable voltage source (only for Lynsyn Lite)

## Complete Reinitialisation of the Board

If doing the complete process with all tests and flashing of FPGA and MCU, the following will be needed:

For both Lynsyn versions:
* [SiLabs Simplicity Commander](https://www.silabs.com/products/mcu/programming-options) in the path.
* [EFM32 starter kit or development kit](https://www.silabs.com/products/development-tools/mcu/32-bit) capable of programming external devices
* Multimeter
* Adjustable current source

Only required for Lynsyn Original:
* [Xilinx FPGA development tools](https://www.xilinx.com/products/design-tools/software-zone/sdsoc.html) in the path.  Tested with SDSoC 2017.2. 
* [Xilinx USB cable](https://www.xilinx.com/products/boards-and-kits/hw-usb-ii-g.html) (or compatible device)

Only required for Lynsyn Lite:
* Adjustable voltage source

# Running

Run lynsyn_tester in the following way:

`lynsyn_tester` for Lynsyn Lite

`lynsyn_tester -b 2` for Lynsyn Original

Then follow the on-screen instructions. 
