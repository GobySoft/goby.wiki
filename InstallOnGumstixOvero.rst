This walk-through teaches you how to set up Debian on an embedded ARM computer, the Gumstix Overo. If you already have a working Linux distribution on your Gumstix and want only to install Goby, you may want to skip straight to InstallFromSource.

=== Formatting conventions ===

This wiki entry uses a few conventions to prevent confusion.

 * Commands intended to be typed into the ''host'' will be formatted as such:
 {{{
# host
pwd
ls *
}}}
 * Commands intended to be typed into the ''gumstix'' will be formatted as such: 
 {{{
# gumstix 
pwd
ls *
}}}
 * Where no {{{# host}}} or {{{# gumstix}}} is given, {{{# host}}} is assumed.

=== Other useful websites ===

 * http://paul-strefling.blogspot.com/2011/06/installing-debian-on-gumstix-overo.html: These instructions are adapted from this post on the blog Necessarily Complicated. Many thanks to that post and you may find it helpful as well.
 * http://www.gumstix.org: Official Gumstix Software Page
 * http://wiki.gumstix.org/index.php?title=Main_Page: Gumstix User Wiki


=== Hardware you need ===

 * A computer, the ''host'', capable of running Debian (virtual machine is fine).
 * A [[https://www.gumstix.com/store/index.php?cPath=33|Gumstix Overo COM]] and [[https://www.gumstix.com/store/index.php?cPath=40|expansion board]]. I'm using the Tobi expansion board and Overo "Water", which is separately or as a [[https://www.gumstix.com/store/product_info.php?products_id=251|kit]].
 * A micro-SD card. I'm using a [[http://www.amazon.com/Transcend-microSDHC-TS32GUSDHC4E-Frustration-Free-Packaging/dp/B0056TYX8U/ref=sr_1_1?ie=UTF8&qid=1320772984&sr=8-1|Transcend 32GB]] card, which is the largest available size in SDHC.

=== Software we will install ===

 * Official Gumstix bootloaders and kernel (2.6.39) image:  [[attachment:MLO]], [[attachment:u-boot.bin]], [[attachment:uImage]].
 * Debian 6 ''squeeze'' which was the ''stable'' release at the time of this writing. The architecture is ''[[http://wiki.debian.org/ArmEabiPort|armel]]''. We'll be making use of the [[http://www.emdebian.org/|Emdebian]] ''grip'' distribution which provides some tools and a subset of packages adapted from ''squeeze'' to use less disk space. We'll also be getting some packages from the main ''squeeze'' repository as well.

=== Setup: Host ===

I'm using Xubuntu 11.10 as the host machine distribution. You need to use a new Debian or Debian-derivative (Ubuntu, Mint, etc.) as your host. This can be a virtual machine for most of the setup.

Required packages:

{{{
sudo apt-get install 

=== Partition the SD Card ===

You may need to perform this step on a non-virtual Linux computer to get direct access to the SD card (though USB SD card readers may work in a virtual machine).

I will walk through one way of formatting the SD card. Further details of formatting the SD card for the Gumstix are available on their website: http://www.gumstix.org/create-a-bootable-microsd-card.html.

You will need two partitions (you can probably have more if you want): 

 1. a 64 MB fat32 (vfat) partition for the bootloaders and kernel. (I'm calling this "boot", as does Gumstix). 
 2. an ext3 partition for the filesystem ("/") that uses the remaining space on the card. (I'm calling this "rootfs", as does Gumstix).

I prefer {{{gparted}}} for partition editing, which you can get with 
{{{
sudo apt-get install gparted
}}}

The SD card is usually seems to usually be {{{/dev/mmcblk0}}}, so I'll assume that's what it is here. 

 1. {{{
sudo gparted
}}}
 1. Locate the SD card {{{/dev/mmcblk0}}}
 1. Unmount and delete any existing partitions (be sure you have the SD card, not another drive!)
 1. Add the two partitions mentioned above.
 1. Set the "boot" flag on the fat32 partition.

When you're done, the SD card should look something like this:

{{attachment:gparted.png}}


=== Copy the Gumstix Bootloader and Kernel ===

Download the relevant boot files (which are attached to this page, originally from http://cumulus.gumstix.org/images/angstrom/factory/2011-08-30-1058/):

 * a x-loader binary image e.g. MLO [[attachment:MLO]]
 * a u-boot bootloader binary image e.g. u-boot.bin, [[attachment:u-boot.bin]]
 * a kernel binary image e.g. uImage, [[attachment:uImage]].

The copying '''order matters'''!

{{{
sudo cp MLO /media/boot
sudo cp u-boot.bin /media/boot
sudo cp uImage /media/boot
}}}

=== Test using the Gumstix Angstrom distribution (optional) ===

If you'd like to make sure your Gumstix hardware setup is working before creating the Debian filesystem, you can use the default Angstrom distribution that Gumstix provides. To do so:

 1. Download  [[attachment:omap3-desktop-nand-image-overo-booted.tar.bz2]] 
 1. {{{ 
cd /media/rootfs
sudo tar xfj /path/to/omap3-desktop-nand-image-overo-booted.tar.bz2
}}}
 1. {{{ls}}} should show:
 {{{
bin   dev  home  linuxrc  mnt   sbin  tmp  var
boot  etc  lib   media    proc  sys   usr
}}}
 1. {{{ 
sudo umount /media/boot
sudo umount /media/rootfs
}}}
 1. Remove the SD card from the host and insert into the Gumstix.
 1. Attach the mini USB-B to USB-A cable from the Console port on the Tobi board to the host. A USB serial device (e.g. {{{/dev/ttyUSB0}}}) will be created on the host.
 1. Start a serial console on the host 
 {{{
picocom /dev/ttyUSB0 -b 115200
}}}
 1. Power on the Gumstix.
 1. The Gumstix should boot via the serial console. Username is ''root'' with no password.
 1. When you are done, power off the Gumstix, remove the SD card and reinsert into the host. Carefully clear the rootfs to prepare for the Debian installation:
 {{{
 sudo rm -rf /media/rootfs/*
}}}
=== Create a Emdebian root filesystem on the host ===

 * Pick a folder to work from, e.g. {{{~/gumstix/emdebian}}}.
