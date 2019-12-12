The lynsyn_sampler can be used to do measurements from the command line.  Results are saved to a CSV file.

# Usage

This tool is used from the command line.  Explanation of all command line options are shown when entering the following:

`$ lynsyn_sampler --help`

# Examples

* `lynsyn_sampler -d 10`

Samples power sensors for 10 seconds.  No JTAG sampling.  Data is stored in output.csv. 

* `lynsyn_sampler -c 0xf -s 0x10324 -e 0x12800 -o data.csv`

Samples power sensors and program counter over JTAG for the first four cores, starting at address 0x10324 and ending at address 0x12800.  Data is stored in data.csv. 




