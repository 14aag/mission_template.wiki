### How to use the Wave system
Place down a trigger. You'll want this trigger to be where your players will be defending or somewhere out the way so you as a Zeus can trigger them. Place down a Logic Module for each wave you want to create. Sync the group leaders of each group of AI you want to be a part of that wave to the logic module. You have to pre-plan the waypoints of each group in order to have them move, otherwise, they will spawn but not act. Now don't worry, the units get removed at mission initialisation but in 3DEN you'll end up with something like this:

![](https://i.imgur.com/CdOtsd7.png)

Now for where stuff needs to go and what it is.

### Register wave - Belongs to the logic module.

`[this, "uniquewavename"] call efn_wave_fnc_registerWave;`
Make sure to call the uniquewavename something you can recognize later. For easy reference on the map in 3DEN you can give the logic module a variable name. That way when you hover over the logic on the 3DEN map you see what wave it is.

### Create wave configuration - Belongs in XEH_PostInit

`["uniquename", ["uniquewavename", "uniquewavename2"], { _alive < _strength }, 60, true] call efn_wave_fnc_createWaveConfiguration;`

You'll find this file in the mission template. It's the XEH_PostInit in the root folder, so do -not- change the XEH_PostInit in the efn > waves folder.

If you are going to use multiple wave triggers make sure to name `uniquename` something you can recognize later. Fill out the `["uniquewavename", "uniquewavename2"]` with all the waves you want to be a part of the setup trigger area. You can list waves multiple times if you want so the following example is possible: `["wave1", "wave1", "wave2", "wave3", "wave1"]`.   

Per standard `{ _alive < _strength }` is set up so that when the first AI in the already spawned wave dies the next wave can spawn. You can change that to a total strength-based calculation instead by changing it to `{ _alive < (_strength * 0.3) }` in this example it means that when the last wave is on 30% strength the next one can spawn.   

`60` states the minimum time between waves spawning, in this case, it's set up as 60 seconds. The last `true` means the waves loop or if `false` they end after your last mentioned wave.

### Trigger setup

Tick **Repeatable** to be on.   
Tick **Server Only** to be on.   
Put the following in **On Activation** `["uniquename"] call efn_wave_fnc_start;`   
Put the following in **On Deactivation** `["uniquename"] call efn_wave_fnc_stop;`   

In the below example of the Trigger setup is set up to be triggered by players due to Blufor already being in the area, it is also set up with a timer when the waves are supposed to start. The timer technically does not need to fill in in both Min, Mid, and Max but I don't like leaving things to chance. In this instance Coundown was chosen due to the attack starting whether or not players are in the trigger are when the time runs out. If you have areas the players can drive/fly through you'd want to use timeout instead as that'll require players to be in that area through the time you have set.

![](https://i.imgur.com/cPAHnzV.png)