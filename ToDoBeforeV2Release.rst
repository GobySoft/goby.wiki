=== List of Broken things to fix + to do before release (Version 2.0) ===
 * General
  * Provide more binary encoding / decoding functions (for bit-strings "101010110", etc.)
 * DCCL
  * Full support for custom repeated encoding (right now repeated fields get N calls of the single codec)
  * Provide a basic delta-differencing codec like the DCCL v1 <max_delta> feature.
  * Basic CCL support via custom ID encoder to replace pREMUSCodec
 * Modem Driver
 * AMAC
 * Queue
  * Promiscuous mode
 * pAcommsHandler (broken)
  * Add new protobuf handling capabilities
  * Fully test libtransitional DCCL1 XML compatibility
  * Faster than realtime Modem simulator
 * Liaison 
  * Check for Wt package
  * Right click menu for copy from Liaison scope
 * goby::glog 
  * add support for redirecting ''groups'' to a different stream (not just verbosity)
 * Documentation
  * Add binary encoding information for Default algorithms
  * Update large UML models
https://bugs.launchpad.net/goby/+bug/787896
 
