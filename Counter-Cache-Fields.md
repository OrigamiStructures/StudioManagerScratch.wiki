Counter caches were designed into the v0.5 system in Members and Artwork stack tables. They gave a very simple way to do things like:

* find collectors
* find un-assigned pieces

And they gave a way to know structural details of a composite structure from a single record query.

The stack system overlaps with many of the use cases and it's worth considering whether the currently defined counter caches should be maintained, whether a new implementation should be considered based on stacks, and whether other possible systems (like dynamic member record grouping) could eliminate some caches.

This will probably be a case-by-case decision process. And new cases should be considered.

## Boolean flags

There are also boolean flags that do or could exist.

The `members.is_artist` flag is being implemented. see issue #167

`members.is_manager` and/or `members.is_supervisor` could be considered too.