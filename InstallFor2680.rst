You will need to install version 2.0 of the Goby Underwater Autonomy Project for the Acoustic Communications & Network labs. 
Please install and verify that this code runs ''before'' coming to lab.

=== Mac OS X ===

You will probably already have some of these packages, but rerun this command to be sure:
{{{
sudo port install bzr boost fltk-devel protobuf-cpp zmq
}}}

You will need to install the Wt Web Toolkit from source since {{{port}}} doesn't have a package:
 1. Download http://prdownloads.sourceforge.net/witty/wt-3.2.0.tar.gz?download
 1. Extract:
 {{{
tar xfvz wt-3.2.0.tar.gz
 }}}
 1. Compile:
 {{{
cmake .
make
sudo make install
 }}}

Checkout (using {{{bzr}}} which has nearly the same commands as {{{svn}}}):
 {{{
cd ~   (or wherever your moos-ivp, etc. code is)
bzr co lp:~tes/goby/2.0-2.S998 goby-2.0
 }}}
Ignore this warning, as you don't need to commit to the Goby repository:
 {{{
You have not informed bzr of your Launchpad ID, and you must do this to
write to Launchpad or access private data.  See "bzr help launchpad-login".
 }}}

Compile 
 {{{
cd goby-2.0
./build.sh
 }}}

Add {{{goby-2.0/bin}}} to your path.

Check that you have these applications:
{{{
which pAcommsHandler goby_liaison moos_gateway_g
}}}
should give you something like:
{{{
/Users/tes/goby-2.0/bin/pAcommsHandler
/Users/tes/goby-2.0/bin/goby_liaison
/Users/tes/goby-2.0/bin/moos_gateway_g
}}}

=== Linux (Ubuntu) ===


=== Linux (Other) ===
