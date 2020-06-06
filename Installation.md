## Manually (out of the box)
1. Download the latest .zip from the [release section](https://github.com/HallyG/HALs_Store/releases).
2. Extract the .zip file to your ArmA 3 mission directory (e.g. `My Documents/Arma 3/missions`).
3. Go into the in-game editor and then select Virtual Reality followed by `HALs_Store.VR`.



## Manually
1. Download the contents of this repository and place the `HALs` folder into your root mission directory.
2. Add the following to your `description.ext`
```hpp
#define HALs_DEF_INIT
	#include "HALs\Addons\Main\config.hpp"
#undef HALs_DEF_INIT

class CfgFunctions {
	#include "HALs\Core\Functions.cpp"

	#define HALs_DEF_FUNCTIONS
		#include "HALs\Addons\Main\config.hpp"
	#undef HALs_DEF_FUNCTIONS
};
```
3. Copy or merge (if you already have one) the `stringtable.xml` into your root mission directory.