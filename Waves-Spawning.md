### Note
Place down a trigger. A logic per wave you want to create, then sync the group leaders of each group of AI you want to be a part of that wave to the logic. You have to pre-plan the waypoints of each group in order to have them move, otherwise, they will spawn but not act.

### Register wave - Belongs to logic

`[this, "uniquewavename"] call efn_wave_fnc_registerWave;`

### Create wave configuration - Belongs in XEHPostInit

`["uniquename", ["uniquewavename", "uniquewavename2"], { _alive < _strength }, 60, true] call efn_wave_fnc_createWaveConfiguration;`

The last `true` means the waves loop or if `false` they end.

### Start wave - Belongs in trigger On Activation

`["uniquename"] call efn_wave_fnc_start;`

### Stop wave - Belongs in trigger On Deactivation

`["uniquename"] call efn_wave_fnc_stop;`

Triggers must be repeatable. 

### Notes
