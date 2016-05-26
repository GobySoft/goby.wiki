#format rst

List of Broken things to fix + to do before release (Version 2.0.2)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* :strike:`DCCL`

  * :strike:`Full support for custom repeated encoding (right now repeated fields get N calls of the single codec)`

  * :strike:`Provide a basic delta-differencing codec like the DCCL v1 <max_delta> feature.`

  * :strike:`Basic CCL support via custom ID encoder to replace pREMUSCodec`

  * :strike:`Support for Protobuf message extensions? (doing this may be nasty)` will not add.

  * :strike:`Why does size() use` FieldType_:strike:`? (should use` WireType_:strike:`)`

  * :strike:`Remove unused hook framework`

* :strike:`Modem Driver`

* :strike:`AMAC`

* :strike:`Queue`

  * :strike:`Do check for Queue fields existing`

* :strike:`pAcommsHandler`

* :strike:`Liaison` 

  * :strike:`Split out liaison into modules to dynamically load`

  * :strike:`Scope needs to discard unneeded mail when paused or not in view`

* :strike:`goby::glog` 

* Documentation

  * User manual

    * -

  * Developer manual

    * Fix information about Goby-Queue

  * Provide assignment instructions for DCCL IDs

* :strike:`MOOS v1 backwards compatibility`

https://bugs.launchpad.net/goby/+bug/787896)--

    :strike:`List to do before release (Version 2.0.3)
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

    * Liaison 

    * Right click menu for copy from Liaison scope

    * goby::glog 

    * add support for redirecting` *groups* :strike:`to a different stream (not just verbosity)

  *` ApplicationBase_

    :strike:`* Split` AppBaseConfig_