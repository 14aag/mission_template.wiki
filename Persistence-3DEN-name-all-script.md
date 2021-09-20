### 3DEN name-all-script.

A warning ahead of time, this script is a work in progress. It will change over time and is a temporary solution. The following script can be executed in 3DEN via the debug console. Another warning: Do -NOT- rename any of the vehicles and crates after having run the mission once or they will lose persistence. Reverence Warnings and rules for duplication behavior.

    _crates = vehicles select {  
        (_x isKindOf "ThingX") &&  
        {!(_x isKindOf "Static")} &&  
        {alive _x} &&  
        {(getNumber (configFile >> "CfgVehicles" >> typeOf _x >> "maximumLoad")) > 0} 
    }; 
    _unnamedCrates = _crates select {((_x get3DENAttribute "Name") isEqualTo [""])}; 
    _crateNumbers = _crates apply { _x get3DENAttribute "Name" select 0 } select { _x find "pcrate_" == 0 } apply { parseNumber (_x select [7]) };
    _crateStart = if !(_crateNumbers isEqualTo []) then { selectMax (_crateNumbers) + 1 } else { 1 };
    
    _vehicles = vehicles select {  
        (_x isKindOf "AllVehicles") 
    }; 
    _unnamedVehicles = _vehicles select {((_x get3DENAttribute "Name") isEqualTo [""])}; 
    _vehicleNumbers = _vehicles apply { _x get3DENAttribute "Name" select 0 } select { _x find "pvehicle_" == 0 } apply { parseNumber (_x select [9]) };
    _vehicleStart = if !(_vehicleNumbers isEqualTo []) then { selectMax (_vehicleNumbers) + 1 } else { 1 }; 
     
    collect3DENHistory { 
        { 
            private _name = format ["pcrate_%1", _forEachIndex + _crateStart]; 
            _x set3DENAttribute ["Name", _name]; 
        } forEach _unnamedCrates; 
        { 
            private _name = format ["pvehicle_%1", _forEachIndex + _vehicleStart]; 
            _x set3DENAttribute ["Name", _name]; 
        } forEach _unnamedVehicles; 
    };

