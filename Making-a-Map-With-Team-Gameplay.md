The .vmap file of Trashfort (the default map) comes with the download, you can look at how it works in Hammer and copy stuff for your own map.

# Adding Team Spawns

To add team spawns to your map, place info_player_teamspawns for both teams.

![A view of the entity selection menu in Source 2's map editor Hammer. Two red arrows are pointing at the selections "info_player_teamspawn" and "Team Spawnpoint".](https://i.imgur.com/RUXShMy.png)

Select the spawnpoint's team from the property menu.

![A view of the object property menu in Source 2's map editor Hammer. The selected object is called "info_player_teamspawn". The "Team" dropdown menu is selected with the options "Unassigned", "Spectator", "Red" and "Blue" visible.](https://i.imgur.com/DXrgR8c.png)

Without team spawns, players will spawn randomly at regular spawnpoints. You can also place Spectator spawnpoints to have spectators spawn there. Unassigned spawnpoints never spawn anyone.

# Spawn room barriers

The spawn room barriers are meshes tied to func_respawnroomvisualizer entities. Their team is set the same way as spawnpoint teams are set. You can give them any texture, but you probably want a transparent texture so that players can see through them. Spawn room barriers are automatically team colored by the gamemode's code, so don't color them in Hammer.

![A view of the object property menu in Source 2's map editor Hammer. The selected object is called "func_respawnroomvisualizer". The "Team" dropdown menu is selected with the options "Unassigned", "Spectator", "Red" and "Blue" visible.](https://i.imgur.com/dCzydWo.png)

# Adding Control Points

WIP