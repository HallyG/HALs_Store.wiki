To make an object a trader, add this to its init line:
```sqf
if (isServer) then {
	[this, "Navigation"] call HALs_store_fnc_addTrader;
};
```
___
To modify a trader's stock for a particular item, use:
```sqf
if (isServer) then {
	[<trader object>, <item classname>, <amount to add or remove>] call HALs_store_fnc_updateStock;
};
```
___