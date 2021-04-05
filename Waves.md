### Register wave

`[this, "uniquewavename"] call efn_wave_fnc_registerWave`

### Create wave configuration

`["uniquename", ["uniquewavename", "uniquewavename2"], { _alive < _strength }, 60, true] call efn_wave_fnc_createWaveConfiguration`

### Start wave

`["uniquename"] call efn_wave_fnc_start`

### Stop wave

`["uniquename"] call efn_wave_fnc_stop`
