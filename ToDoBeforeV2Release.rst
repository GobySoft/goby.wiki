=== List of Broken things to fix + to do before release (Version 2.0) ===
 * General
 * DCCL
  * Full support for custom repeated encoding (right now repeated fields get N calls of the single codec)
  * Provide a basic delta-differencing codec like the DCCL v1 <max_delta> feature.
  * Basic CCL support via custom ID encoder to replace pREMUSCodec
 * Modem Driver
 * AMAC
 * Queue
  * Promiscuous mode
 * pAcommsHandler
  * Add new protobuf handling capabilities
  * Fully test libtransitional DCCL1 XML compatibility
 * goby::glog 
  * add support for redirecting groups to a different stream (not just verbosity)
  * make groups use same convention for all goby modules ("goby.acomms.dccl", etc.).
 * Documentation
  * Add binary encoding information for Default algorithms
  * Update large UML models
