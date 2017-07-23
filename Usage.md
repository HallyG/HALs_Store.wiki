A trader will have an add action which will be useable once the player is within 4 metres of the trader.
 
___
To make an object a trader, add this to its init line:
```sqf
if (isServer) then {
	[this, <store type>] call HALs_store_fnc_addTrader;
};
```
The store's `type` is an attribute defined in your `description.ext`. 

See the wiki page, [here](https://github.com/HallyG/HALs_Store/wiki/Configuration), for further details.
___
To modify a trader's stock for an item, use:
```sqf
if (isServer) then {
	[<trader object>, <item classname>, <amount to add or remove>] call HALs_store_fnc_updateStock;
};
```
___
To add or remove funds from a player, use:
```sqf
[<object>, <amount to add or remove>] call HALs_money_fnc_addFunds;
```
___