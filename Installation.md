## Manually (out of the box)
1. Download the latest .zip from the [release section](https://github.com/HallyG/HALs_Store/releases).
2. Extract the .zip file to your ArmA 3 mission directory (My Documents/Arma 3/missions).
3. Go into the in-game editor and then select Virtual Reality followed by "HALs_Store.VR".



## Manually
1. Download the contents of this repository and place the "HALs" folder into your root mission directory.
2. Add the following to your `description.ext`:

        class cfgFunctions {
	        #include "HALs\Core\Functions.cpp"
	        #include "HALs\Addons\Money\Functions.cpp"
	        #include "HALs\Addons\Store\Functions.cpp"
        };

        #include "HALs\Addons\Store\dialog\dialog.hpp"

        class cfgHALsAddons {
	        enableLog = 1;
	        #include "HALs\Addons\config.hpp"
        };
3. Copy or merge (if you already have one) the `stringtable.xml` into your root mission directory.