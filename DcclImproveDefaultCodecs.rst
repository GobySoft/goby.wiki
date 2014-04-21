discussion for the blueprint https://blueprints.launchpad.net/dccl/+spec/dccl-improve-default-codecs

Primary rationale: the repeated field implementation in v2 is quite inefficient when you want max_repeat to be any reasonable size. Also, the optional embedded message codec in v2 is buggy:  https://bugs.launchpad.net/dccl/+bug/1181026

These changes break the v2 wire protocol so users must opt in explicitly by setting {{{option (dccl.msg).codec_version = 3}}} in the root DCCL message. Previous messages will function as before (using the v2 codecs).

Improvements thus far:
 1. v3::!DefaultMessageCodec uses a presence bit for optional fields (so one bit = false is used if the field is not set, one bit = true plus the children sizes are used if the field is set). This fixes the v2 buggy behavior of optional embedded message that had required children: https://bugs.launchpad.net/dccl/+bug/1181026
 1. Updated all the v3 repeated codecs that use !TypedFieldCodec as the base class; i.e. use the !FieldCodecBase default implementations of the following methods:
{{{
        virtual void any_encode_repeated(Bitset* bits, const std::vector<boost::any>& wire_values);
        virtual void any_decode_repeated(Bitset* repeated_bits, std::vector<boost::any>* field_values);
        virtual void any_pre_encode_repeated(std::vector<boost::any>* wire_values,
                                             const std::vector<boost::any>& field_values);
        virtual void any_post_decode_repeated(const std::vector<boost::any>& wire_values,
                                              std::vector<boost::any>* field_values);
        virtual unsigned any_size_repeated(const std::vector<boost::any>& wire_values);
        virtual unsigned max_size_repeated();
        virtual unsigned min_size_repeated();
}}}
 These codecs will now use an integer (sized for min = 0, max = {{{(dccl.field).max_repeat}}}) indicating the number of elements present in the repeated field, N. This size integer is inserted before (i.e. in the lower bits) the N copies of the encoded field. This will greatly reduce the space used when max_repeat is larger than N.

Improvements to do:
 1. v3::!DefaultStringCodec should use the same idea as the new repeated codecs for the length of the string, rather than being fixed at a maximum of 255.
