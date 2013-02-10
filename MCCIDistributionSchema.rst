= MCCI: Distribution Schemas =

A "Distribution Schema" describes the data that will be shared over the MCCI network.

== Motivation ==

=== Efficiency ===

The single greatest reason for a distribution schema is to save bandwidth and processing time.  Rather than using variable-length strings, fixed-length integer IDs are sent in [[MCCIWireProtocol|messages]] and converted to their string equivalents when needed for logging or debugging.  


=== Collaboration ===

The current trend in robotics development is increased collaboration -- separate components being designed by separate groups and later integrated to form a single system.  


== Implementation ==

The data distribution is implemented as an SQLite database with the following tables:

|||||| '''Variable'''||
|| variable_id || unsigned integer ||||
|| name || string ||||
|| category_id || unsigned integer || category.category_id ||
|| protobuf || (identifier) || Pointer to protobuf definition ||
|| datatype || (identifier) || OPTIONAL Pointer to ISO 19115 definition or equivalent ||

The Cariable table is the only table used by the server.  All fields except Datatype are necessary; datatype is provided to assist with exporting to other formats used by the oceanographic community.

|||||| '''Category''' ||
|| catgory_id || unsigned integer ||||
|| name || string ||||
|| parent_category_id || unsigned integer || category.category_id ||

The Category table is used to provide a hierarchy of organization for a given variable (such as Sensors&rarr;External&rarr;Ocean&rarr;CTD&rarr;'''Salinity''', Sensors&rarr;Internal&rarr;Navigation&rarr;Velocity&rarr;DVL&rarr;'''DVL_X''').  This would be used by various debugging tools to help visually organize the data.

|||||| '''Tag''' ||
|| tag_id || unsigned integer ||
|| name || string ||

|||||| '''Tag_Variable''' ||
|| variable_id || unsigned_integer || variable.variable_id||
|| tag_id || unsigned integer || tag.tag_id ||

The Tag and Tag_Variable tables can also be used by debugging tools to name arbitrary collections of variables.  For example, all inputs and outputs in a chain of navigation-related processes.
