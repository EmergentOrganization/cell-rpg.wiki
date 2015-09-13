Adding an entity to the game isn't quite as easy as just writing the class. Here are some notes to help guide you in your quest:

# collide-able entities
additional steps needed to add collision physics to your entity:

1. need to draw mesh for object using [box2d physics body editor](https://code.google.com/p/box2d-editor/)
    1. open physics body editor
    2. load /data/colliderProject
    3. add your new entity
        1. name should match ID in code
        2. load your sprite
    4. outline collidable area
    5. save 
2. ensure your entity is using the appropriate physics tag from the enum in /physics/Tag.java

# adding entities to the map editor
additional steps to add your new entity to the map editor:

1. add your entity to the mapEditor UI panel
    1. add entity to the list in \tools\mapeditor\ui\EntityList.java