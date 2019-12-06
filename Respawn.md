Respawn module has a tent squad leaders can place down. Players' corpses are also removed after respawn.

To be able to place down a respawn tent, a group needs to be assigned one by a zeus module or adding

`this setVariable ["leader_name", "somename"];`

to a group's init field. `somename` part must be unique

### Configuration
Respawn can be configured in `description.ext` by these parameters

`efn_respawn_ticketCount = 12;`

Determines how many times a tent can be spawned at before it is exhausted and needs to be placed again

`efn_respawn_timer = 175;`

How long in seconds a player stays in spectator before allowed to play again

`efn_respawn_minDistance = 0;`

Minimum distance from current tent location for putting down a new one