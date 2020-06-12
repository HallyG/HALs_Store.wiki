## Overview
Here is a collection of useful scripts that can be added to your missions to utilise HALs Store's functions.
  * [Earn money for kills](#earn-money-for-kills)
  * [Take money from a dead AI unit](#take-money-from-a-dead-ai-unit)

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