---
title: Straßenraumkarte
order: 6
links:
    - href: https://strassenraumkarte.osm-berlin.org/
      title: Straßenraumkarte for Berlin
    - href: https://github.com/osmberlin/strassenraumkarte
      title: Github project page
    - href: https://www.openstreetmap.org/user/Supaplex030/diary/409805
      title: Blog post about this map
tags:
    - raster map
    - open source
    - micro mapping
---

The Straßenraumkarte (German for "street space map") is a highly detailed map
style inspired by architectural plans, but based on OpenStreetMap data. Rather
than a general purpose map, it is a large-scale plan of urban space, showing
carriageways, street furniture, trees or parked cars true to position and size.

osm2pgsql imports the data into a PostGIS database, where
SQL scripts do extensive processing, for instance generating road markings from
lane attributes, before the map is rendered with QGIS. This allows creating the
map for any place in the world.

