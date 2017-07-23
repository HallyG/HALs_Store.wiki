## Module Attributes
| Option                |          Description                                            |
|-----------------------|-----------------------------------------------------------------|
|`containerRadius`      | `<SCALAR>`3D distance, in meters, a container must be from a trader to purchase items to.|
|`containerTypes[]`     | `<ARRAY>` Array of allowed types of containers.|
|`serverDebug`          | `<SCALAR>` Set to *1* to enable dumping information to the report file.|


## Item Attributes
|Option       |          Description                                            |
|-------------|-----------------------------------------------------------------|
|`price`      | `<SCALAR>` Sets the price of the item (0 ≤ PRICE ≤ 999,999).                   |
|`stock`      | `<SCALAR>` Sets the total amount of this item available (0 ≤ STOCK ≤ 999,999). |


## Example
[Example configuration](https://github.com/HallyG/HALs_Store/wiki/Configuration-Example)