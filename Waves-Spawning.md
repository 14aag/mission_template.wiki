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
Make sure to sync the group leaders to the trigger, otherwise this won't work.