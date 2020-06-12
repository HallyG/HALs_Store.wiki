# CfgRemoteExec
Commands used by **remoteExec**:
* `HALs_money_fnc_addFunds`
* `BIS_fnc_holdActionAdd`
* `HALs_store_fnc_purchase`
* `HALs_store_fnc_sell`
* `HALs_store_fnc_systemChat`
* `HALs_store_fnc_update`
___
# Settings
* [HALs Store](#hals-store)
  + [Example](#example)
  + [Attributes](#attributes)
    - [Module](#module)
    - [Store](#store)
    - [Category](#category)
    - [Item](#item)
* [HALs Money](#hals-money)
  + [Example](#example-1)
  + [Attributes](#attributes-1)
    - [Module](#module-1)

___
## HALs Store
The following pseudo-code is any example of the configuration found in `HALs\Addons\store\config.hpp`.
```hpp
class cfgHALsStore {
	containerTypes[] = {"LandVehicle", "Air", "Ship"};
	containerRadius = 10;
	currencySymbol = "$";
	sellFactor = 0.5;
	debug = 1;

	class categories {
		class category1 {
			class classname1 {
				price = 1337;
				stock = 1;
				description = "<t size='1' shadow='2' color='#FFB217'>yeet.</t>"
			};

			class classname2 {};
			...
		};

		class category2 {};
		...
	};
	
	class stores {
		class store1 {
			displayName = "RANDOM STORE NAME";
			categories[] = {"category1", "category2", ...};
		};

		class store2 {};
		...
	};		
};
```
The config name for an item must be the same as the item's classname in `cfgWeapons` or `cfgVehicles`. Please note that an item can only appear once in the `categories` class.

### Example
[Example Configuration](https://github.com/HallyG/HALs_Store/wiki/Store-Configuration-Example)
___

### Attributes
#### Module
| Option                |          Description                                            |
|-----------------------|-----------------------------------------------------------------|
|`containerRadius`      | `<SCALAR>` 3D distance, in meters, a container must be from a trader to purchase items to.|
|`containerTypes[]`     | `<ARRAY>` Sets the allowed types of useable containers.|
|`currencySymbol`     | `<STRING>` Sets the symbol used when displaying money.|
|`sellFactor `     | `<SCALAR>` Percentage of the buy price used to calculate the sell price [0, 1].|
|`debug`          | `<SCALAR>` Set to **1** to enable dumping information to the report file. Monitors when an item is purchased and when stock is updated.|

#### Store
|Option        |          Description                                            |
|--------------|-----------------------------------------------------------------|
|`displayName` | `<STRING>` Sets the display name for the trader.             |
|`categories[]`| `<ARRAY>` Sets the allowed categories for the trader (array of category classnames)|

#### Category
|Option        |          Description                                                         |
|--------------|------------------------------------------------------------------------------|
|`displayName` | `<STRING>` Sets the display name for the category.                            |
|`picture`     | `<STRING>` Sets the picture for the category.|

#### Item
|Option       |          Description                                            |
|-------------|-----------------------------------------------------------------|
|`price`      | `<SCALAR>` Sets the price for an item [0, 999999].                   |
|`stock`      | `<SCALAR>` Sets the total amount of this item which can be purchased [0, 999999]. |
|`description`| `<STRING>` Sets the description for an item. Overrides in game description. Supports structured text. |
___

## HALs Money
The following pseudo-code is any example of the configuration found in `HALs\Addons\money\config.hpp`.
```hpp
class cfgHALsMoney {
	debug = 0;
	startingFunds = 1001;
	oldManItemsPrice[] = {50, 150, 300, 600};
};
```

### Example
[Example Configuration](https://github.com/HallyG/HALs_Store/wiki/Money-Configuration-Example)
___
### Attributes
#### Module
| Option                |          Description                                            |
|-----------------------|-----------------------------------------------------------------|
|`startingFunds `      | `<SCALAR>` Sets the player's starting money [0, 999999].|
|`oldManItemsPrice[]`     | `<ARRAY>` Sets the money added when the corresponding old man money object is picked up. Money objects: `Money_bunch`, `Money_roll`, `Money_stack` and `Money`.<br>`[<SCALAR> price [0, 999999], <SCALAR> price [0, 999999], <SCALAR> price [0, 999999], <SCALAR> price [0, 999999]`.|
|`debug`          | `<SCALAR>` Set to **1** to enable dumping information to the report file. Monitors when an item is purchased and when stock is updated.|
___