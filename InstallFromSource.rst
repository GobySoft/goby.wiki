#format rst

These instructions are for installing Goby from source code for developers, users of distributions without a Goby package, and generally ambitious individuals.

Get Code
~~~~~~~~

Please download or checkout the code using bazaar. Currently, version 2.1 is the preferred stable series for new projects.

Download
::::::::

* Download the latest release: https://launchpad.net/goby/+download

* Uncompress the tar.gz file:

  ::

     tar -xfvz goby*.tgz

VCS Access (bazaar)
:::::::::::::::::::

If you are a Goby developer or want the cutting edge version of Goby, use these instructions here. Please note that this code is likely to contain bugs.

* Install bazaar (bzr) version control system: http://wiki.bazaar.canonical.com/Download

* Check out a branch of the goby project:

  * Read-only:

    ::

       bzr checkout lp:goby/2.1

    (Please note that the following message that is displayed by bzr is *not* an error, as you are only attempting to gain read access to goby (not write): ``You have not informed bzr of your Launchpad ID, and you must do this to write to Launchpad or access private data. See "bzr help launchpad-login".`` )

  * Read / write (developers of goby):

    * Register or login to launchpad: <https://launchpad.net/goby/+login>

    * Contact <https://launchpad.net/~tes> for access to the goby project

    * Let bzr know your launchpad id (replacing tes with your new launchpad id):

      ::

         bzr launchpad-login tes

    * Checkout a copy of goby (trunk):

      ::

         bzr checkout lp:goby

Configure, Compile, and Install
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Goby uses CMake_ to configure its build environment. If you are comfortable using ``cmake``, go ahead and use it as normal. If you have never used CMake, you can build Goby using the provided scripts as explained in this section:

* Install DCCL3: See http://libdccl.org/

* Satisfy additional third-party library dependences (boost, etc.):

  * Ubuntu: 

    ::

       cd goby; sudo ./DEPENDENCIES ubuntu

     

  * Debian: 

    ::

       cd goby; sudo ./DEPENDENCIES debian

     

  * Everyone else: install Boost_ and `Google Protocol Buffers`_. If you need more functionality read the ``DEPENDENCIES`` to see what packages to install on your system.

* Compile* to ``goby/bin``, ``goby/lib``, and ``goby/include``:

   

    ::

       cd goby; ./build.sh

* To install to ``/usr/local`` (optional):

   

    ::

       sudo ./build.sh install

* To install to some other location (e.g. /home/me/test/usr)

   

    ::

       GOBY_CMAKE_FLAGS="-DCMAKE_INSTALL_PREFIX=/home/me/test/usr" ./build.sh install

* To compile with four jobs (make -j4)

   

    ::

       ./build.sh -j4

      or 

    ::

       GOBY_MAKE_FLAGS="-j4" ./build.sh

* To compile with debug symbols 

   

    ::

       GOBY_CMAKE_FLAGS="-DCMAKE_BUILD_TYPE=Debug" ./build.sh

* Display all available CMake flags (to be set with GOBY_CMAKE_FLAGS="-DSOME_FLAG=ON")

   

    ::

       cmake -LAH goby/build

* Optionally enable / disable building of components (such as examples and tools) and fine tuning of build system:

   

    ::

       sudo apt-get install cmake-gui
       cmake-gui goby/build

* In some versions of Goby, ``build.sh`` is named ``BUILD``. This was renamed in later revisions to avoid name conflicts with the directory ``build`` on case-insensitive filesystems.

.. ############################################################################

.. _CMake: http://www.cmake.org/

.. _Boost: http://www.boost.org/

.. _Google Protocol Buffers: http://code.google.com/p/protobuf/

