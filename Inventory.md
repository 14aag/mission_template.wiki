Inventory module provides functions to setup inventory boxes

### Whitelisted arsenal
Adds ACE arsenal to the item with whitelist loaded from a file under `whitelists` directory

`[this, "standard"] call efn_inventory_fnc_initArsenalWhitelist;`

### Loadout box
Add action to a box for specific loadouts

`[this, "rifleman", _loadoutArray] call efn_inventory_fnc_initLoadoutBox;`