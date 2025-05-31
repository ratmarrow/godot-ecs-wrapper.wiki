Documentation of all the scripts/classes contained in the wrapper.

## Entities
The Entities class is auto-loaded on game start. It contains logic for creating, removing, and manipulating entities.

### **Functions**

- `create_entity() -> int` 

    > Creates an empty entity and adds it to the stack. Returns the ID of the newly created entity.

- `remove_entity(id: int) -> void`

    > Removes the entity from the stack, and frees the components attached to it.

- `query(archetype: Archetype) -> Array[int]`

    > Queries the entity stack for all entities that contain the components listed in the passed Archetype. Returns an array of all corresponding entities by ID.

- `add_component(component: String, entity: int, as_child_of_component: Node = null) -> Node`

    > Adds the passed component to an entity. Component can be set to instantiate as a child of an existing component node in the tree, useful for situations like making CharacterBody colliders into components.

- `remove_component(component: String, entity: int) -> void`

    > Removes the passed component from an entity and frees its corresponding node in the tree.

- `get_components(entity: int) -> Dictionary:`

    > Returns the components attached to the passed entity.

- `get_all_entities() -> Dictionary[int, Dictionary]`

    > Returns the entire entity stack.

### **Signals**

- `entities_updated`

    > Emits whenever an entity is created, deleted, and when an entity has a component added or removed.

***

## Components
The components class is auto-loaded on game start. It contains back-end logic that isn't really supposed to be used in game creation.

### **Functions**

- `_load_components(path: String) -> void`

    > Background function that gets called on initialization. Searches the provided path for *any* `.tscn` files, and caches them for use during runtime.

- `get_component_registry() -> Dictionary[StringName, PackedScene]`

    > Back-end function that returns the loaded registry of components. Used primarily for diagnostics.

- `instantiate_component_tree(component: String, as_child_of_component: Node = null) -> Node`
    
    > Back-end function that instantiates the node tree for the specified component. Can optionally be parented to an existing component node tree. Returns the instantiated node.

### **Signals**

- `components_loaded`

    > Gets emitted by `_load_components()` when it finishes searching for components. This is used to make sure game logic involving entity creation doesn't run before there is no components to load.

***

## Systems

The systems class is auto-loaded at game start. It is there for developers to ensure systems are activated safely.

### **Functions**

- `_initialize_systems() -> void`

    > Back-end function that is connected to the `components_loaded` signal. This makes sure it runs when all the components are in place to prevent any errors or crashes in system logic.

***

## Archetype

The archetype class is an object that can be created at runtime. An archetype contains references to entities that match its component list.

### **Functions**

- `get_entities() -> Array[int]`
    
    > Returns an array of all the entities the archetype is holding.

- `get_component_array() -> Array[String]`

    > Returns the array of components the archetype was configured with.

- `_refresh_entities() -> void`

    > Back-end function that gets connected to the `entities_updated` signal. This tells the archetype to query the Entities class for an updated list of entities.