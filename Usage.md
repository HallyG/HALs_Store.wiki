
![](http://i.imgur.com/CymkpFM.png)

[Using the store in-game #1](https://www.youtube.com/watch?v=1BsyU3mmyLw)

[Using the store in-game #2](https://www.youtube.com/watch?v=GZ_PueYQs8Q)

Notes
* The addAction on the trader will only show up if the player is on foot and within 5 meters of the trader.
* Vehicles can have items purchased to them if they are of a certain type (defined by the mission maker) and within a certain distance (defined by the mission maker) of the trader.
___
# Functions

To make an object a trader, add this to its init line:
```sqf
if (isServer) then {
	[this, <store type>] call HALs_store_fnc_addTrader;
};
```
The store's `type` is a class defined in your `description.ext`. 

**NB. The object must be a CargoNet object (in game). This will be fixed soon.**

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
