=== General setup ===

I'm using Ubuntu 12.04. Newer versions of Ubuntu should work fine as well. Older versions of {{{pbuilder}}} and the {{{ubuntu-dev-tools}}} may not have the same functionality, so make sure you're using a fairly new version of all of these. You can usually safely install {{{ubuntu-dev-tools}}} for a newer distribution (e.g. 12.10) into 12.04.

Grab the config files and hooks posted here:
{{{
bzr branch lp:~tes/junk/deb ~/deb
}}}

I'm assuming you have the {{{deb}}} folder in {{{$HOME}}} ({{{~}}}). If you put it elsewhere, it's up to you to change all the configuration files and scripts appropriately.

Let's examine the folders included in this package:
 * {{{dot}}} - contains various configuration files ("." files). Use {{{ls -a}}} to see them all.
 * {{{hook.d}}} - pbuilder hooks. These are extra scripts that are invoked during parts of the pbuilder build process. See [[http://manpages.ubuntu.com/manpages/lucid/man8/pbuilder.8.html|man pbuilder]] for more information.
 * {{{pbuilder}}} - contains the generated root filesystems ({{{.tgz}}}) and built packages ({{{.deb}}}).
 * {{{scripts}}} - various miscellaneous scripts
 * {{{src}}} - folder to put your source code to build.

Add to your environmental variables (e.g. .bashrc):
{{{
export PBUILDFOLDER=$HOME/deb/pbuilder
}}}

Link configuration files to the relevant versions in the repository:
{{{
cd /etc
rm pbuilderrc
ln -s $HOME/deb/dot/pbuilderrc .
cd ~/
ln -s $HOME/deb/dot/.mini-dinstall.conf .
ln -s $HOME/deb/dot/.dput.cf .
}}}

=== Create a chroot ===

{{{
pbuilder-dist squeeze i386 create
}}}

=== Build a Package ===

To build a source package that already has the {{{debian}}} configuration, do the following:
 1. Grab some source package that exists already in Ubuntu: 
 {{{
cd ~/deb/src
apt-get source hello
 }}}
 1. Update the changelog for your build:
 {{{
cd hello-*/debian
dch -i
 }}}
 
 Add an entry something like this (it's important to understand how Debian version numbers work: see http://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Version. In generally, it's alphanumeric, but with {{{~}}} counting ''before'' anything else.):

 {{{
hello (2.7-3) stable; urgency=low

  * Testing build for squeeze

 -- Toby Schneider <tes.aubergine@gmail.com>  Wed, 23 Jan 2013 16:20:08 -0500
 }}}

 1. Create the source package in {{{~/deb/src}}}:
 {{{
debuild -S
 }}}
 1. Build the source in the chroot:
 {{{
cd ~/deb/src
pbuilder-dist squeeze i386 build hello_2.7-3.dsc
 }}}

At this point, the binary package is created in {{{~/deb/pbuilder/squeeze-i386_result}}}. You can install it with {{{dpkg -i hello_2.7-3_i386.deb}}}, but normally people want to use {{{apt-get}}} to grab the package from a Debian repository, which is what we'll cover in the next section.

=== Publishing a Package ===

Coming soon!
