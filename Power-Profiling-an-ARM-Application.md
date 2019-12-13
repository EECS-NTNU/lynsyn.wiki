# Introduction

This guide is a short tutorial on how to perform power profiling of an embedded application.  You should first read the [[General Power Measurements]] guide, as it will provide useful background. 

In addition to perform power measurements, as was done in the [[General Power Measurements]] guide, Lynsyn can also at the same time perform program counter (PC) measurements of the system being measured.  This makes it possible to correlate the power measurements with the application source code, and thus see which parts of the application is responsible for the energy consumption. 

# Tool Configuration

JTAG PC sampling requires that the Lynsyn board knows about the JTAG chain on the board it is measuring.  Most of the information is automatically probed by Lynsyn, but some properties of the devices on the JTAG chain can not be automatically determined.  Those must, therefore, be specified by the user through a config file.  The provided config file already has information about several common devices, but if your system has extra devices not present in the provided config file, information about these must be entered. 

See [[JTAG device list]] for more information on this.

# Connecting Lynsyn Lite

![Lynsyn Lite Connected](images/lynsyn_connected.png)

Lynsyn Lite must be connected to the target system in order to power profile an application.  See the figure above.  Connect the GND port to 0V (GND) on the target power supply.  Cut the positive power supply cable you want to measure and route it through the + to - connection of a power sensor on Lynsyn Lite.

This is sufficient to just measure power on a target system.  If it is also desirable to correlate the measurements with the application source code, JTAG must also be connected.  Connect the target JTAG port on Lynsyn Lite to the JTAG connector on the target system.  This might require an adapter if the target board uses a JTAG connector different from the ARM 20 pin connector. 

# Power Profiling an Application

Open the lynsyn_viewer application by pressing Alt-F2 and then typing lynsyn_viewer.  The following window should appear:

![Lynsyn Viewer](images/lynsyn_viewer.png)

Press the "Profile" toolbar button.  If Lynsyn was correctly connected and the target platform is turned on, the following window will appear:

![Profile Dialog](images/profile_dialog_lite.png)

To just run power measurements, specify a time duration and unselect "Use breakpoints" and unselect all cores.  Then press "OK".  This is, however, not exploiting the full potential of the Lynsyn.  To do a full application power profile with a specified start and stop, do the following:

* Select "Use Breakpoints"
* Fill in a start breakpoint.  One possibility is "main", which will then start profiling at the start of the application.
* Fill in a stop breakpoint.  One possibility is "_exit", which will stop profiling at the end of the application.
* Fill in the name (and path) of the elf file of the application you want to profile.
* Select the CPU core(s) where the application will be running.

Press OK. Lynsyn will now monitor the target and wait until the target reaches the start breakpoint.  Manually start the application on the target and lynsyn will start sampling.  When the application exits, lynsyn will stop sampling and the lynsyn_viewer will show the profile data:

![Profile graph](images/profile_graph.png)

Here you will see the entire profile run, with a power graph on top and the active functions of the application on the bottom.  Use the mouse scroll wheel together with modifier keys on the keyboard (shift, alt, control) to zoom or adjust different aspects of the graph.  Use the mouse and click-and-drag a region to zoom in on that region.  Left click a point to get point data in the status bar.  Use right mouse button to view the entire dataset. 

