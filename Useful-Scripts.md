## Overview
Here is a collection of useful scripts that can be added to your missions to utilise HALs Store's functions.
  * [Earn money for kills](#earn-money-for-kills)
  * [Take money from a dead AI unit](#take-money-from-a-dead-ai-unit)
  * [Add money for capturing a sector](#add-money-for-capturing-a-sector)

## Scripts
### Earn money for kills
This script will give money to a player when they kill an enemy.

`init.sqf`
```sqf
if (isServer) then {
	addMissionEventHandler ["EntityKilled", {
		params ["_killed", "_killer", "_instigator"];
		
		if (isNull _instigator) then {_instigator = UAVControl vehicle _killer select 0};
		if (isNull _instigator) then {_instigator = _killer};
		
		
		if (_killed isEqualTo _killer) exitWith {};
		if (vehicle _killed isEqualTo vehicle _killer) exitWith {};
		if (isNull _killer && isNull _instigator) exitWith {};
		if (vehicle _killed isEqualTo _killer) exitWith {}; // Exit if suicide
		if (!isPlayer _instigator) exitWith {}; // Don't add money if the killer is not a player

		if ((side group _killed isEqualTo side group _instigator) || side group _killed isEqualTo civilian) exitWith {}; // Don't add money if its friendly fire or killed civilians

		if (isPlayer _killed) then {
			[_instigator, 100] call HALs_money_fnc_addFunds; // Add money for killing an enemy PLAYER
		} else {
			[_instigator, 100] call HALs_money_fnc_addFunds; // Add money for killing an enemy
		};
	}];
};
```
___
### Take money from a dead AI unit
This script will take money from a dead AI unit and give it to the player when they search the body.

`init.sqf`
```sqf
if (hasInterface) then {
	player addEventHandler ["InventoryOpened", {
		params ["_unit", "_container"];

		if (_container isKindOf "Man" &&
			{!isPlayer _container} && // Not a player
			{!alive _container} &&  // Is not alive
			{!(_container getVariable ["HALs_money_isLooted", false])}) then { // Has not been looted before

			_container setVariable ["HALs_money_isLooted", true, true];
			private _money = [_container] call HALs_money_fnc_getFunds;

			//Add money to player
			[_unit, _money] call HALs_money_fnc_addFunds;
			// Remove money from unit
			[_container, -_money] call HALs_money_fnc_addFunds;
		};
	}];
};
```
___
### Add money for capturing a sector
Modified from [Larrow's answer](https://forums.bohemia.net/forums/topic/221828-need-help-with-script-for-mp-server-resolved/?do=findComment&comment=3339355):

`initServer.sqf`
```sqf
_h = [] spawn {
    //Wait until the mission has started so all sectors have been initialised
    waitUntil {time > 0};

    //For all players of capturing side
    {
        [_x, "ownerChanged", {
            params ["_sector", "_owner", "_ownerOld"];

            //Sectors fire at mission start.
            //If no default owner is set then the expression will fire against sideUnknown
            //Otherwise the expression will fire against the default owner
            if !(_owner isEqualTo sideUnknown || _owner isEqualTo _ownerOld) then {
                //Call client function to add points, on all clients that have a player of the capturing side
                [] remoteExecCall ["HALs_fnc_addCapturePoints", _capturedBy];
            };
        }] call BIS_fnc_addScriptedEventHandler;
    } forEach (true call BIS_fnc_moduleSector);


    //For all players of capturing side who are present at sector when captured
    {
        [_x, "ownerChanged", {
            params ["_sector", "_owner", "_ownerOld"];

            //Sectors fire at mission start.
            //If no default owner is set then the expression will fire against sideUnknown
            //Otherwise the expression will fire against the default owner
            if !(_owner isEqualTo sideUnknown || _owner isEqualTo _ownerOld) then {

                //Get sectors capture trigger areas
                _sectorAreas = _sector getVariable["areas", []];

                //Find all players of _owner side that are in the sectors areas
                _playersInSector = allPlayers select {
                    _x params ["_player"];
					
                    side _player isEqualTo _owner && {{_player inArea _x} count _sectorAreas > 0}
                };

                //If we have some players
                if !(_playersInSector isEqualTo []) then {
                    //Call clients function to add points, on all clients of _playersInSector
                    [] remoteExecCall ["HALs_fnc_addCapturePoints", _capturedBy];
                };
            };
        }] call BIS_fnc_addScriptedEventHandler;
    } forEach (true call BIS_fnc_moduleSector);

    //For all players or AI with player leader of capturing side who are present at sector when captured
    {
        [_x, "ownerChanged", {
            params["_sector", "_owner", "_ownerOld"];

            //Sectors fire at mission start.
            //If no default owner is set then the expression will fire against sideUnknown
            //Otherwise the expression will fire against the default owner
            if !(_owner isEqualTo sideUnknown || _owner isEqualTo _ownerOld) then {

                //Get sectors capture trigger areas
                _sectorAreas = _sector getVariable["areas", []];

                //Include players and AI lead by a player
                _capturedBy = allUnits select {
                    _x params["_unit"];
                    (isPlayer _unit || {
                        isPlayer leader group _unit
                    }) && {
                        side _unit isEqualTo _owner && {{_unit inArea _x} count _sectorAreas}
                    }
                } apply {[leader group _x, _x] select isPlayer _x};

                //Make sure player is only listed once
                _capturedBy = _capturedBy arrayIntersect _capturedBy;

                //If we have some players
                if !(_capturedBy isEqualTo []) then {
                    //Call clients function to add points, on all clients of _playersInSector
                    [] remoteExecCall ["HALs_fnc_addCapturePoints", _capturedBy];
                };
            };
        }] call BIS_fnc_addScriptedEventHandler;
    } forEach (true call BIS_fnc_moduleSector);
};
```
`init.sqf`
``` sqf
HALs_fnc_addCapturePoints = {
	private _captureMoney = 10000;
	[player, _captureMoney] call HALs_money_fnc_addFunds;
};
```
___