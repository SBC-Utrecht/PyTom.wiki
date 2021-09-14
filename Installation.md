## General setup



## Setting up on WSL2

(Tested on Ubuntu 20.04 on WSL2. Computers needs Windows 10 pro with the HyperV option.)

Start by following the default installation intructions for installing on Linux using Conda environments.

### Using the GUI on WSL2

You need to run an x11 server on Windows and forward it to WSL2. We tested it with VcXsrv X server.

We followed this guide for setting up the connection: [x11 forwarding on WSL2](https://newbedev.com/how-to-set-up-working-x11-forwarding-on-wsl2)

The general steps are:
* Add the following to your ~/.bashrc: \
`export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0` \
`export LIBGL_ALWAYS_INDIRECT=1`
* Enable Public Access on your X11 server for Windows (important to add the instruction from the guide here to limit full public access for security)
* Add a separate inbound rule for TCP port 6000 to the windows firewall in order to allow WSL access to the X server, as described by the wsl-windows-toolbar-launcher people.
* When launching the VcXsrv server its important to check the box to Disable Access Control.

