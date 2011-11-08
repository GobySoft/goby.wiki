This walk through is focused on installing [[http://www.debian.org/|Debian]] 6 ''Squeeze'' which was the ''stable'' release at the time of this writing. The architecture is ''[[http://wiki.debian.org/ArmEabiPort|armel]]''. We'll be making use of the [[http://www.emdebian.org/|Emdebian]] ''Grip'' distribution which provides some tools and a set of smaller packages from ''Squeeze''. We'll also be getting some packages from the main ''Squeeze'' repository as well.

These instructions are adapted from [[http://paul-strefling.blogspot.com/2011/06/installing-debian-on-gumstix-overo.html|this post]] on the blog Necessarily Complicated. Many thanks to that post and you may find it helpful as well. Also, the [[http://www.gumstix.org|Official Gumstix Page]] and [[http://wiki.gumstix.org/index.php?title=Main_Page|User Wiki]] are required resources to know about.

== Hardware you need ==

 * A computer, the ''host'', capable of running Debian (virtual machine is fine)
 * A [[https://www.gumstix.com/store/index.php?cPath=33|Gumstix Overo COM]] and [[https://www.gumstix.com/store/index.php?cPath=40|expansion board]]. I'm using the Tobi expansion board and Overo "Water", which is separately or as a [[https://www.gumstix.com/store/product_info.php?products_id=251|kit]].
 * A micro-SD card. I'm using a [[http://www.amazon.com/Transcend-microSDHC-TS32GUSDHC4E-Frustration-Free-Packaging/dp/B0056TYX8U/ref=sr_1_1?ie=UTF8&qid=1320772984&sr=8-1|Transcend 32GB]] card, which is the largest available size in SDHC.

== Setup: Host ==

I'm using Ubuntu 11.10 as the host machine distribution. You need to use a new Debian or Debian-derivative (Ubuntu, Mint, etc.) as your host. This can be a virtual machine, as I am using.

== Partition the SD Card ==

I will walk through one way of formatting the SD card. Further details of formatting the SD card for the Gumstix are available on their website: http://www.gumstix.org/create-a-bootable-microsd-card.html.

You will need two partitions (you can probably have more if you want): 

 1. a 64 MB fat32 (vfat) partition for the bootloaders and kernel. 
 2. an ext3 partition for the filesystem ("/") that uses the remaining space on the card.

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
 1. Add the two partitions mentioned above
 1. Set the "boot" flag on the fat32 partition


== Copy the Gumstix Bootloader and Kernel ==

http://cumulus.gumstix.org/images/angstrom/factory/2011-08-30-1058/

'''Order matters'''!

{{{
sudo cp MLO /media/boot
sudo cp u-boot.bin /media/boot
sudo cp uImage /media/boot
}}}

== Test using the Gumstix Angstrom distribution (optional) ==


== Create a Emdebian root filesystem on the host ==
