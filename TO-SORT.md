Add AI Skill level for morale. 


``private _emsLevelAction = ["efn_zeus_emsLevel", "Extended Morale"] call zen_context_menu_fnc_createAction;``
``private _emsLevelVeryLowAction = ["efn_zeus_emsLevelLow", "Very Low", "",``
                                    ``{{_x setVariable ["skillLevel", "VLOW", true];} forEach _groups;},``
                                    ``{_groups isNotEqualTo []}] call zen_context_menu_fnc_createAction;``
``private _emsLevelLowAction = ["efn_zeus_emsLevelLow", "Low", "",``
                                    ``{{_x setVariable ["skillLevel", "LOW", true];} forEach _groups;},``
                                    ``{_groups isNotEqualTo []}] call zen_context_menu_fnc_createAction;``
``private _emsLevelNormalAction = ["efn_zeus_emsLevelNormal", "Very Low", "",``
                                    ``{{_x setVariable ["skillLevel", "Normal", true];} forEach _groups;},``
                                    ``{_groups isNotEqualTo []}] call zen_context_menu_fnc_createAction;``
``private _emsLevelHighAction = ["efn_zeus_emsLevelHigh", "High", "",``
                                    ``{{_x setVariable ["skillLevel", "HIGH", true];} forEach _groups;},``
                                    ``{_groups isNotEqualTo []}] call zen_context_menu_fnc_createAction;``
``private _emsLevelVeryHighAction = ["efn_zeus_emsLevelVeryHigh", "Very High", "",``
                                    ``{{_x setVariable ["skillLevel", "VHIGH", true];} forEach _groups;},``
                                    ``{_groups isNotEqualTo []}, nil, nil,``
                                    ``{}] call zen_context_menu_fnc_createAction;``
``[_emsLevelAction, [], 0] call zen_context_menu_fnc_addAction;``
``[_emsLevelVeryLowAction, ["efn_zeus_emsLevel"], 0] call zen_context_menu_fnc_addAction;``
``[_emsLevelLowAction, ["efn_zeus_emsLevel"], 0] call zen_context_menu_fnc_addAction;``
``[_emsLevelNormalAction, ["efn_zeus_emsLevel"], 0] call zen_context_menu_fnc_addAction;``
``[_emsLevelHighAction, ["efn_zeus_emsLevel"], 0] call zen_context_menu_fnc_addAction;``
``[_emsLevelVeryHighAction, ["efn_zeus_emsLevel"], 0] call zen_context_menu_fnc_addAction;``

TO add to Xeh_postinit