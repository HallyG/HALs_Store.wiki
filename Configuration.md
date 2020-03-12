List of commands used by remoteExec:
* HALs_money_fnc_addFunds
* HALs_store_fnc_purchase
* HALs_store_fnc_sell
* HALs_store_fnc_systemChat
* HALs_store_fnc_addAction
* HALs_store_fnc_update
___
## Settings
The following pseudo-code is any example of what is placed in your HALs_Store `config.hpp`.
```hpp
class cfgHALsStore {
	class categories {
		class category1 {
			class itemclassname1 {};
			class itemclassname2 {};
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
The config name for an item must be the same as the item's classname in `cfgWeapons` or `cfgVehicles`.

## Example Settings
[Example Settings](https://github.com/HallyG/HALs_Store/wiki/Configuration-Example)

___

## Module Attributes
| Option                |          Description                                            |
|-----------------------|-----------------------------------------------------------------|
|`containerRadius`      | `<SCALAR>` 3D distance, in meters, a container must be from a trader to purchase items to.|
|`containerTypes[]`     | `<ARRAY>` Sets the allowed types of useable containers.|
|`currencySymbol`     | `<STRING>` Sets the symbol used when displaying money.|
|`sellFactor `     | `<SCALAR>` Factor applied to item price when sold.|
|`debug`          | `<SCALAR>` Set to **1** to enable dumping information to the report file. Monitors when an item is purchased and when stock is updated.|
___

## Store Attributes
|Option        |          Description                                            |
|--------------|-----------------------------------------------------------------|
|`displayName` | `<STRING>` Sets the display name for the trader.             |
|`categories[]`| `<ARRAY>` Sets the allowed categories for the trader (array of category classnames)|
___

## Category Attributes
|Option        |          Description                                                         |
|--------------|------------------------------------------------------------------------------|
|`displayName` | `<STRING>` Sets the display name for the category.                            |
|`picture`     | `<STRING>` Sets the picture for the category.|
___

## Item Attributes
|Option       |          Description                                            |
|-------------|-----------------------------------------------------------------|
|`price`      | `<SCALAR>` Sets the price for an item [0, 999999].                   |
|`stock`      | `<SCALAR>` Sets the total amount of this item which can be purchased [0, 999999]. |
|`description`| `<STRING>` Sets the description for an item. Overrides in game description. Supports structured text. |
___


