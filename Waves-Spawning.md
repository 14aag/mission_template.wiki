### Register wave - Belongs to logic

`[this, "uniquewavename"] call efn_wave_fnc_registerWave;`

### Create wave configuration - Belongs in XEHPostInit

`["uniquename", ["uniquewavename", "uniquewavename2"], { _alive < _strength }, 60, true] call efn_wave_fnc_createWaveConfiguration;`

### Start wave - Belongs in trigger On Activation

`["uniquename"] call efn_wave_fnc_start;`

### Stop wave - Belongs in trigger On Deactivation

`["uniquename"] call efn_wave_fnc_stop;`

Triggers must be repeatable. 