This page holds an overview of all events made available by CuBolt.

# Events offered by CuBolt
## Entity related events
**on_relation_changed**<br>
Called when the relation of an entity to another one changes. This event is **not** called on entity creation.<br>
<br>
Keyword arguments:<br>
_entity_from_id_ - ID of the entity thats relation to another entity changed.<br>
_entity_to_id_ - ID of the entity the relation to changed.<br>
_relation_ - The new relation setting.

## Terrain related events
**on_chunk_load**<br>
Called everytime a chunk was generated and is ready to use. When this event is called the chunks data field will be filled.<br>
<br>
Keyword arguments:<br>
_chunk_ - The cuwo.world.Chunk (or cubolt.world.CuBoltChunk) instance thats data got loaded.