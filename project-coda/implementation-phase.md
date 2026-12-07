---
title: Implementation Phase
layout: coda
---

We have implemented the bulk of the code in three parts:

* The base of everything is in
  [libosmium](https://github.com/osmcode/libosmium) in the ["coda"
  branch](https://github.com/osmcode/libosmium/tree/coda).
* Tools for creating, updating, etc. the CODA databases are in
  [osmium-tool](https://github.com/osmcode/osmium-tool) in the ["coda"
  branch](https://github.com/osmcode/osmium-tool/tree/coda).
* The [osm2pgsql](https://github.com/osm2pgsql-dev/osm2pgsql) code is in the
  ["coda" branch](https://github.com/joto/osm2pgsql/tree/coda).

There are some issues with the CI not working on all operating systems and
Linux distributions, we'll need to figure out how to properly configure the
libraries used.

## Documentation

There is some documentation about the background:

* [Deciding on a key-value database as backend]({% link project-coda/deciding-on-backend.md %})
* [About the low-level encoding]({% link project-coda/low-level-encoding.md %})

## Benchmarking

I have tested various scenarios:

### With osmium-tool

Importing a database with nodes, locations, and indexes:

Importing Germany (with data from 2025) takes about 3 minutes. About half that
time is spent on building the indexes (1). The resulting CODA database has
about 6 GBytes. Compared to the about 4 GByte OSM PBF input file, that's not
bad. The old pgsql middle needs about 19 GByte for the middle tables and their
indexes, just creating the index for the ways table takes 10 minutes.

Importing a planet file (from July 2026) takes 70 minutes. The result uses
about 114 GByte. So the whole CODA database has about the same size as the 110
GByte flat node file we'd have used before just for the node locations.

Just creating the index on the way table which we have to do when using the
old pgsql middle (storing this data in the PostgreSQL) takes well over an hour.

All values are for LevelDB.

(1) It should be possible to make creating indexes faster by using threading.
    The current implementation doesn't do that yet.

### With osm2pgsql

Comparing osm2pgsql runs for the planet file:

* The baseline is an import with the pgsql middle backend and a flat node
  file. This takes about 18h 22mins. The middle tables including indexes
  need about 300 GB plus another 110 GB for the flat node file.
* With LevelDB CODA the import takes about 16h 37mins. Most of the time
  saved is because we don't need to build the indexes for the middle tables
  in the database. The CODA database needs about 114 GByte, only about a
  quarter of the baseline.
* Using an extra flat node file instead of storing the locations in CODA,
  the time goes down to about 15h. This is an interesting variant for users
  who want to save some disk space (by using CODA instead of PostgreSQL tables),
  but are able to spare the disk space for the flat node file. This needs about
  an extra 50 GByte.

Note that these times depend a lot on the osm2pgsql configuration, in this case
I tested with a relatively heavy configuration. For a lighter configuration
import times can be faster. In any case: The new middle is already faster than
before and needs less disk space. And there will be some opportunities for
improving performance.

## Extra Attributes

Other than [originally planned]({% link project-coda/plan.md %}) support for
extra attributes is not implemented yet. Fiddling around with the key-value
databases took longer than expected, so this was pushed back a bit. The other
reason is that the question came up whether we want to have a more fine-grained
support for enabling and disabling the various attributes. In some use cases it
might make sense to only have some of them. But this makes the implementation
slightly more complex. We can bring in some user feedback on this and add it
later.

## Running in "Production"

The new osm2pgsql middle has been running on the [Spyglass Demo
Server](https://spyglass.jochentopf.com/) for two weeks now without any issues.
That's not really a "production" test, because the server is not under any
great load, but it is a public service and it is updated with minutely changes
from OSM.

