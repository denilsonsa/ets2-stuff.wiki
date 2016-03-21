# (Online) Map Editor

This document aims to describe the features and challenges of building an online map editor for ETS2/ATS.

This is mostly just a brainstorm. There is no promise that such editor would ever be built.

## Motivation

[Extracting map data from the game itself is difficult](https://github.com/mike-koch/ets2-mobile-route-advisor/issues/77).

* The most common solution is to use [some automation tool to grab screenshots from within the game][funbit-grab], and then stitch them together in Photoshop.
    * It requires using [one or more mods][funbit-mod] to make the background black, to make the labels disappear, and to make the roads have the same color.
    * It is a hack, requiring further [manual changes to fix the background](https://gitter.im/mike-koch/ets2-mobile-route-advisor?at=56ed786fdec81665365dd49a).
    * It requires several gigabytes of RAM to open or edit the stitched map image.
    * Although the resolution is "good enough", the blocky pixels are still visible when zooming in.
    * The end result is a [raster image](https://en.wikipedia.org/wiki/Raster_graphics), which can't be easily processed (we can't easily derive path-finding from it).
    * The image coordinates still need conversion to/from the in-game coordinates.
* Extracting data directly from the game files is also difficult.
    * The game data files are no documented anywhere (at least not that I know of).
    * [nlhans/ets2-map][ets2-map] tool uses several lookup tables that are specific for ETS2.
        * There is no documentation on how to (re)generate those tables.
        * It is still [not enough to generate a full map](https://github.com/mike-koch/ets2-mobile-route-advisor/issues/79#issuecomment-178166150).

It would be nice to add more relevant data to our current maps, in a computer-friendly and human-friendly way. Examples:

    * [City names](https://github.com/mike-koch/ets2-mobile-route-advisor/pull/85#issuecomment-197113557).
    * Country boundaries.
    * Speed limit cameras.
    * Gas stations (including gas price), repair shops, truck sellers, sleeping places, toll plazas, companies…
    * Speed limit, direction (and maybe number of lanes) of each road.

Having such data would allow for:

    * Customizable features on map (letting the user choose what is shown and hidden).
    * Path finding.

Finally, an online editor could eventually make it easier to let players build an [ets2-mobile-route-advisor][]-friendly map of their mods.

## Design, features and challenges

* Support for different games (ETS2/ATS) and/or mods.
* Support for placemarks.
    * Add a new placemark.
    * Drag to move an existing placemark.
    * Delete a placemark.
    * Edit the placemark details:
        * Type: gas stations, companies, speed camera …
        * Gas price.
        * Company name, truck seller manufacturer.
        * Speed limit.
        * Coordinates (maybe read-only?).
* Support for roads.
    * Draw a new road.
    * Connect a road to an existing one.
    * Split a road segment.
    * Add middle nodes to a road.
    * Edit road details:
        * Direction (→, ←, ⇆, ⇄). This info must be visible in the road graphic itself.
        * Speed limit. This could be visible through use of different colors.
        * Number of lanes. This could be visible through variable width.
        * Name (most likely only for highways).
        * Road type (highway, local, express)? [Probably related to the speed limit](https://github.com/nlhans/ets2-map/blob/e9d502b9f720c5933e10c71ac4ac368433e450f5/Ets2Map/Ets2Map/Ets2Mapper.cs#L327).
        * [Maybe some data can be extracted from the game data](https://github.com/denilsonsa/ets2-stuff/blob/30fa5e0cd02181fc45e019cafc4522e621afc224/pyets2.py#L511).
* Multi-user support.
    * Multiple people must be able to edit the map.
    * Even better if they can edit the map simultaneously.
* History of changes.
    * Some kind of changelog should be stored, in order to audit the changes and maybe rollback them.
* Logging in-game drivings.
    * It would be great to have one of the [ets2-telemetry-server][] skins to log the in-game driving in order to later plot it on the map.
    * An aggregate view of multiple drivings from several users might help drawing roads and fixing the coordinates.

Essentially, our own version of <https://www.waze.com/editor/>

## Overall

It would be a very neat tool, but it would require a lot of work.

[funbit-grab]: http://forum.scssoft.com/viewtopic.php?p=405122#p405122
[funbit-mod]: http://forum.scssoft.com/viewtopic.php?p=430273#p430273
[ets2-map]: https://github.com/nlhans/ets2-map
[ets2-mobile-route-advisor]: https://github.com/mike-koch/ets2-mobile-route-advisor
[ets2-telemetry-server]: https://github.com/Funbit/ets2-telemetry-server