=== List of Broken things to fix + to do before release (Version 2.0) ===
 * General
  * Merge acomms libraries into single {{{libgoby_acomms.so}}}
  * Merge util libraries into single {{{libgoby_util.so}}}
  * Move .proto files to live with their proper library (and do away with goby/src/protobuf and {{{libgoby_protobuf.so}}}).
  * Switch from Boost Signals to Signals2 (header file only)
 * DCCL
  * Full support for custom repeated encoding (right now repeated fields get N calls of the single codec)
  * Make DCCLCodec::validate() throw instead of return a bool on failure
  * Basic CCL support via custom ID encoder to replace pREMUSCodec
 * Modem Driver
  * Merge {{{handle_initiate_transmission}}} and {{{handle_initiate_ranging}}} into a single method ({{{handle_initiate_transmission}}}). Use goby::acomms::ModemTransmissionInit instead of goby::acomms::ModemDataInit and goby::acomms::ModemRangingRequest.
  * Pull all WHOI Micro-Modem specifics (mostly LBL) into extensions of ModemTransmissionInit, etc.
  * Switch to goby::glog instead of passing a std::ostream to the constructor.
  * Use CACST instead of TOA
 * AMAC
  * Rework to be simply a std::list<goby::acomms::ModemTransmissionInit> with a timer (instead of using a separate map of Slot objects)
  * Remove MAC_AUTO_DECENTRALIZED until we can demonstrate its robustness
  * Switch to goby::glog instead of passing a std::ostream to the constructor.
 * Queue
  * Promiscuous mode
 * pAcommsHandler
  * Add new protobuf handling capabilities
  * Fully test libtransitional DCCL1 XML compatibility
 * goby::glog 
  * add support for redirecting groups to a different stream (not just verbosity)
  * make groups use same convention for all goby modules ("goby.acomms.dccl", etc.).
