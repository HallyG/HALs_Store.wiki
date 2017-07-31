## HALs Store
Adds an Equipment (buy menu) dialog in to any ARMA 3 mission such that players can buy equipment, using an in-game currency system, defined by the mission maker.

* Easily configurable Store; define your own traders and categories in your description.ext.
* Each Trader can have its own (defined by the mission maker) categories (eg: Handguns, Magazines, Backpacks) each with their own items.
* Items have their own prices (defined by the mission maker); if the player does not have enough money for an item, the item cannot be purchased.
* Items have their own stock (defined by the mission maker); if there is no stock for an item, the item cannot be purchased.
* Items have their own descriptions (taken from the ingame config files) but can have their own custom description which supports structured text.
* Purchase items to nearby vehicles or even to the player's backpack, uniform and vest.
* Helpful dialog which indicates the current load of a container in addition to how much space the selected item will occupy in that container.
* The dialog utilises checkboxes (default: all deselected) which allow the user to filter items dependent on preset conditions (affordable, in stock, compatible with equipped weapons).
* The dialog utilises progress bars to show the user the stats of the currently selected backpack/optic/uniform/vest or weapon.
  * Weapons include: Accuracy, Impact, Rate of Fire and Range.
  * Equipment stats include: Ballistic Protection, Explosion Resistance and Maximum load.
  * Optics stats include: Zoom.

![](http://i.imgur.com/Xj0dWjl.png)