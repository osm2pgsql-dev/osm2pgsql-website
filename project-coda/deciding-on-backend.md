---
title: Deciding on a Key-Value Store as Backend
layout: coda
---

Originally the plan was to test the key-value stores leveldb, rocksdb, and lmdb
as backends, do some benchmarks, choose the best one and be done with it. But
this turned out to be more difficult than expected. There is no clear winner.

## LevelDB

LevelDB is really simple. There isn't much to configure, it just works and
works well.

LevelDB supports only snappy compression or no compression at all. The built-in
snappy compression is slightly slower than LZ4 which can be configured in
RocksDB and doesn't compress as well as ZSTD which can also be chosen in
RocksDB. Overall not a huge difference, but a limitation.

## RocksBD

RocksDB is a monster with many knobs to turn. In theory this means we can tune
it to do what works best for our use case. But that turned out to be remarkably
difficult. Most settings for buffer sizes etc. we tried didn't really change
much, if anything. And exhaustively checking the options is not possible with
so many knobs.

RocksDB allows different compression configurations, it is possible for
instance to use LZ4 compression for most files but ZSTD for the highest level
files, which combines fast access to recently changed data that will be
rewritten anyway, with smaller file sizes for most of the data. The differences
in file size are big enough to be interesting.

When using the same compression as LevelDB, CODA database size is almost the
same as with LevelDB. Different compression options change the database size
for a planet from 157 GB (no compression) to 126 GB (using LZ4) to 108 GB
(using ZSTD), so there are considerable differences here, but better
compression also results in slower import/update/read times.

Performance is generally not as good as with LevelDB, the biggest problem is
only seen with large database sizes and it is due to the number of files
opened: When RocksDB opens a file inside the database it reads in 500 kBytes
only to get started, presumably initializing some kind of index. A planet-sized
database can easily have a thousand files, which means it needs to load half a
gigabyte of data just to get started. That's okay for a system that runs most
of the time, but it's not great for a program that's started once a minute to
update minutely diffs.

And what makes all of this worse is that Linux has a limit on how many open
files you can have. Usually this is set to 1000. And we have not one RocksDB
library but up to 8. You can limit the number of files RocksDB will open for a
database, we have to do this in our case, otherwise we can hit that limit.
But then RocksDB keeps closing files and re-opening them, each time with that
500 kBytes read. This totally trashes the performance making RocksDB unusably
slow.

It took me (Jochen) a long time to find the root cause for this problem.
Benchmark and profiling didn't really help much. Only when I thought of running
a system call tracer did I see the pattern that explained the slowness.

(Side note: It is possible to set the limit for the number of open files in
Linux, but I'd like to avoid that. It makes running osm2pgsql more difficult.
And I don't know how this works in OS/X and Windows.)

It might well be that there is some kind of solution for this. There are
some config options that might change the behaviour, but it needs more time
to check this thorougly.

One thing I did not check yet is the
[SstFileWriter](https://github.com/meta/rocksdb/wiki/Creating-and-Ingesting-SST-files)
which should make importing data considerably faster. If we can solve the
open file limit problem, this is another avenue to explore.

## LMDB

LMDB ist fast and hassle-free. In fact it is somewhat faster than the other
two options. Compared to LevelDB import times are similar, but applying updates
is about 40% faster.

But LMDB doesn't have built-in compression which makes some of the
files considerably larger. In one planet-sized test it used 182 GByte for
a complete CODA database compared to 123 GByte with LevelDB or RockDB.

The other problem is that LMDB release 1.0 recently switched its on-disk format
from the one used up until version 0.9 with no way to read the old format with
new library versions (see http://www.lmdb.tech/doc/upgrading.html). This is a
huge headache for users that would need to do a reimport when upgrading their
system.

## Bloat on Updates

There is some bloat when continuously applying updates to a CODA database, ie.
the database will get to be around 5% larger that it should be, then some
compaction process will cut it down again. This is to be expected, similar with
all key-value stores and is well within acceptable range. We have seen much
worse behaviour from PostgreSQL databases that have been running for a long
time.

## Caching

We store some of the data (locations and indexes) in blocks, accessing a single
entry means loading the block it is in and decoding the whole block. When
something changes, the block needs to be encoded and written back as a whole.

It makes a considerable difference in performance when there is a cache for
already decoded blocks. Basically this is a last-recently-used (LRU) cache, but
a proper LRU cache that is kept sorted by last access has a lot of memory
overhead, so I have implemented a simplified version.

The cache is implemented as two hash maps. One of them is always the active one
that receives new entries, if it is full, we clear the other one and make it
the active one. When reading from the cache, both hash maps are read.

It is difficult to gauge a good cache size. As expected, benchmarks show that
more is better. But in a real-life situation memory used for the cache can not
be used elsewhere which might make other parts of a complex system slower. In
the code the cache size is configurable, but we still need to decide how to
expose this to the user in a sensible way.

## The New Plan

For all the testing and benchmarking we already had to write an implementation
in Libosmium that works with all three key-value stores. You can choose which
one you want at compile time. The Osmium tool also has support for all three.

The plan is to keep that code around to keep our options open. This makes
configuration at compile time slightly more complex, but it is not that bad.
And there is the potential for confusing users if they encounter a mixture of
programs that don't use the same key-value store and so they aren't
interoperable. The goal is still to find a "best" option, if for nothing else
than setting a good default. But we push this decision down the line a bit.
This gives more users a chance to have a look at it for different use cases and
maybe this helps us to decide.

For the time being LevelDB is the favourite and will be the default.

