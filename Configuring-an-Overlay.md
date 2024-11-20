## Overlay Options

These options are the same for each overlay-type, we will be using the Hotbar overlay as an example.

<br/>

### Enable / Disable

If you don't want the overlay, this option turns it off.

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_Enable.webp" alt="Image showing the game with the Hotbar overlay enabled and disabled."/>

<br/>
<br/>
<br/>

### Hotkeys

Starting in version 1.5.0, the visibility of overlays can be controlled using Hotkeys. (requested in [#25](https://github.com/BlazingTwist/ItemCounts/issues/25))

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Hotkeys.webp" alt="Image showing the config menu search result for 'hotkey'."/>

- `toggle overlay` - when the mapped key is pressed, the overlay is shown/hidden until the key is **pressed again**
- `enable/disable while held` - when the mapped key is pressed, the overlay is shown/hidden until the key is **released**

Additional notes:  
You can bind the same key multiple times (this way you can disable one overlay and enable another with the same key, etc.)  
The 'toggle' state is not saved across restarts, use the 'enable' option for that.

<br/>
<br/>

### Show Item-count

This defines when the amount of an Item should be visible.

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_ShowItemCount.webp" alt="Image showing the possible config values."/>

* `NEVER` - Item-count is always hidden.
* `ALWAYS` - Item-count is always shown.
* `MORE_THAN_ONE` - Item-count is shown if you have more than one of it in your inventory.
* `MORE_THAN_STACK` - Item-count is shown if you have more than a stack of it in your inventory.
* `MORE_THAN_HOTBAR` - Item-count is shown if you have more of this Item in your non-Hotbar inventory.

Here's an example of how these options apply:

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_ShowItemCount_Example.webp" alt="Image showing how these options apply in-game."/>

<br/>
<br/>
<br/>

### Items with Durability

For Items with durability (Tools), you can choose if the overlay should show their durability OR how many of them you have.

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_DurabilityFilter.webp" alt="Image showing the possible config values."/>

* `NONE` - Overlay always shows Item-counts for Tools.
* `ALL` - Overlay always shows the durability for Tools.
* `ENCHANTED` - Overlay shows the durability if the Tool is enchanted.
* `GOLD_DIAMOND_NETHERITE` - Overlay shows the durability if the Tool is made from Gold, Diamond or Netherite.
* `DIAMOND_NETHERITE` - Overlay shows the durability if the Tools is made from Diamond or Netherite.

<br/>

### Show Durability

This defines when an Items' remaining durability should be visible.

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_ShowDurability.webp" alt="Image showing the possible config values."/>

* `NEVER` - Durability of Tools is never shown.
* `ALWAYS` - Durability of Tools is always shown.
* `DAMAGED` - Durability is shown if the Tool is not fully repaired.
* `ALMOST_BROKEN` - Durability is shown if the Tool has less than 15% durability remaining.

<br/>

### Show Icon

This defines when an Items' icon should be shown.

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_ShowIcon.webp" alt="Image showing the possible config values."/>

* `NEVER` - Never show the icon.
* `ALWAYS` - Always show the icon.
* `WHEN_TEXT_VISIBLE` - Only show the icon if the Item-count or durability text is also shown.

<br/>

### Overlay Offset

There is no exact science to this, just play around with the values until it looks good to you.  
Here's an example:

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_Offset_Example.webp" alt="Image illustrating how the offset config works in-game."/>

There are currently 3 anchor positions:

* `LEFT` - Anchor marks the left edge of the text, the text grows to the right.
* `RIGHT` - Anchor marks the right edge of the text, the text grows to the left.
* `CENTER` - Anchor marks the center of the text, the text grows to the left and right equally.

<br/>

### Overlay Colors

Mod-Version 1.3.0 and above allow you to change the colors for text.

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_Color_Example.webp" alt="Image illustrating how the color config works in-game."/>

There are 4 color options:

* 'Enable custom colors' - Turn this on to use your configured colors, otherwise minecrafts default colors will be used (white for counts and green->red gradient for durability)
* 'Color for counts' - The color to use for 'normal' text like the item counts.
* 'Color for max durabiltiy' - The color that will be used when your item has *full* durability remaining.
* 'Color for min durability' - The color that will be used when your item has *0* durability remaining.

<br/>

### Disabling the Vanilla counts

Mod-Version 1.4.0 and above allow you to disable the vanilla counts. (requested in [#15](https://github.com/BlazingTwist/ItemCounts/issues/15))

Enabling this option, for example, allows you to replace the vanilla counts with the counts of this mod.

<img src="https://github.com/BlazingTwist/ItemCounts/blob/master/wiki-resources/ConfiguringAnOverlay_Option_HideVanillaCount.webp" alt="Image illustrating how to replace the vanilla counts with the mod counts."/>