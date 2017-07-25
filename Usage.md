
![](http://i.imgur.com/CymkpFM.png)
___
To make an object a trader, add this to its init line:
```sqf
if (isServer) then {
	[this, <store type>] call HALs_store_fnc_addTrader;
};
```
The store's `type` is a class defined in your `description.ext`. 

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
To check a player's funds, use:
```sqf
[<object>] call HALs_money_fnc_getFunds;
```
___
List of commands used by remoteExec:
* HALs_money_fnc_addFunds
* HALs_store_fnc_purchase
* HALs_store_fnc_systemChat
* HALs_store_fnc_addAction
* HALs_store_fnc_update
