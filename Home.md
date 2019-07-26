# Overview
PiServer makes it easier to set up a central server that Raspberry Pis can boot from, authenticate against, and have a shared network directory. It even allows some Raspberry Pis to boot without having an SD card inserted. However, to determine what image a Pi should boot, PiServer uses DNSMasq to act as a TFTP server, which changes each Pi's root TFTP directory by looking at the TFTP request's source MAC address.

If the Pi and boot server are on different subnets, this MAC information is lost. However, due to a feature of the boot code that causes the Pi to send a request for boot files in a directory containing its serial number, we can reconstruct what the Ethernet MAC of that Pi was and redirect the request in a manner DNSMasq and Piserver understand! This patch file modifies DNSMasq to look for file requests inside of a folder that looks like a Raspberry Pi serial number and internally reformats that request to instead be the dash-separated Ethernet Mac address that Piserver uses.

# First, the really hacky way to get around subnets
Note: It's really, really, useful to have Wireshark running and capturing packets between the Pi and boot server because the Pi's onboard LEDs aren't really that useful for debugging PXE booting.

If you go to your TFTP root directory (mine's at `/var/lib/piserver/tftproot`)

