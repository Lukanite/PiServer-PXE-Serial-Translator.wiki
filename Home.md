# Overview
PiServer makes it easier to set up a central server that Raspberry Pis can boot from, authenticate against, and have a shared network directory. It even allows some Raspberry Pis to boot without having an SD card inserted. However, to determine what image a Pi should boot, PiServer uses DNSMasq to act as a TFTP server, which changes each Pi's root TFTP directory by looking at the TFTP request's source MAC address.

If the Pi and boot server are on different subnets, this MAC information is lost. However, due to a feature of the boot code that causes the Pi to send a request for boot files in a directory containing its serial number, we can reconstruct what the Ethernet MAC of that Pi was and redirect the request in a manner DNSMasq and Piserver understand! This patch file modifies DNSMasq to look for file requests inside of a folder that looks like a Raspberry Pi serial number and internally reformats that request to instead be the dash-separated Ethernet Mac address that Piserver uses.

# First, the really hacky way to get around subnets
Note: It's really, really, useful to have Wireshark running and capturing packets between the Pi and boot server because the Pi's onboard LEDs aren't really that useful for debugging PXE booting.

If you go to your TFTP root directory (mine's at `/var/lib/piserver/tftproot`), you should be able to see a bunch of symlinks in the format:
```
lrwxrwxrwx 1 root root    34 Jul 25  2018 b8-27-eb-xx-xx-xx -> /var/lib/piserver/os/.../boot
```
We know that the Pi will request a boot files with a paths like so:
```
bootcode.bin
yyxxxxxx/start.elf
yyxxxxxx/fixup.dat
```
where 'yyxxxxxx' is the Pi's serial number. You can read this using `cat /proc/cpuinfo | grep Serial`; it's the last 8 digits.

If DNSMasq doesn't find a folder for the Pi's MAC address (which it won't across subnets, since it'll likely be the MAC address of the router), it falls back to searching for the requested file in tftproot.

So the super-hacky way to do this is just to make another symbolic link (`ln -s /var/lib/piserver/os/.../boot yyxxxxxx`) containing the boot files you want for that Pi so that when DNSMasq falls back, it'll happen to have the correct folder for all of the boot files. 

But the Pi needs bootcode.bin, and doesn't specify a directory for that! So for specifically that file, we'll need to put that directly in tftproot (next to all of the boot folders) so that when DNSMasq falls back for bootcode.bin, it'll happen to be right at the root.

The TFTP root folder should end up looking something like this:
```
lrwxrwxrwx 1 root root    17 Jun 26  2018 yyxxxxxx -> /var/lib/piserver/os/.../boot
lrwxrwxrwx 1 root root    34 Jul 25  2018 b8-27-eb-xx-xx-xx -> /var/lib/piserver/os/.../boot
-rw-r--r-- 1 root root 52116 Jun 27  2018 bootcode.bin
```
(of course, replace 'yyxxxxxx' with the serial number and '...' with the actual name of your OS that you want to boot)

If that works, congrats! If not, you might have some pesky firewalls blocking packets from going one way or another. I'd recommend using Wireshark to capture the traffic to see where communication stops. You can stop here if you're lazy since it technically "works," or you can use patch DNSMasq to do this redirection automatically for you, which makes the integration seam a little less noticeable.

# Patching/Rebuilding DNSMasq
The main page for Piserver actually contains instructions on how to build DNSMasq.
To apply this patch, you should still obtain the source
```
sudo apt-get install libnetfilter-conntrack-dev libidn11-dev libgmp-dev nettle-dev liblua5.2-dev
git clone --depth 1 http://thekelleys.org.uk/git/dnsmasq.git
cd dnsmasq
```
but before running the build, download and apply the patch file:
```
patch src/tftp.c /path/to/downloaded/patch/file.patch
```
and then continue on your way.
```
debuild -uc -us
cd ..
sudo dpkg -i dnsmasq-base_*.deb dnsmasq_*.deb
```

