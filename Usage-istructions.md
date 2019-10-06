After launching spriteED, go to editor to start editing.

## Shortcut keys for editor
* Left mouse click on empty space - spawn tile image and deselect
* Right mouse click - select tile
* Middle mouse click - delete hovered tile
* X key - delete selected tile
* Space key - loop trough entity types
* Move cursor at screen margins - pan screen area


## Assets directory structure
assets/sprites/ is the main folder that MUST be created inside game folder. Inside assets/sprites/ folder all your images will be automatically loaded based on image type. You must put your images in the correct folder based on type.
* assets/sprites/ground - ground images ( used for tile like grass, rock) first type to be rendered
* assets/sprites/ent - entities images - these are static entities like buildings, houses, wells, etc. this type supports shadow and top part image. Shadow image must be placed in assets/sprites/ent/myimage/myimage_shdw.png.  Top image is used to simulate top part of building so player and npcs when travel behind that structure will be excluded from rendering. Top part must be placed in assets/sprites/ent/myimage/myimage_top.png
* assets/sprites/npc - npc images (Non Player Characters), dynamic entities that must have an .act file to be used.

## Act file
Act file is a text file that describes the entity
