## page was renamed from InstallFor2S998
You will need to install version 2 of the Goby Underwater Autonomy Project for the Acoustic Communications & Network labs. 
Please install and complete all the stops listed here ''before'' coming to lab.

Pick the instructions that match your machine:

=== Mac OS X ===

 1. You will probably already have some of these packages, but rerun this command to be sure:
 {{{
sudo port install bzr boost fltk-devel protobuf-cpp zmq picocom
 }}}

 1. You will need to install the Wt Web Toolkit from source since {{{port}}} doesn't have a package:
  * Download http://sourceforge.net/projects/witty/files/wt/3.2.3/wt-3.2.3-rc2.tar.gz
  * Extract:
  {{{
tar xfvz wt-3.2.0.tar.gz
  }}}
  * Compile:
  {{{
cmake .
make
sudo make install
  }}}

 1. Go to the [[#All|All]] section below and complete the steps described there.

=== Linux (Ubuntu) ===

 1.#1 Install the packages required to build Goby
 {{{
sudo add-apt-repository ppa:goby-dev/ppa
 }}}

 1. '''Lucid (10.04) only (skip this step for all newer versions)''': Edit (as root, e.g. {{{sudo emacs}}}) the file {{{/etc/apt/sources.list.d/goby-dev-ppa-lucid.list}}} to add the {{{deb-src}}} line:
 {{{
deb-src http://ppa.launchpad.net/goby-dev/ppa/ubuntu lucid main
 }}}

 1.
 {{{
sudo apt-get update -qq
sudo apt-get build-dep goby2
 }}}

 1. Go to the [[#All|All]] section below and complete the steps described there.

=== Linux (Other) ===

 1.#1 You will need to install
  * [[http://code.google.com/p/protobuf/|Google Protocol Buffers]] (newest version is fine)
  * [[http://www.boost.org/|Boost]] (newest version is fine)
  * [[http://www.webtoolkit.eu/wt|Wt]] (newest version is fine)
  * [[http://www.zeromq.org/|ZeroMQ]] (version 2.1)

 The Goby DEPENDENCIES script (http://bazaar.launchpad.net/~goby-dev/goby/2.0/view/head:/DEPENDENCIES) may be helpful. Ask me if you have trouble.

 1. Go to the [[#All|All]] section below and complete the steps described there.

=== All ===


 1.#1 Checkout (using {{{bzr}}} which has nearly the same commands as {{{svn}}}):
 {{{
cd ~   (or wherever your moos-ivp, etc. code is)
bzr co lp:~tes/goby/2.0-2.680 goby
 }}}
 1. Ignore this warning, as you don't need to commit to the Goby repository:
 {{{
You have not informed bzr of your Launchpad ID, and you must do this to
write to Launchpad or access private data.  See "bzr help launchpad-login".
 }}}

 1. Compile 
 {{{
cd goby
./build.sh
 }}}

 1. Add {{{~/goby/bin}}} to your path.

 1. Check that you have these applications:
 {{{
which pAcommsHandler goby_liaison moos_gateway_g 
 }}}
 should give you something like:
 {{{
/Users/tes/goby/bin/pAcommsHandler
/Users/tes/goby/bin/goby_liaison
/Users/tes/goby/bin/moos_gateway_g
 }}}
