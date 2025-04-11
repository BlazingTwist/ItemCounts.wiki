## Configuration

If you want to configure ItemCounts, I heavily recommend installing 'ModMenu'.  
But if you're comfortable with editing JSON files, you can also edit `.minecraft/config/itemcounts.json`.

If you're unsure how to configure ItemCounts, here are guides to each concept:

### Overlay Types
[This page](https://github.com/BlazingTwist/ItemCounts/wiki/Overlay-Types) explains what 'MainHand', 'OffHand' and 'Hotbar' overlays are.  
As well as the meaning of 'Hotbar-relative' and 'Crosshair-relative'.

### Configuring an Overlay
[This page](https://github.com/BlazingTwist/ItemCounts/wiki/Configuring-an-Overlay) covers the changes you can make to an overlay, such as when or where the item-count should be visible.

### Counting Rules
On [this page](https://github.com/BlazingTwist/ItemCounts/wiki/Counting-Rules) you learn how to change which items are considered to be 'the same'.  
For example, if you want to count enchanted tools separately, go here.

<br/>

### Version Changelog

|Since Version|Feature|Reason|
|---|---|---|
|1.6.0|Items in Armor slots are counted as well|requested in #29|
|1.5.0|Overlays can be switched on/off using hotkeys|requested in #25|
|1.4.0|The vanilla counts can be disabled|requested in #15|
|1.3.0|The overlay text colors can be configured|requested in #11|
|1.2.0|New counting Rule: `MORE_THAN_HOTBAR`<br/>Text anchor options (`CENTER` and `RIGHT`)|requested in #8|
|1.1.0|Counts can optionally be separated based on NBT-Data, the item's name, and remaining durability|requested in #3|