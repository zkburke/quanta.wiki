# The Design

I won't try to explain the ECS paradigm in too much detail here, but rather explain the design choices I've made and why I've made them. The ECS for quanta is implemented using archetypes, which are instanced for each unique combination of components that can be added to an entity. 

Each archetypes stores a list of "chunks", which are large fixed sized blocks of memory aligned and sized to operating system page boundaries, which store the components for the entities that belong to an archetype in individual 'SOA' (Structure of Arrays) streams. When entities have components added and removed from them, they get moved to a new archetype and a thus a new chunk within that new archetype. 

![image](https://github.com/zkburke/quanta/assets/71035168/8243c1e4-46f0-417b-87e4-5611556c1bdb)

The Archetype design allows for very fast query evaluation and caching, which is will be the most common operation performed on the ECS in most games. It is a trade off between the speed of random access entity operations (addComponent, removeComponent, getComponent ect..) in turn for faster querying and iteration through queries, one which I think is worth it.

# The Entity Mapper

# The Archetype Graph

# The Entity/Component Chunk

# Queries 