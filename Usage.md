# Overview
Here are some topics to get you started with HALs Store:
  * [Using the Store](#using-the-store)
  * [Scripts](#scripts)
  * [Functions](#functions)
  * [Variables](#variables)
___

# Using the Store
![](https://i.imgur.com/918sDby.png)

## Videos
1. [Selling items to the store](https://www.youtube.com/watch?v=2O66o2ubQqk)
2. [Buying items from the store](https://www.youtube.com/watch?v=GZ_PueYQs8Q)
3. [Buying items to vehicles from the store](https://www.youtube.com/watch?v=1BsyU3mmyLw)
4. [Picking up Money](https://www.youtube.com/watch?v=lM2ZKQX9BDQ)

## Notes
* The trader's addAction will only show if the player is on foot and within 5 meters of the trader.
* Vehicles can have items purchased to them if they are within a certain distance (defined by the mission maker) of the current trader.
___
# Scripts
Some useful scripts for mission makers (e.g. adding money when the player kills or loots a unit) can be found [here](https://github.com/HallyG/HALs_Store/wiki/Useful-Scripts).
___
# Functions
These are some functions that can be used by mission makers.

## Trader
### Add Trader
To make an object a trader, add this to its init:
```sqf
if (isServer) then {
	[this, <store type>, <target>] call HALs_store_fnc_addTrader;
};
```
The parameter `store type` is a class defined in your `description.ext` or `config.hpp`. See [here](https://github.com/HallyG/HALs_Store/wiki/Configuration) for further details.

The parameter `target` is optional and it determines who has the addAction required to open the store. This parameter accepts the same values as those used for the `target` parameter for the commands [remoteExec](https://community.bistudio.com/wiki/remoteExec) and [remoteExecCall](https://community.bistudio.com/wiki/remoteExecCall). The default value for this parameter is `0` - all players will have the addAction.

For example:
```sqf
if (isServer) then {
	[this, "Weapon"] call HALs_store_fnc_addTrader;
};
```
```sqf
if (isServer) then {
	[trader1, "Weapon", west] call HALs_store_fnc_addTrader;
};
```
---
### Add Open Store action
To add an open store action to certain players:
```sqf
if (isServer) then {
	[<trader object>, <target>] call HALs_store_fnc_addActionTrader;
};
```
For example:
```sqf
if (isServer) then {
	[trader1, west] call HALs_store_fnc_addActionTrader;
};
```
---
### Change Stock
To modify the stock of an item in a trader:
```sqf
if (isServer) then {
	[<trader>, <item>, <+/- amount>] call HALs_store_fnc_updateStock;
};
```

For example:
```sqf
if (isServer) then {
	[trader1, "hgun_Pistol_heavy_01_F", 15] call HALs_store_fnc_updateStock;
};
```
___
## Player
### Add money
To add or remove money from a player:
```sqf
[<unit>, <+/- amount>] call HALs_money_fnc_addFunds;
```

For example:
```sqf
[player, 1337] call HALs_money_fnc_addFunds;
```
---
### Get money
To check a player's funds, use:
```sqf
[<unit>] call HALs_money_fnc_getFunds;
```
For example:
```sqf
_money = [player] call HALs_money_fnc_addFunds;
```
---
### Open store
To open a particular store for a player (without checking distance from trader or if the player is on foot):
```sqf
[<trader>] call HALs_store_fnc_openStore;
```
For example:
```sqf
[trader1] call HALs_store_fnc_openStore;
```
___
# Variables
These are some variables that can be access by mission makers.

## Player
### Retrieve current trader
This variable stores the current trader that the player is interacting with. If the player is not using a store, this variable is nil.
```sqf
_currentTrader = player getVariable ["HALs_store_trader_current", objNull];
```
___
## Trader
### Set trader discount
(WARNING: this feature is WIP)

This variable defines the current discount that a trader offers on all purchases. The value must be between 0 and 1; 0, no discount and 1, items are free.
```sqf
_trader setVariable ["HALs_store_trader_sale", 0.2, true]; // 20% discount
```
---
### Set sell factor
This variable is used to calculate how much an item can be sold for: `HALs_store_sellFactor * <item buy price>`. The value must be between 0 and 1.
```sqf
missionNamespace setVariable ["HALs_store_sellFactor", 0.5, true]; // Items sell for 50% of their buy price
```
___