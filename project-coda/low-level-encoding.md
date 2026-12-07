---
title: Low-level Encoding
layout: coda
---

The low-level encoding of the OSM data in an efficient format is very important
for the overall disk use. That's why I did a lot of experiments with
different formats. Here are the details.

## Locations

We need to store all node locations for very quick access, because we need to
access them very often when building way and relation geometries.

Locations are stored in blocks of 32. First a bitmap for each location (32/8 =
4 bytes) tells us whether it is set at all, then follow the delta and varint
encoded x and y coordinates of all set locations. Location blocks that contain
no set locations are not stored at all.

This format works well for the planet (where most location blocks are more or
less fully set) and for smaller extracts (where location blocks tend to contain
less data). And it works well enough that adding a general-purpose compression
(like Snappy or LZ4) on top of it doesn't make much of a difference. With ZSTD
we can shave of 3% or 4%, but that's not worth it. So location blocks are not
further compressed.

Storing all locations for the current planet needs about 59 GByte
(LevelDB/RocksDB, with LMDB it is about 63 GByte), only a bit more than half of
what the flat node file needs (108 GByte). That's a big win for the planet case
but it is even bigger for smaller extracts where the flat node file size
doesn't really change.

I also tried larger block sizes instead of 32 which decreases import time but
increases access/update times later and doesn't make the data much smaller.

## Id-to-Parent-Id Indexes

To find which ways are affected when a node changes or which relations are
affected when one of their members changes we need indexes. They essentially
store a lookup table from a child id to a list of parent ids.

As with locations, indexes are stored in blocks of 32 child ids. Child Ids are
stored relative to the block location, so they only need 5 bits. Entries are
stored ordered by parent ids (which are delta- and varint-encoded). Runs of
consecutive child ids are stored efficiently by storing their count in the
top-most bits of the Ids. (Thanks to @leijurv for the idea for that format.)

This format works especially well for the node-to-way index which only needs
about 18 GByte and no compression is needed on top. The indexes for the
relations are much smaller so they don't matter as much, together they only
need about 600 MByte.

## OSM Objects

The object store stores all ways and relations, but only tagged nodes.

For ways the list of member nodes is stored as a varint-encoded count and
then the list of delta- and varint encoded node ids.

For relations the member list is stored as follows: First the members count is
written in varint encoding, then the member type is encoded as one byte for
each member, then the ids delta- and varint-encoded, then the lengths of all
roles varint encoded and finally all role strings. Nearly half of all role
strings are empty in current OSM data, so that storage is quite efficient.
There is no dictionary lookup of roles, the storage reduction is not big
enough to warrant that effort.

For nodes, ways, and relations the tags are then stored. Tags are looked up
first in the dictionary for key-value combinations, if not found then in the
dictionary for keys. If found the index in the dictionary is stored, otherwise
the strings themselves.

The dictionaries of keys and key-value-combinations are hard-coded in the
program binary. When the CODA database is first created these hard-coded
dictionaries are used. Additionally the dictionaries are written into the CODA
directory in two JSON files which are used later on when accessing the
database.

This way we can put updated dictionaries into the program binary when needed,
existing databases will keep using the old ones. And there is no configuration
that the user has to keep track of.

The object store profits from compression applied by the underlying key-value
store. This saves around 30 GByte. This is significant enough that we enable
that.

