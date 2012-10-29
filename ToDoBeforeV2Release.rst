=== List of Broken things to fix + to do before release (Version 2.0) ===
 * General 
  * Provide more binary encoding / decoding functions (for bit-strings "101010110", etc.)
  * Provide assignment instructions for DCCL IDs
 * DCCL
  * --(Full support for custom repeated encoding (right now repeated fields get N calls of the single codec))--
  * --(Provide a basic delta-differencing codec like the DCCL v1 <max_delta> feature.)--
  * --(Basic CCL support via custom ID encoder to replace pREMUSCodec)--
  * --(Support for Protobuf message extensions? (doing this may be nasty))-- will not add.
  * --(Why does size() use FieldType? (should use WireType))--
  * Remove unused hook framework
 * Modem Driver
 * AMAC
 * Queue
  * Do check for Queue fields existing
 * pAcommsHandler
 * Liaison 
  * Right click menu for copy from Liaison scope
  * Split out liaison into modules to dynamically load
  * --(Scope needs to discard unneeded mail when paused or not in view)--
 * goby::glog 
  * add support for redirecting ''groups'' to a different stream (not just verbosity)
 * Documentation
  * User manual!
  * Add binary encoding information for Default algorithms
  * Update large UML models
 * MOOS v1 backwards compatibility
 * ApplicationBase
  * Split AppBaseConfig into separate messages comprising the C++ classes they belong to
https://bugs.launchpad.net/goby/+bug/787896
 
