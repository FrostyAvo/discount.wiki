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

To add a control point to your map, you need two entities: a control point object and a capture area trigger.

The control point object is a team_control_point. Create one and give it a name, a default owner and a control point index. You can also tweak the capture time. Every control point in your map needs to have a different index and they should be in order from one team's last point to the other team's last point. Which team is first and which is last doesn't matter. The starting index of the points doesn't matter either as long as they're in order.

![A view of the object property menu in Source 2's map editor Hammer. The selected object is called "team_control_point". The properties "Name", "Default Owner" and "Control Point Index" have been highlighted with red arrows.](https://i.imgur.com/NGNUg0D.png)

Then create a trigger_capture_area mesh for the capture area trigger. Put the name of the team_control_point into the Control Point property to tie the trigger to the correct control point.

![A view of the object property menu in Source 2's map editor Hammer. The selected object is called "trigger_capture_area". The property "Control Point" has been highlighted with a red arrow.](https://i.imgur.com/wK0hXxs.png)

Now the control point should work! The gamemode automatically detects control points in maps and orders and locks them appropriately. Points are locked at round start if they belong to a team and don't have an adjacent point belonging to the other team, or if they're unassigned and only have unassigned points around them.

A team automatically wins if they own every control point after a new control point capture.

