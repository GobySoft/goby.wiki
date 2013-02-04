{{{#!GraphViz dot
digraph deb3 {
//    splines=false
        graph [ fontsize=12];
        node [ fontsize=10];
         edge [ fontsize=10 ];
  subgraph cluster_upstream {
     create_code -> create_make_install -> tag_release
     tag_release-> edit_code->tag_release
     create_code [label="Create Code" color=red];
     create_make_install [label="Create 'make install'" color=red];
     tag_release [label="Tag and provide release" color=blue];
     edit_code [label="Bug fixes and \nnew features" color=blue];
    label = "Upstream author";
  }

  subgraph cluster_packager {
      tag_release-> download_release [constraint=false, style=dotted]
     download_release -> update_changelog -> debuild -> pbuilder_build -> upload_package
     create_debian_folder->update_changelog
     create_debian_archive ->upload_package
     update_changelog [label="Update changelog" color=blue]
     create_debian_archive [label="Create debian archive" color=red]
     download_release [label="Download Release" color=blue];
     create_debian_folder [label="Create debian folder" color=red];
     debuild [label="Create debian \nsource file (.dsc)" color=blue];
     create_pbuilder_chroots [label="Create pbuilder chroot(s)" color=red];
     create_pbuilder_chroots -> pbuilder_build   
  pbuilder_build [label="Create debian binary \npackage(s) (.deb)" color=blue];
     upload_package [label="Upload package(s)" color=blue];
     label = "Debian packager";
  }

  subgraph cluster_user {
     upload_package-> apt_get_install[constraint=false style=dotted]
     configure_repos->apt_get_install 
     apt_get_install [label="Install using 'apt-get'" color=blue];
     configure_repos [label="Configure 'apt' repositories" color=red];
     label = "Debian user";
  }
}


}}}

=== General setup ===

I'm using Ubuntu 12.04. Newer versions of Ubuntu should work fine as well. Older versions of {{{pbuilder}}} and the {{{ubuntu-dev-tools}}} may not have the same functionality, so make sure you're using a fairly new version of all of these. You can usually safely install {{{ubuntu-dev-tools}}} for a newer distribution (e.g. 12.10) into 12.04. Here we will build packages for a Debian Squeeze (6) i386 machine.

 1. Install the required packages:
 {{{
sudo apt-get install ubuntu-dev-tools mini-dinstall
 }}}

 1. Grab the config files and hooks posted here:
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

 1. Add to your environmental variables (e.g. .bashrc), obviously changing to your name and email:
 {{{
export PBUILDFOLDER=$HOME/deb/pbuilder
export DEBFULLNAME="Toby Schneider"
export DEBEMAIL="tes.aubergine@gmail.com"
 }}}

 1. Create a secret key matching your name/email for signing packages:

 {{{
gpg --gen-key
 }}}
 
 The name and email in the GPG key must be an exact match to DEBFULLNAME and DEBEMAIL.


 1. Link configuration files to the relevant versions in the repository:
 {{{
cd /etc
rm pbuilderrc
ln -s $HOME/deb/dot/pbuilderrc .
cd ~/
ln -s $HOME/deb/dot/.mini-dinstall.conf .
ln -s $HOME/deb/dot/.dput.cf .
 }}}

 1. Create a basic local Debian package archive in {{{/var/cache/archive}}} so we can use this later to build packages that depend on our locally built packages
 {{{
sudo mini-dinstall -b
 }}}
 Poke around {{{/var/cache/archive}}} to see what was created.
=== Create a chroot ===

{{{
pbuilder-dist squeeze i386 create
}}}

You can use any of the Ubuntu (e.g. {{{precise}}}) or Debian (e.g. {{{wheezy}}}, see http://www.debian.org/releases/) codenames instead of {{{squeeze}}} or any of the architectures (e.g. {{{amd64, armel}}}, see http://www.debian.org/ports/) in place of {{{i386}}} to build additional chroots so you can build packages for those machines. Non-x86 processors (e.g. ARM) are emulated using [[http://wiki.qemu.org/Main_Page|qemu]].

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
hello (2.7-3) squeeze; urgency=low

  * Testing build for wiki entry. No upstream changes.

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

In order to build packages that depend on another package, the dependency needs to be built and available, either locally or in the main Debian repository. Our group has a set of projects (outside of the main Debian repository) with this dependency graph:

{{{#!GraphViz dot
digraph build {
    rankdir=LR

  {goby2 moos_ivp} -> moos 
  {lamss} ->  {goby2 moos_ivp}
  {lamss_shared lamss_dsop}-> {lamss} 

  moos_ivp [label="moos-ivp"];
  lamss_shared [label="lamss-shared"];
  lamss_dsop [label="lamss-dsop"];
}
}}}

Thus {{{moos}}} must be built first, then uploaded (locally), before building {{{goby2}}} or {{{moos-ivp}}}, which must both be built and uploaded before building {{{lamss}}} and so on.
