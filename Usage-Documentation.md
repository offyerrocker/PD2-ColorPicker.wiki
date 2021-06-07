
See Advanced Crosshairs for an example of full implementation:
<https://modworkshop.net/mod/29585>, 
<https://github.com/offyerrocker/PD2-AdvancedCrosshairs>

*You should try to save and reuse the same ColorPicker menu whenever possible. Let's assume you have a mod with a global called* `MyMod`.

# Usage

Create a ColorPicker instance with:

`ColorPicker:new(string id,table parameters,function create_cb)`


## id
The unique string identifier for your menu. Each separate menu created should have a separate id. This identifier is used to distinguish which menu is in focus (which menu should receive input from the player), so having the same identifier as another ColorPicker menu will cause conflicts. 

## parameters
Detailed creation parameters table. There are many options related to custom placement/alignment of menu objects, and you can change just about any of them, but the most important ones are:

### parameters.start_color
(Color) The starting Color for the ColorPicker menu to preview/use.

### parameters.done_callback(Color new_color,table palettes,boolean success)
(function) This function is called whenever you click the ColorPicker menu's "Accept" or "Cancel" buttons, or press the "A", "C", "Escape", or "Enter" keys. 
#### new_color: The newly selected Color.
#### palettes: An ordered list of the user's palettes. (See [i]palettes[/i], below)
#### success: if "Accept" was clicked, or if "A" key or "Enter" key was pressed, is true. Else if "Cancel" was clicked, or if "C" key or "Escape" key was pressed, is false.

### parameters.changed_callback(Color new_color,table palettes)
(function) This function is called whenever you interact with the ColorPicker menu to change the color. (This includes selecting a palette swatch, moving the hue slider, moving the eyedropper, or pasting a color from the clipboard).
#### new_color: The newly selected color.
#### palettes: the palettes used thus far. (See [i]palettes[/i], below)

### palettes
(table) Ordered table of numbered Colors. Technically optional, but it's nice to store users' swatches for next time. ColorPicker does not save these values for you- it only returns them. Settings saving should be handled by you, the author of the mod which implements ColorPicker.

## create_cb(ColorPicker new_colorpicker_menu)
A callback function that is called when the menu is created. The newly created ColorPicker menu is passed as the first and only argument. 
See "A Note About Delayed Creation" below for an explanation on why this is necessary.

# A Note About Delayed Creation

Because ColorPicker creates GUI objects like `Panel`, `Rect`, `Gradient`, `Bitmap`, and `Text` for use in its user interface,`managers.gui_data` must be loaded before ColorPicker menus can be created. For this reason, ColorPicker has a delayed creation callback which creates the ColorPicker menu and returns it as soon as the game is loaded ("BaseNetworkSessionOnLoadComplete" Hook).
It is therefore recommended to supply a "setter" function when creating your menu, and to supply sanity checks when trying to perform actions with your ColorPicker menu.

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