Very brief crash course on what I mean when I say things:

- **Entity:** An integer ID that is used to associate components to a specific "thing"

- **Component:** A node tree that acts as a tag or data store. Definition isn't as solid compared to traditional ECS, because nodes that use physics and other engine features don't fully go through the systems. (because why would I try to replace the Physics Server with GDScript?)

- **System:** A node that uses component archetypes to query for entities, and runs logic using them.

- **Archetype:** An object that uses a list of specific components to cache entities containing said list.

- **Node Tree:** What I call scenes (`.tscn`) because I think the name "scenes" is stupid.