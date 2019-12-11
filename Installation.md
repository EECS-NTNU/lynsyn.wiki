This page describes the necessary steps for installing the software.  

Installation will require the use of the Linux terminal (command line).  This guide will assume you are using Ubuntu 18.04 LTS with KDE (also known as Kubuntu 18.04).  If using any other version of ubuntu, some differences from this guide are likely.

# Open a Terminal

Any terminal application can be used.  To use the default KDE terminal, do the following:

Press Alt-F2 to open up the search box:

![Search box](images/searchbox.png)

Type in "konsole" and press enter.  The following window appears:

![Konsole](images/konsole.png)

# Install Dependencies

Install the dependencies by entering the following command:

`sudo apt install qt5-default libusb-1.0 git`

You will need to have sudo (super user) permissions to do this.  Make sure to answer Y to any questions.

# Download Source Code

Then download the source code by entering the following command:

`git clone https://github.com/tulipp-eu/tulipp-tool-chain.git`

# Compile

1. Go to the source directory:

`cd tulipp-tool-chain/power_measurement_utility/`

2. Enter the following commands:

`make`

# Install

Install the software to your system by entering the following command:

`sudo make install`

