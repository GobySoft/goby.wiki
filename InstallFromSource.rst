## page was renamed from OtherLinuxInstall
These instructions are for installing Goby from source code for developers, users of distributions without a Goby package, and generally ambitious individuals.

=== Get Code ===

Please download or checkout the code using bazaar.

==== Download ====

 * Download the latest release from either version series 1.1 or 2.0: https://launchpad.net/goby/+download

 * Uncompress the tar.gz file:
 {{{
tar -xfvz goby*.tgz 
 }}}


==== VCS Access (bazaar) ====

If you are a Goby developer or want the cutting edge version of Goby, use these instructions here.
Please note that this code is likely to contain bugs.

 * Install bazaar (bzr) version control system: http://wiki.bazaar.canonical.com/Download
 * Check out a branch of the goby project ({{{lp:goby/1.1}}} is the current stable series, {{{lp:goby/2.0}}} is in beta, see https://code.launchpad.net/goby for other branches):
  * Read-only:
  {{{
bzr checkout lp:goby/1.1
  }}}
  or 
  {{{
bzr checkout lp:goby/2.0
  }}}
  (Please note that the following message that is displayed by bzr is ''not'' an error, as you are only attempting to gain read access to goby (not write): {{{You have not informed bzr of your Launchpad ID, and you must do this to write to Launchpad or access private data. See "bzr help launchpad-login".}}} )
  * Read / write (developers of goby):
   * Register or login to launchpad: <https://launchpad.net/goby/+login>
   * Contact <https://launchpad.net/~tes> for access to the goby project
   * Let bzr know your launchpad id (replacing tes with your new launchpad id):
   {{{ 
bzr launchpad-login tes 
   }}}
   * Checkout a copy of goby (trunk):
   {{{
bzr checkout lp:goby 
   }}}

=== Configure, Compile, and Install ===

 * Satisfy third-party library dependences (boost, etc.):
  * Ubuntu (Goby Version 2):
  {{{
cd goby; sudo make -f DEPENDENCIES ubuntu-suggested
  }}}
  * Debian (Goby Version 2):
  {{{
cd goby; sudo make -f DEPENDENCIES debian-suggested
  }}}
  * Ubuntu/Debian (Goby Version 1):
  {{{
cd goby; sudo ./DEPENDENCIES 
  }}}

  * Everyone else:
  {{{
cd goby; less DEPENDENCIES 
  }}}

---- /!\ '''Edit conflict - other version:''' ----
 * Compile* to {{{goby/bin}}}, {{{goby/lib}}}, and {{{goby/include}}}:
  {{{
cd goby; ./build.sh 

---- /!\ '''Edit conflict - your version:''' ----
 * Compile* to {{{goby/bin}}}, {{{goby/lib}}}, and {{{goby/include}}}:
  {{{
cd goby; ./build.sh 

---- /!\ '''End of edit conflict''' ----
  }}}
 * To install to {{{/usr/local}}} (optional):
  {{{

---- /!\ '''Edit conflict - other version:''' ----
sudo ./build.sh install

---- /!\ '''Edit conflict - your version:''' ----
sudo ./build.sh install

---- /!\ '''End of edit conflict''' ----
  }}}
 * To install to some other location (e.g. /home/me/test/usr)
  {{{

---- /!\ '''Edit conflict - other version:''' ----
GOBY_CMAKE_FLAGS="-DCMAKE_INSTALL_PREFIX=/home/me/test/usr" ./build.sh

---- /!\ '''Edit conflict - your version:''' ----
GOBY_CMAKE_FLAGS="-DCMAKE_INSTALL_PREFIX=/home/me/test/usr" ./build.sh

---- /!\ '''End of edit conflict''' ----
  }}}
 * To compile with four jobs (make -j4)
  {{{

---- /!\ '''Edit conflict - other version:''' ----
./build.sh -j4

---- /!\ '''Edit conflict - your version:''' ----
./build.sh -j4

---- /!\ '''End of edit conflict''' ----
  }}}
   or 
  {{{

---- /!\ '''Edit conflict - other version:''' ----
GOBY_MAKE_FLAGS="-j4" ./build.sh

---- /!\ '''Edit conflict - your version:''' ----
GOBY_MAKE_FLAGS="-j4" ./build.sh

---- /!\ '''End of edit conflict''' ----
  }}}
 * To compile with debug symbols 
  {{{

---- /!\ '''Edit conflict - other version:''' ----
GOBY_CMAKE_FLAGS="-DCMAKE_BUILD_TYPE=Debug" ./build.sh

---- /!\ '''Edit conflict - your version:''' ----
GOBY_CMAKE_FLAGS="-DCMAKE_BUILD_TYPE=Debug" ./build.sh

---- /!\ '''End of edit conflict''' ----
  }}}
 * Display all available CMake flags (to be set with GOBY_CMAKE_FLAGS="-DSOME_FLAG=ON")
  {{{
cmake -LAH goby/build
  }}}
 * Optionally enable / disable building of components (such as examples and tools) and fine tuning of build system:
  {{{
sudo apt-get install cmake-gui 
cmake-gui goby/build 
  }}}

* In some versions of Goby, {{{build.sh}}} is named {{{BUILD}}}. This was renamed in later revisions to avoid name conflicts with the directory {{{build}}} on case-insensitive filesystems.
