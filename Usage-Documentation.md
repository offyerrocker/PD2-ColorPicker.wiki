# Introduction
ColorPicker is meant to be instantiated as an object and reused instead of re-created each time and deleted afterward. This is because garbage collection (the process of freeing up previously allocated memory that is no longer needed) is automatic in Lua. 

This means that to use ColorPicker in your mod, you should be creating a ColorPicker object (by calling its constructor with whatever parameters you want, including callbacks) and saving it to a variable you can access later, and then showing/hiding it when appropriate (for example, when a user clicks a "customize colors" button in your mod). 

# Example

Custom Name Color and ACH are two mods of mine that you can use as examples.
Custom Name Color is a simpler example, so it's recommended that you use this for reference.
ACH is fully-featured and makes the most of ColorPicker's abilities but is extremely complicated. You have been warned.

"Advanced Crosshairs, Hitmarkers, and Hitsounds"
ModWorkshop page: <https://modworkshop.net/mod/29585>
GitHub repository: <https://github.com/offyerrocker/PD2-AdvancedCrosshairs>

"Custom Name Color"
ModWorkshop page: <https://modworkshop.net/mod/29641>


*parameters are mandatory unless specified as "optional".*

# Creating a new ColorPicker object

`ColorPicker:new(id,parameters,create_cb)`
*Return value:* Table.

Returns the newly-created ColorPicker menu object if successful, or else nil (namely, if created too early- see "A note about early creation").

**id** String.

A unique identifier to use for your ColorPicker menu. This id is also used to generate callback hook names (code using SuperBLT's Hooks system that is called when an option in ColorPicker is selected). (See callbacks)

Name it sufficiently unique such that menus potentially used by other mods will not be the same; if it is the same as another ColorPicker menu, conflicts or overlap may occur in callbacks!

**parameters** Table. _(optional)_

Rather than taking dozens of individual arguments for optional customization, the parameters table is used for all optional menu setup parameters. For this reason, this argument is technically optional. The most common of these are detailed below:

- `parameters.color`: Color.
	
The initially selected color.
		
- `parameters.done_callback(new_color,palettes,success)`: Function. _(optional)_
	
This function is called whenever you click the ColorPicker menu's "Accept" or "Cancel" buttons, or press the "A", "C", "Escape", or "Enter" keys.
		
- `parameters.new_color`: Color.

The newly selected color.

- `parameters.palettes`: Table.

See "Palettes".

- `parameters.success`: Boolean.

If "Accept" was clicked, or if "A" key or "Enter" key was pressed, success is true. Else if "Cancel" was clicked, or if "C" key or "Escape" key was pressed, success is false.
				
- `parameters.changed_callback(new_color)`: Function. _(optional)_

This is called whenever the selected color changes. This can be called as often as once per frame (such as when the user is dragging the color selection crosshair across the gamut box), so it is recommended to use this to update previews (if you have any) or other lightweight calls.

A more detailed list which includes more advanced parameter options is coming soon.

**create_cb** Function. _(optional)_
This function is executed only if the object is created from a queue as a result of being created too early. This argument is intended to be used as a setter function. (see "A note about early creation"). The only argument to this create_cb function will be your newly created ColorPicker object.

You can entirely avoid the need for this function by waiting to create your ColorPicker object until after managers.gui_data is instantiated.

Example:
```
	local my_example_params = {
		[...]
	}
	local my_example_cb = function(new_colorpicker_object)
		my_example_colorpicker_object = my_example_colorpicker_object or new_colorpicker_object
		--this ensures that your colorpicker object will be saved to the "my_example_colorpicker_object" variable either way.
	end
	my_example_colorpicker_object = ColorPicker:new("a_cool_colorpicker_object",my_example_params,my_example_cb)
	
```

# A note about early creation

Because ColorPicker creates GUI objects like `Panel`, `Rect`, `Gradient`, `Bitmap`, and `Text` for use in its user interface, `managers.gui_data` (instantiated from GuiDataManager) must be loaded before ColorPicker menus can be created. 
Therefore, if you attempt to create a ColorPicker object too early (before these dependency classes are loaded), your ColorPicker object will be created and returned, but it will not be available for use until after these classes are loaded. You can check whether your ColorPicker menu is ready for use by checking the `init_done` variable:

```
if MyMod._colorpicker and MyMod._colorpicker.init_done then 
    MyMod._colorpicker:Show()
end
```

(Prior to v3, your object will instead be queued, and your constructor will return nil; for these older versions, it was recommended to supply a "setter function" as an argument when creating your menu, and to supply sanity checks when trying to perform actions with your ColorPicker menu, but as of v3 this is no longer necessary.)

Some time after `managers.gui_data` is loaded - specifically, the "BaseNetworkSessionOnLoadComplete" Hook - each queued ColorPicker object is then created, and the callback function (if supplied) is executed, with the newly created ColorPicker object as its sole argument.


# Palettes

ColorPicker allows the user to edit up to 25 color swatches (displayed as a 5x5 grid) per menu object. These colors- saved as a list (or a one-dimensional array, if you prefer) of strings representing hexadecimal color values- comprise a "palettes" table.

It is completely option to supply a default palettes table or to save a user's edited palettes table.
However, ColorPicker does not handle actually saving these colors to the disk itself- it only returns them to you whenever the user edits them. If you want users to be able to save these colors in any capacity, you must handle it yourself in your mod. Luckily, it's easy enough to do with the tools provided to modders in SuperBLT. You can see an example of how it's done elsewhere in this documentation.

Example of a palettes table:
```
{
	"ff0000",
	"ffff00",
	"00ff00",
	"00ffff",
	"0000ff",
	"880000",
	"888800",
	"008800",
	"008888",
	"000088",
	"ff8800",
	"88ff00",
	"00ff88",
	"0088ff",
	"8800ff",
	"884400",
	"448800",
	"008844",
	"004488",
	"440088",
	"ffffff",
	"bbbbbb",
	"888888",
	"444444",
	"000000"
}
```


### Using your ColorPicker menu
After your menu is created, you can choose to use it at any time by calling `Show()`.

`object:Show(parameters)`

*Return value:* nil.

Invoking "Show" on any ColorPicker object will display the ColorPicker interface for your object, and if any other ColorPicker object is being shown, hides that other object with `Hide()`.

This also disables normal gameplay input (such as keyboard/mouse input) from the game or menus and redirects it to interface with the ColorPicker object, in order to avoid accidental input in other, un-focused modal menus.

**parameters**: Table. _(optional)_

You can also edit certain attributes of your ColorPicker menu here, such as the callback to execute, or an updated list of palettes. You should include this parameter if you intend to implement saving/loading user palettes in your mod. (See "Palettes", "Creating a new ColorPicker object")
# Example

```lua
_G.MyMod = {
	settings = {
		color = "ffd700", --json cannot save Color objects, but it can save primitives like the color hexadecimal strings, which can themselves be interpreted into Color objects
		palettes = {
			"ff0000",
			"ffff00",
			"00ff00",
			"00ffff",
			"0000ff",
			"880000",
			"888800",
			"008800",
			"008888",
			"000088",
			"ff8800",
			"88ff00",
			"00ff88",
			"0088ff",
			"8800ff",
			"884400",
			"448800",
			"008844",
			"004488",
			"440088",
			"ffffff",
			"bbbbbb",
			"888888",
			"444444",
			"000000"
		}
	}
}

function MyMod:set_colorpicker_menu(menu)
	MyMod._colorpicker = menu
end

function MyMod:on_successful_color_selection(color,palettes,success)
	if success then --if "Accept" was clicked, or "Enter" or "A" was pressed, then success is true; if "Cancel" was clicked, or "C" or "Escape" was pressed, then success is false
		log("Confirmed color " .. color:to_hex())
		--color is the newly selected color
		--things like saving color to settings file and showing the color in a preview should be set here
	end
	for index,p_color in ipairs(palettes) do 
		--palettes is always returned as an ordered table of number-indexed colors
		log("Palette Color #" .. index .. ": " .. p_color:to_hex())
	end
	--or saving the palettes to settings file (as hex strings)
end

function MyMod:on_change_color_selection(color,palettes)
	log("Changed color " .. color:to_hex())
	for index,p_color in ipairs(palettes) do 
		log("Palette Color #" .. index .. ": " .. p_color:to_hex())
	end
	--things like showing the color in a preview should be set here
	--or saving the palettes to settings file (as hex strings)
end

local colorpicker_data = {
	color = Color:from_hex(MyMod.settings.color), --this will be the starting color in your ColorPicker menu
	changed_callback = callback(MyMod,MyMod,"on_change_color_selection"), --this is called whenever you change the color
	done_callback = callback(MyMod,MyMod,"on_successful_color_selection"), --this is called when you click "Accept" or "Cancel"
	palettes = MyMod.settings.palettes,
	
}

MyMod._colorpicker = MyMod._colorpicker or (ColorPicker and ColorPicker:new("mymod_colorpicker_menu_id",colorpicker_data,callback(MyMod,MyMod,"set_colorpicker_menu")))
--check for having ColorPicker installed;
	--if so, create a new ColorPicker menu with
		--id ["mymod_colorpicker_menu_id"],
		--parameters [colorpicker_data],
		--delayed creation callback [MyMod:set_colorpicker_menu(...)] (newly created menu will be passed to this function from ColorPicker as the first argument)
	
```